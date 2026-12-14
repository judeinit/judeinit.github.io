---
title: "한 번도 안 돌던 CI를 켰더니 테스트가 깨졌다 — 실패 스크린샷으로 원인 찾기"
date: 2026-12-14 15:00:00 +0900
categories: [테스트 자동화, 트러블슈팅]
tags: [selenium, pytest, github-actions, ci, chrome, 트러블슈팅, 테스트자동화]
image:
  path: /assets/img/posts/ci-flaky-cart/01-actions-runs.png
  alt: 실패 다섯 번 끝에 초록색이 된 GitHub Actions 실행 기록
---

포트폴리오로 만들어 둔 [qa-automation-project](https://github.com/judeinit/qa-automation-project)를 정리하다가 이상한 점을 발견했습니다.
README에는 CI 배지까지 달려 있는데, **GitHub Actions가 한 번도 실행된 적이 없었습니다.**
처음으로 CI를 돌려 보니 테스트 하나가 실패했고, 원인을 찾기까지 모두 다섯 번 실패했습니다. 그 과정을 정리합니다.

## 프로젝트 소개

[Sauce Demo](https://www.saucedemo.com)라는 연습용 쇼핑몰을 대상으로 한 Selenium + Pytest 웹 자동화 테스트입니다. Page Object Model(POM)로 화면별 코드를 나눴고, 테스트는 6개입니다.

| 파일 | 테스트 |
|---|---|
| `test_login.py` | 로그인 성공, 잘못된 비밀번호, 아이디 미입력 |
| `test_inventory_cart.py` | 상품 6개 표시, 장바구니 담기, **장바구니에서 빼기** |

## 1. 정리하다 발견한 문제

저장소를 정리하면서 몇 가지를 손봤습니다.

- 실수로 올라가 있던 `__pycache__` 파일을 지우고 `.gitignore`를 추가
- README의 CI 배지 주소가 예전 계정 이름으로 되어 있어서 수정

그런데 커밋 기록을 보니 워크플로 파일은 있는데 **실행 기록이 0건**이었습니다. 배지만 달려 있고 실제로는 한 번도 검증되지 않은 CI였던 셈입니다.
정리 커밋을 올리자 CI가 처음으로 돌았고, 결과는 실패였습니다.

## 2. 첫 번째 실패 — "장바구니가 비어 있어야 함"

```text
tests/test_inventory_cart.py::test_remove_from_cart FAILED
E   AssertionError: 장바구니가 비어있어야 함
E   assert 1 == 0
========================= 1 failed, 5 passed =========================
```

6개 중 5개는 통과하고, **장바구니에서 상품을 빼는 테스트**만 실패했습니다. 상품을 담고, 장바구니로 가서, Remove 버튼을 누른 뒤 장바구니가 비었는지 확인하는 테스트입니다.

```python
def test_remove_from_cart(driver):
    login(driver)
    inventory = InventoryPage(driver)
    inventory.add_first_item_to_cart()
    inventory.go_to_cart()
    cart = CartPage(driver)
    cart.remove_first_item()
    items = cart.get_cart_items()
    assert len(items) == 0, "장바구니가 비어있어야 함"
```

처음에는 흔한 **타이밍 문제**라고 생각했습니다. 버튼을 누르자마자 개수를 세면, 화면이 아직 갱신되기 전이라 1개로 셀 수 있으니까요.
그래서 "상품이 화면에서 사라질 때까지 기다리기"를 넣었는데, 이번에는 **기다리다가 시간 초과**로 실패했습니다.

## 3. 추측을 멈추고 증거를 남기기

CI는 내 컴퓨터가 아닌 GitHub의 서버에서 화면 없이(headless) 돌기 때문에, 실패한 순간 화면이 어땠는지 알 수 없습니다.
계속 추측으로 고치는 대신, **테스트가 실패하면 그 순간의 스크린샷과 HTML을 남기도록** 바꿨습니다.

`conftest.py`에 pytest 훅을 추가합니다.

```python
# 테스트가 실패하면 스크린샷과 페이지 HTML을 reports/ 폴더에 남긴다.
@pytest.hookimpl(hookwrapper=True)
def pytest_runtest_makereport(item, call):
    outcome = yield
    report = outcome.get_result()
    if report.when == "call" and report.failed:
        driver = item.funcargs.get("driver")
        if driver is not None:
            import os
            os.makedirs("reports", exist_ok=True)
            driver.save_screenshot(f"reports/{item.name}.png")
            with open(f"reports/{item.name}.html", "w", encoding="utf-8") as f:
                f.write(driver.page_source)
```

그리고 워크플로 마지막에, 실패했을 때만 이 폴더를 **아티팩트**로 올리는 단계를 붙입니다.

```yaml
    - name: 실패 스크린샷 업로드
      if: failure()
      uses: actions/upload-artifact@v4
      with:
        name: failure-reports
        path: reports/
```

이제 CI가 실패하면 실행 화면의 Artifacts에서 파일을 내려받을 수 있습니다.

![실패한 실행의 Summary 화면. 오른쪽에 Artifacts 1개가 보인다](/assets/img/posts/ci-flaky-cart/02-failed-run.png)
_실패한 실행의 Summary. 오른쪽 Artifacts에 실패 스크린샷이 담겨 있다_

## 4. 스크린샷이 알려 준 것

내려받은 스크린샷을 열어 보니, **Remove 버튼을 눌렀는데도 상품이 그대로** 있었습니다. 15초를 기다려도 마찬가지였습니다.

![장바구니에 상품 1개와 Remove 버튼이 그대로 남아 있는 화면](/assets/img/posts/ci-flaky-cart/03-failure-screenshot.png)
_15초를 기다린 뒤에도 상품과 Remove 버튼이 그대로 남아 있다_

타이밍 문제였다면 기다리면 해결됐어야 합니다. 클릭이 **아예 먹히지 않았다**는 뜻이었습니다.

버튼이 준비될 때까지 기다린 뒤 누르도록 바꿔도 결과는 같았습니다. 그래서 테스트 코드 말고 **브라우저 쪽**을 의심하기 시작했습니다.

## 5. 원인 — Chrome의 "비밀번호 유출" 경고

Sauce Demo의 로그인 비밀번호는 누구나 아는 공개 값입니다.
최근 Chrome은 로그인할 때 쓴 비밀번호가 **유출된 비밀번호 목록에 있으면 경고 창**을 띄웁니다. 연습 사이트의 공개 비밀번호는 당연히 이 목록에 있습니다.

이 경고 창은 웹 페이지가 아니라 브라우저가 띄우는 창이라서, 페이지 HTML에는 보이지 않습니다. 대신 이 창이 떠 있는 동안 **페이지 클릭이 제대로 전달되지 않을 수 있습니다.**
로그인 직후 바로 확인하는 테스트는 통과하고, 몇 단계 뒤에 버튼을 누르는 테스트만 실패한 것도 이걸로 설명이 됩니다.

테스트용 브라우저에서는 비밀번호 저장과 유출 검사가 필요 없으니 꺼 버렸습니다.

```python
options = Options()
# 연습 사이트의 공개 비밀번호로 로그인하면 Chrome이 "비밀번호 유출" 경고 창을 띄워
# 클릭을 막을 수 있으므로, 테스트 브라우저에서는 비밀번호 관리 기능을 끈다.
options.add_experimental_option("prefs", {
    "credentials_enable_service": False,
    "profile.password_manager_enabled": False,
    "profile.password_manager_leak_detection": False,
})
options.add_argument("--disable-features=PasswordLeakDetection,PasswordManagerOnboarding")
```

> 경고 창은 스크린샷에 찍히지 않아서 눈으로 직접 확인하지는 못했습니다. 다만 이 설정 하나만 바꾸자 그전까지 매번 실패하던 테스트가 바로 통과했기 때문에, 원인으로 보고 있습니다.
{: .prompt-info }

## 6. 결과 — 6개 모두 통과

```text
============================== 6 passed in 24.97s ==============================
```

![6개 테스트가 모두 통과한 GitHub Actions 실행 화면](/assets/img/posts/ci-flaky-cart/04-success-run.png)
_여섯 번째 시도에서 처음으로 초록색이 됐다_

맨 위 사진이 전체 기록입니다. 실패 다섯 번 끝에 초록색 하나. 이제 README의 CI 배지도 진짜 결과를 보여 줍니다.

참고로, 처음에 넣은 "기다리기" 코드도 그대로 두었습니다. 클릭이 막히는 문제와 별개로, 버튼을 누른 직후에는 화면 갱신을 기다리는 게 맞기 때문입니다.

```python
def remove_first_item(self):
    wait = WebDriverWait(self.driver, 15)
    # 장바구니 화면이 다 그려져서 제거 버튼을 누를 수 있을 때까지 기다린다.
    button = wait.until(EC.element_to_be_clickable(self.REMOVE_BUTTON))
    before = len(self.get_cart_items())
    button.click()
    # 장바구니 상품 수가 줄어들 때까지 기다린다.
    wait.until(lambda d: len(d.find_elements(*self.CART_ITEM)) < before)
```

## 배운 것

**1. 돌지 않는 CI는 없는 것과 같다**
배지가 달려 있어서 당연히 돌고 있다고 생각했습니다. 자동화는 만드는 것보다 **계속 돌고 있는지 확인하는 것**이 더 중요하다는 걸 느꼈습니다.

**2. 추측으로 고치지 말고, 실패한 순간을 남기자**
처음 두 번은 "아마 타이밍 문제겠지" 하고 고쳤고, 둘 다 틀렸습니다. 실패 스크린샷을 남기고 나서야 "기다려도 안 된다 → 클릭 자체가 안 먹힌다"로 방향을 바꿀 수 있었습니다.
버그 리포트에 스크린샷을 첨부하는 것과 같은 이유입니다. 자동화 테스트도 **실패했을 때 증거를 남겨야** 원인을 찾을 수 있습니다.

**3. 테스트가 실패했다고 제품이 고장 난 건 아니다**
이번 실패는 쇼핑몰의 버그가 아니라 **테스트 환경(브라우저 설정)** 문제였습니다. 자동화 테스트가 실패하면 "제품 문제인지, 테스트 코드 문제인지, 환경 문제인지"를 먼저 나눠 보는 습관이 필요하다고 생각합니다.

## 참고

- [qa-automation-project](https://github.com/judeinit/qa-automation-project) — 이 글의 코드
- [pytest — Hooks](https://docs.pytest.org/en/stable/how-to/writing_hook_functions.html)
- [GitHub Actions — Storing workflow data as artifacts](https://docs.github.com/actions/using-workflows/storing-workflow-data-as-artifacts)
