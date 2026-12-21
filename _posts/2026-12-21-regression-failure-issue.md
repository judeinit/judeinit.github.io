---
title: "예약한 회귀 테스트가 5시간 늦게 돌았다 — 실패하면 GitHub 이슈가 알아서 생기게 만들기"
date: 2026-12-21 15:00:00 +0900
categories: [테스트 자동화, 실전 적용]
tags: [github-actions, 회귀테스트, 알림, pytest, junit, gh-cli, 실전적용]
image:
  path: /assets/img/posts/regression-alert/01-issue-created.png
  alt: 회귀 테스트가 실패하자 자동으로 만들어진 GitHub 이슈
---

지난번에 [스모크 / 회귀 테스트를 나누면서](/posts/smoke-regression-ci/) 전체 회귀 테스트를 매일 아침 자동으로 돌리게 해 뒀습니다.
그런데 막상 예약 실행이 시작되고 보니, 결과를 **언제 확인해야 할지** 알 수 없다는 문제가 생겼습니다.

## 출발점 — 예약 실행은 제시간에 돌지 않았다

회귀 테스트는 매일 오전 9시 17분(한국 시간)에 돌도록 예약해 두었습니다. 실제 실행 기록은 이랬습니다.

| 날짜 | 예약 시각 | 실제 실행 | 지연 |
|---|---|---|---|
| 12/17 | 09:17 | 14:48 | 약 5시간 30분 |
| 12/18 | 09:17 | 14:17 | 약 5시간 |
| 12/19 | 09:17 | 14:07 | 약 4시간 50분 |
| 12/20 | 09:17 | 13:55 | 약 4시간 40분 |
| 12/21 | 09:17 | 14:34 | 약 5시간 20분 |

GitHub Actions의 예약 실행(`schedule`)은 정해진 시각에 바로 도는 게 아니라, GitHub 서버가 바쁘면 대기열에서 기다립니다. 실행이 다섯 번 모두 성공했으니 동작에는 문제가 없었지만, "아침에 출근해서 회귀 결과를 확인한다"는 계획은 맞지 않았습니다.

언제 돌지 모르는 테스트의 결과를 확인하려면 계속 들어가서 봐야 합니다. 그리고 그렇게 확인해야 하는 일은 결국 안 하게 됩니다.
그래서 반대로 했습니다. **결과를 보러 가는 게 아니라, 실패했을 때만 결과가 나를 찾아오게** 만들었습니다.

마침 같은 날 읽은 토스 글 두 편도 같은 이야기를 하고 있었습니다.
- [토션 글](/posts/toss-tossion/): 자동화 결과가 리포트에 따로 떨어져 있으면 쓸모가 줄어든다.
- [토스닥터 글](/posts/toss-doctor/): 사람에게는 정말 사람이 봐야 할 실패만 넘긴다.

## 무엇을 만들었나

회귀 테스트(예약 실행·수동 실행)에만 적용했습니다. push마다 도는 스모크 테스트는 커밋한 사람이 바로 결과를 보니까 알림이 필요 없습니다.

| 상황 | 동작 |
|---|---|
| 회귀 실패, 열린 실패 이슈 없음 | 새 이슈 생성 (`regression-failure` 라벨) |
| 회귀 실패, 이미 열린 실패 이슈 있음 | 새로 만들지 않고 **댓글로 추가** |
| 회귀 통과, 열린 실패 이슈 있음 | 이슈를 **자동으로 닫음** |

두 번째 규칙이 중요했습니다. 서버 장애가 사흘 동안 이어지면 매일 새 이슈가 생겨 이슈가 세 개 쌓입니다. 알림이 쌓이면 결국 아무도 안 봅니다. 같은 문제는 하나의 이슈에서 이어지게 했습니다.
세 번째 규칙은 "고쳐졌는지 확인하는 일"을 사람이 하지 않게 하려고 넣었습니다. 회귀가 다시 통과했다는 사실 자체가 가장 확실한 확인이니까요.

## 1. 실패한 테스트 목록 뽑기

이슈에 "회귀 테스트가 실패했습니다"만 있으면 결국 실행 기록을 열어 로그를 뒤져야 합니다. 이슈만 보고도 **무엇이 깨졌는지** 알 수 있어야 했습니다.

