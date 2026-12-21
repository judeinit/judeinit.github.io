---
title: "토스 QA 글을 읽고 내 자동화 프로젝트에 적용해 봤다 — API 테스트와 스모크/회귀 나누기"
date: 2026-12-15 10:00:00 +0900
categories: [테스트 자동화, 실전 적용]
tags: [pytest, requests, api테스트, 스모크테스트, 회귀테스트, github-actions, 실전적용]
image:
  path: /assets/img/posts/smoke-regression/03-regression-report.png
  alt: 18개 테스트가 모두 통과한 회귀 테스트 리포트
---

지난주에 [토스 QA 플랫폼 팀 글](/posts/toss-qa-platform/)을 읽고 정리하면서 "릴리즈를 **스모크 → 변경 영향 범위 → 회귀**로 나눠서 본다"는 부분이 기억에 남았습니다.
읽고 끝내지 않고, 제 자동화 프로젝트인 [qa-automation-project](https://github.com/judeinit/qa-automation-project)에 직접 적용해 봤습니다.

> 이번에 한 일
> 1. README에만 적혀 있던 **API 테스트를 실제 코드로** 만들기
> 2. 테스트를 **스모크 / 회귀**로 나누고, CI가 상황에 따라 다르게 실행하도록 바꾸기
{: .prompt-info }

## 출발점 — 무엇이 부족했나

정리를 시작할 때 프로젝트 상태는 이랬습니다.

- 웹 UI 테스트 6개 (Selenium + Pytest)
- README에는 "Postman으로 API 테스트"라고 적혀 있지만, **저장소에는 Postman 파일이 하나도 없음**
- CI는 push할 때마다 **모든 테스트를 실행**

README만 보고 들어온 사람은 API 테스트를 확인할 방법이 없었습니다. 그리고 테스트가 늘어날수록, push할 때마다 전부 돌리는 방식은 느려질 수밖에 없습니다.

## 1. API 테스트를 코드로 옮기기

대상은 연습용 호텔 예약 API인 [Restful Booker](https://restful-booker.herokuapp.com)입니다. `requests`와 `pytest`로 작성했습니다.

### API 호출은 클라이언트 하나로 감싼다

UI 테스트에서 Page Object가 화면 요소를 감싸듯, API도 호출하는 코드를 한곳에 모았습니다. 테스트 코드에는 URL이나 헤더가 등장하지 않습니다.

```python
class BookingClient:
    def __init__(self, base_url=BASE_URL, timeout=15):
        self.base_url = base_url
        self.timeout = timeout
        self.session = requests.Session()
        self.session.headers.update({"Accept": "application/json"})

    def create_token(self, username="admin", password="password123"):
        return self.session.post(
            f"{self.base_url}/auth",
            json={"username": username, "password": password},
            timeout=self.timeout,
        )

    def create_booking(self, booking):
        return self.session.post(f"{self.base_url}/booking", json=booking, timeout=self.timeout)

    # get_booking, update_booking, delete_booking ...
```

### 테스트용 데이터는 만들고, 끝나면 지운다

공용 API라서 테스트가 남긴 예약이 계속 쌓이면 안 됩니다. pytest 픽스처로 **테스트 전에 예약을 만들고, 테스트가 끝나면 지우도록** 했습니다.

```python
@pytest.fixture
def created_booking(client, token, booking_data):
    """테스트용 예약을 만들고, 테스트가 끝나면 지운다."""
    response = client.create_booking(booking_data)
    assert response.status_code == 200
    booking_id = response.json()["bookingid"]
    yield booking_id, booking_data
    client.delete_booking(booking_id, token)
```

### 어떤 케이스를 넣었나

정상 흐름만 확인하면 반쪽짜리라서, 실패 케이스와 경계값도 함께 넣었습니다.

| 종류 | 테스트 |
|---|---|
| 정상 흐름 | 토큰 발급, 목록 조회, 생성, 상세 조회, 전체 수정, 일부 수정, 삭제 |
| 실패 케이스 | 잘못된 비밀번호, **토큰 없이 수정하면 403** |
| 확인 포인트 | 수정 후 **다시 조회해도** 바뀐 값인지, 일부 수정 시 **나머지 값은 그대로인지**, 삭제 후 조회하면 404인지 |
| 경계값 | 한글 이름, 따옴표가 들어간 이름, 50자 이름 |

"수정 API가 200을 줬다"에서 끝내지 않고 **다시 조회해서 정말 바뀌었는지** 확인하는 게 API 테스트에서 중요하다고 생각해서, 이 부분을 신경 썼습니다.

### 직접 해 보고 알게 된 API의 특이한 동작

테스트를 짜면서 이 API가 일반적인 기대와 다르게 동작하는 부분을 발견했습니다.

| 상황 | 일반적인 기대 | 실제 응답 |
|---|---|---|
| 잘못된 비밀번호로 토큰 요청 | 401 | **200** + `{"reason": "Bad credentials"}` |
| 예약 삭제 성공 | 200 또는 204 | **201** |

실무였다면 버그 리포트감입니다. 연습용 API라서 이번에는 **실제 동작에 맞춰 테스트를 쓰되, 코드에 주석으로 남겨 두는** 쪽을 택했습니다.

```python
def test_create_token_wrong_password(client):
    response = client.create_token(password="wrong-password")
    # Restful Booker는 인증에 실패해도 200을 돌려주고 본문에 실패 사유를 담는다.
    assert response.status_code == 200
    assert "token" not in response.json()
    assert response.json().get("reason") == "Bad credentials"
```

## 2. 스모크 / 회귀로 나누기

토스 글에서 정리한 흐름은 이랬습니다.

> 릴리즈 후보가 나오면 **스모크 테스트**로 핵심 기능이 도는지 빠르게 보고, 그다음 **회귀 테스트**로 서비스 전반을 점검한다.

이걸 제 프로젝트 규모에 맞게 옮겼습니다.

| 구분 | 언제 | 무엇을 |
|---|---|---|
| **스모크** | 코드를 push할 때마다 | 핵심 기능 5개만 빠르게 |
| **회귀** | 매일 오전 9시 + 필요할 때 수동 실행 | 전체 18개 |

### 스모크 테스트 고르기

"이게 안 되면 다른 건 볼 필요도 없다"는 기준으로 골랐습니다.

- **API**: 토큰 발급, 예약 목록 조회, 예약 생성
- **UI**: 로그인 성공, 상품 목록 표시

고른 테스트에는 `@pytest.mark.smoke` 표시를 붙이고, `pytest.ini`에 마커를 등록했습니다. `--strict-markers`를 켜 두면 마커 이름을 잘못 쓰면 바로 에러가 나서 실수를 막을 수 있습니다.

```ini
[pytest]
testpaths = tests
markers =
    smoke: 배포 전 가장 먼저 확인하는 핵심 기능 (push마다 실행)
addopts = --strict-markers
```

```python
@pytest.mark.smoke
def test_login_success(driver):
    ...
```

### CI가 상황에 따라 다르게 실행하도록

GitHub Actions에서 **무엇 때문에 실행됐는지**(`github.event_name`)를 보고 어떤 테스트를 돌릴지 정합니다.

```yaml
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 0 * * *'   # 매일 00:00 UTC = 한국 시간 오전 9시
  workflow_dispatch:      # Actions 화면에서 수동 실행

jobs:
  test:
    runs-on: ubuntu-latest
    env:
      SUITE: ${{ (github.event_name == 'schedule' || github.event_name == 'workflow_dispatch') && 'regression' || 'smoke' }}
    steps:
    # ... 설치 단계 생략 ...
    - name: 스모크 테스트 실행
      if: env.SUITE == 'smoke'
      run: python -m pytest -m smoke -v --headless --html=reports/report.html --self-contained-html

    - name: 회귀 테스트 실행 (전체)
      if: env.SUITE == 'regression'
      run: python -m pytest -v --headless --html=reports/report.html --self-contained-html
```

> **업데이트 (12/21)**: 정각 예약은 실행이 몰려 `17 0 * * *`(오전 9시 17분)로 옮겼습니다. 그래도 실제로는 매일 오후 2시쯤 실행돼서, [회귀가 실패하면 이슈가 자동으로 생기게](/posts/regression-failure-issue/) 바꿨습니다.
{: .prompt-tip }

결과는 `pytest-html` 리포트로 만들어서 아티팩트로 올립니다. 지난번에 만든 **실패 시 스크린샷 자동 저장**도 같은 폴더에 쌓이게 했습니다.

## 3. 결과

push로 실행된 실행과, 수동으로 실행한 회귀 테스트가 나란히 쌓였습니다.

![GitHub Actions 실행 목록. push로 실행된 기록과 Manually run으로 실행된 기록이 함께 보인다](/assets/img/posts/smoke-regression/01-actions-runs.png)
_두 번째 줄의 Manually run이 수동으로 돌린 회귀 테스트, 위아래의 push 실행이 스모크 테스트_

![스모크 테스트 리포트. 5개 테스트가 6초 만에 통과했다](/assets/img/posts/smoke-regression/02-smoke-report.png)
_스모크 테스트: 5개, 약 6초_

![회귀 테스트 리포트. 18개 테스트가 17초 만에 통과했다](/assets/img/posts/smoke-regression/03-regression-report.png)
_회귀 테스트: 18개 전체, 약 17초_

| | 테스트 수 | 테스트 실행 시간 |
|---|---|---|
| 스모크 | 5개 | 약 6초 |
| 회귀 | 18개 | 약 17초 |

솔직히 말하면 지금은 테스트가 적어서 차이가 10초 정도뿐이고, CI 전체 시간은 브라우저 설치 같은 준비 단계가 대부분을 차지합니다.
그래도 **구조를 먼저 잡아 두면** 테스트가 100개, 200개로 늘어났을 때 push마다 기다리는 시간은 그대로 짧게 유지할 수 있습니다. 토스처럼 매주 수백 건이 바뀌는 곳에서 이 구분이 왜 필요한지 조금은 실감이 났습니다.

## 적용하면서 느낀 것

### 스모크 테스트를 고르는 게 생각보다 어려웠다

처음엔 "중요한 것"을 다 넣고 싶었습니다. 장바구니도, 예약 수정도 중요하니까요. 하지만 다 넣으면 결국 회귀 테스트와 같아집니다.
"**이게 실패하면 나머지 테스트를 볼 의미가 없는가?**"라는 질문으로 다시 걸러 내니 5개가 남았습니다. 로그인이 안 되면 장바구니를 볼 수 없고, 토큰이 안 나오면 수정·삭제를 할 수 없으니까요. 스모크는 "중요한 것"이 아니라 **"가장 먼저 무너지면 안 되는 것"**이라는 걸 직접 골라 보며 알게 됐습니다.

### 읽은 글이 손에 잡히는 경험

글로 읽을 때는 "스모크 → 회귀"가 당연한 이야기처럼 느껴졌는데, 막상 적용하니 **무엇을 스모크로 볼지, 언제 회귀를 돌릴지**를 하나하나 정해야 했습니다. 읽기만 했으면 몰랐을 고민입니다.
앞으로도 글을 읽으면 작게라도 직접 해 보는 걸 이어가려고 합니다.

### 아직 못 한 것

토스 글의 세 단계 중 가운데인 **"변경 영향 범위"**는 이번에 적용하지 못했습니다. 바뀐 파일을 보고 관련 테스트만 골라 돌리는 방식인데, 지금 프로젝트 규모에서는 과하다고 판단했습니다. 테스트가 더 늘어나면 다음 실습으로 도전해 보려고 합니다.

## 참고

- 코드: [qa-automation-project](https://github.com/judeinit/qa-automation-project)
- 적용한 글: [토스 QA 플랫폼 팀 글을 읽고 — 도구를 건네는 것과 품질을 책임지는 것](/posts/toss-qa-platform/)
- 이전 글: [한 번도 안 돌던 CI를 켰더니 테스트가 깨졌다 — 실패 스크린샷으로 원인 찾기](/posts/ci-failed-cart-test/)
- [pytest — Working with custom markers](https://docs.pytest.org/en/stable/example/markers.html)
- [GitHub Actions — Events that trigger workflows](https://docs.github.com/actions/using-workflows/events-that-trigger-workflows)