pytest는 `--junitxml` 옵션을 주면 테스트 결과를 JUnit XML 파일로 남깁니다. 이 파일에서 실패한 테스트만 골라 마크다운 목록으로 바꾸는 작은 스크립트를 만들었습니다.

```python
# scripts/failed_tests.py (핵심 부분)
for case in root.iter("testcase"):
    problem = case.find("failure")
    if problem is None:
        problem = case.find("error")   # fixture에서 실패하면 error로 남는다
    if problem is None:
        continue
    name = f"{case.get('classname')}::{case.get('name')}"
    message = (problem.get("message") or "").splitlines()[0]
    lines.append(f"- `{name}`  \n  {message}")
```

처음엔 `failure`만 찾았는데, 테스트 본문이 아니라 **준비 단계(fixture)에서 실패하면 `error`로 기록**된다는 걸 알게 돼서 둘 다 보도록 했습니다. 결과 파일이 아예 없는 경우(설치 단계에서 실패하는 등)도 따로 안내 문구를 넣었습니다.

## 2. 워크플로에 알림 단계 붙이기

GitHub Actions 러너에는 `gh` CLI가 기본으로 설치돼 있어서, 별도 액션 없이 셸 명령으로 이슈를 다룰 수 있습니다.

```yaml
permissions:
  contents: read
  issues: write          # 이슈를 만들고 닫으려면 필요

# ...테스트 실행, 리포트 업로드 단계 뒤에...

- name: 회귀 실패 시 이슈 만들기
  if: failure() && env.SUITE == 'regression'
  env:
    GH_TOKEN: ${{ github.token }}
  run: |
    gh label create "$ISSUE_LABEL" --color B60205 --force
    # (이슈 본문 작성: 실행 시각, 실행 기록 링크, 실패한 테스트 목록)

    open_issue=$(gh issue list --label "$ISSUE_LABEL" --state open --json number --jq '.[0].number')
    if [ -n "$open_issue" ]; then
      gh issue comment "$open_issue" --body-file issue_body.md
    else
      gh issue create --title "회귀 테스트 실패 (날짜)" --label "$ISSUE_LABEL" --body-file issue_body.md
    fi

- name: 회귀가 다시 통과하면 이슈 닫기
  if: success() && env.SUITE == 'regression'
  run: |
    for n in $(gh issue list --label "$ISSUE_LABEL" --state open --json number --jq '.[].number'); do
      gh issue close "$n" --comment "회귀 테스트가 다시 통과해서 닫습니다."
    done
```

- `if: failure()`는 **앞 단계 중 하나라도 실패했을 때만** 실행됩니다. 반대로 `success()`는 모두 성공했을 때입니다.
- `gh label create --force`는 라벨이 이미 있어도 에러 없이 넘어가서, 매번 실행해도 안전합니다.
- 기존 이슈를 찾을 때 제목이 아니라 **라벨**로 찾습니다. 제목에는 날짜가 들어가서 매번 달라지기 때문입니다.

## 3. 일부러 실패시켜서 확인하기

알림 기능은 **실패해야 동작하는 기능**이라, 테스트가 잘 통과하는 동안에는 제대로 만들었는지 알 수가 없습니다. 진짜 장애가 날 때까지 기다릴 수는 없으니 일부러 실패를 만들었습니다.

테스트 코드에 가짜로 실패하는 테스트를 넣는 대신, **API 서버 주소를 바꿀 수 있게** 했습니다.

```python
# api/booking_client.py
BASE_URL = os.getenv("BOOKER_BASE_URL") or "https://restful-booker.herokuapp.com"
```

수동 실행할 때 `booker_base_url` 입력값으로 잘못된 주소를 넣으면, API 테스트가 모두 404를 받고 실패합니다. 실제로 "서버 주소가 잘못 설정됐다", "API 서버가 응답하지 않는다" 같은 상황과 같습니다. 이 설정은 나중에 테스트 서버(스테이징)를 바꿔 가며 돌릴 때도 그대로 쓸 수 있습니다.

```bash
gh workflow run test.yml -f booker_base_url=https://restful-booker.herokuapp.com/wrong-path
```

세 가지 동작을 차례로 확인했습니다.

**① 첫 번째 실패 → 이슈 생성**

![자동으로 생성된 회귀 테스트 실패 이슈](/assets/img/posts/regression-alert/01-issue-created.png)
_실행 시각, 실행 기록 링크, 실패한 API 테스트 12개가 정리된 이슈가 자동으로 만들어졌다_

UI 테스트 6개는 API 서버와 상관없으니 그대로 통과했고, API 테스트 12개만 실패로 올라왔습니다. 이슈만 보고도 "API 쪽 전체가 404를 받는다 → 서버나 주소 문제"라고 바로 짐작할 수 있습니다.

**② 두 번째 실패 → 새 이슈 없이 댓글 추가**

같은 조건으로 한 번 더 실패시켰더니, 이슈 #2가 생기지 않고 #1에 같은 형식의 댓글이 붙었습니다.

**③ 정상 실행 → 이슈 자동 닫힘**

주소를 비우고 다시 실행하자 회귀 테스트 18개가 통과했고, 이슈 #1이 닫혔습니다.

```text
$ gh issue view 1 --json state
CLOSED
회귀 테스트가 다시 통과해서 닫습니다. https://github.com/judeinit/qa-automation-project/actions/runs/50746893887
```

## 4. 확인하다가 하나 더 고친 것

첫 번째 이슈를 보니, 준비 단계에서 실패한 테스트의 메시지가 `failed on setup with "assert 404 == 200` 처럼 **따옴표가 한쪽만 열린 채** 나왔습니다. pytest가 fixture 실패 메시지를 감싸는 형식을 첫 줄만 잘라서 생긴 문제였습니다.
의미는 통하지만 읽는 사람이 한 번 멈칫하게 되니, `(준비 단계 실패) assert 404 == 200` 형태로 정리했습니다.
"테스트 본문에서 실패했는지, 준비 단계에서 실패했는지"는 원인을 찾을 때 꽤 중요한 정보라서, 오히려 눈에 잘 띄게 표시한 셈입니다.

## 적용하면서 느낀 것

### 알림은 "많이"보다 "필요할 때만"

처음에는 회귀가 돌 때마다 결과를 이슈로 남길까도 생각했습니다. 하지만 매일 "통과했습니다" 이슈가 쌓이면 정작 실패했을 때 눈에 띄지 않습니다.
[토스닥터 글](/posts/toss-doctor/)에서 사람에게는 정말 사람이 봐야 할 실패만 남긴다고 했던 것처럼, 알림은 **실패했을 때만, 같은 문제는 한 번만** 오도록 만드는 게 핵심이라고 느꼈습니다.

### 알림 기능도 테스트해야 한다

"실패하면 알려 준다"는 기능은 평소에는 아무 일도 하지 않기 때문에, 고장 나 있어도 모릅니다. 정작 진짜 장애가 났을 때 알림이 안 오면 그때서야 알게 됩니다.
이번에 실패를 일부러 만들 수 있는 스위치(`booker_base_url`)를 넣어 둔 덕분에, 알림이 실제로 동작하는지 언제든 다시 확인할 수 있게 됐습니다. QA 입장에서 **"실패 경로도 테스트한다"**는 건 제품뿐 아니라 테스트 도구에도 똑같이 적용된다는 걸 배웠습니다.

### 아직 못 한 것

- UI 테스트가 실패했을 때는 이슈에 실패 스크린샷을 바로 보여 주면 좋겠습니다. 지금은 아티팩트를 내려받아야 볼 수 있습니다.
- 이슈 말고 메신저(Slack 등)로 알림을 받는 방법도 있습니다. 실제 팀에서는 그쪽을 더 많이 쓸 것 같습니다.
- 실패가 실제 버그인지, 테스트 코드 문제인지, 환경 문제인지는 아직 사람이 판단합니다.

## 참고

- [qa-automation-project](https://github.com/judeinit/qa-automation-project) — 이번에 수정한 저장소
- [GitHub Docs — Events that trigger workflows: schedule](https://docs.github.com/actions/using-workflows/events-that-trigger-workflows#schedule)
- [GitHub CLI — gh issue](https://cli.github.com/manual/gh_issue)
