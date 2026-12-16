---
title: "Selenium으로 짠 테스트를 Playwright로 옮겨 봤다 — 11초가 0.4초가 된 이유"
date: 2026-12-16 09:00:00 +0900
categories: [테스트 자동화, 실습]
tags: [playwright, selenium, pytest, 웹자동화, 테스트자동화, 비교]
image:
  path: /assets/img/posts/selenium-to-playwright/01-playwright-run.png
  alt: Playwright 테스트가 GitHub Actions에서 통과한 화면
---

QA 엔지니어 채용 공고를 보다 보면 **Playwright**가 자주 보입니다. 지금 제 자동화 프로젝트는 Selenium으로 되어 있어서, 같은 테스트를 Playwright로 옮겨 보며 무엇이 다른지 직접 비교해 봤습니다.

> - 원본: [qa-automation-project](https://github.com/judeinit/qa-automation-project)의 Selenium UI 테스트 6개
> - 실습 코드: [qa-study / 01-selenium-to-playwright](https://github.com/judeinit/qa-study/tree/main/practice/01-selenium-to-playwright)
{: .prompt-info }

## 무엇을 옮겼나

[Sauce Demo](https://www.saucedemo.com) 연습 쇼핑몰의 로그인 3개, 상품·장바구니 3개 테스트입니다. 공정하게 비교하려고 **Page Object Model 구조와 시나리오는 그대로** 두고 도구만 바꿨습니다.

| 테스트 | 내용 |
|---|---|
| 로그인 | 정상 로그인, 잘못된 비밀번호, 아이디 미입력 |
| 상품·장바구니 | 상품 6개 표시, 장바구니 담기, 장바구니에서 빼기 |

설치는 `pytest-playwright` 하나면 됩니다. pytest에 `page` 픽스처가 생겨서 브라우저 열고 닫는 코드를 직접 쓰지 않아도 됩니다.

```bash
pip install pytest pytest-playwright
python -m playwright install chromium
```

## 코드 비교

### 1. 요소 찾기와 입력

**Selenium**은 동작할 때마다 요소를 찾습니다.

```python
class LoginPage:
    def enter_username(self, username):
        self.driver.find_element(By.ID, "user-name").send_keys(username)

    def enter_password(self, password):
        self.driver.find_element(By.ID, "password").send_keys(password)

    def click_login(self):
        self.driver.find_element(By.ID, "login-button").click()
```

**Playwright**는 `locator`로 "어디를 찾을지"만 정의해 두고, 실제로 쓸 때 찾습니다.

```python
class LoginPage:
    def __init__(self, page: Page):
        self.page = page
        self.username = page.locator("#user-name")
        self.password = page.locator("#password")
        self.login_button = page.locator("#login-button")
        self.error_message = page.locator("[data-test='error']")

    def login(self, username, password):
        self.username.fill(username)
        self.password.fill(password)
        self.login_button.click()
```

Page Object의 요소가 한눈에 보여서, 화면이 바뀌었을 때 어디를 고쳐야 할지 찾기가 더 쉬웠습니다.

### 2. 기다리기 — 가장 큰 차이

[지난번 CI 트러블슈팅](/posts/ci-failed-cart-test/)에서 장바구니 빼기 테스트 때문에 고생했습니다. 그때 Selenium 쪽에는 이런 코드를 넣었습니다.

```python
# Selenium
def remove_first_item(self):
    wait = WebDriverWait(self.driver, 15)
    # 장바구니 화면이 다 그려져서 제거 버튼을 누를 수 있을 때까지 기다린다.
    button = wait.until(EC.element_to_be_clickable(self.REMOVE_BUTTON))
    before = len(self.get_cart_items())
    button.click()
    # 장바구니 상품 수가 줄어들 때까지 기다린다.
    wait.until(lambda d: len(d.find_elements(*self.CART_ITEM)) < before)
```

Playwright로 옮기니 이렇게 됐습니다.

```python
# Playwright
def remove_first_item(self):
    self.items.first.get_by_role("button", name="Remove").click()
```

```python
# 테스트
cart.remove_first_item()
expect(cart.items).to_have_count(0)
```

Playwright는 **클릭하기 전에 요소가 보이고 누를 수 있을 때까지 알아서 기다리고**, `expect`는 **조건이 맞을 때까지 기다렸다가** 확인합니다(기본 5초). 기다리기 코드를 직접 쓸 필요가 없었습니다.

`get_by_role("button", name="Remove")`처럼 **사용자 눈에 보이는 이름**으로 버튼을 찾을 수 있다는 점도 좋았습니다. CSS 클래스 이름이 바뀌어도 버튼 글자가 그대로면 테스트가 깨지지 않습니다.

### 3. Chrome 비밀번호 경고

Selenium에서는 Chrome이 "비밀번호 유출" 경고를 띄워 클릭을 막는 바람에 브라우저 설정을 직접 꺼야 했습니다. Playwright는 **아무 설정 없이** 통과했습니다.
Playwright는 테스트마다 깨끗한 브라우저 환경(context)을 새로 만들어 쓰기 때문에, 이런 브라우저 부가 기능에 덜 휘둘리는 것으로 보입니다.

### 4. 실패했을 때 남는 기록

Selenium에서는 실패 스크린샷을 남기려고 `conftest.py`에 pytest 훅을 직접 짰습니다. Playwright는 옵션만 주면 됩니다.

```ini
[pytest]
addopts = --browser chromium --tracing retain-on-failure --screenshot only-on-failure --output test-results
```

여기서 **trace**가 특히 좋았습니다. 실패한 테스트의 클릭 단계마다 화면, 콘솔, 네트워크 요청을 기록해 두고, 나중에 타임라인처럼 되감아 볼 수 있습니다. 지난번처럼 "스크린샷 한 장으로 원인을 추리하는" 상황이 훨씬 줄어들 것 같습니다.

```bash
python -m playwright show-trace test-results/<테스트 폴더>/trace.zip
```

## 실행 결과

GitHub Actions에서 두 버전을 각각 돌려 비교했습니다.

![qa-study 저장소의 Playwright 실습 워크플로가 성공한 화면](/assets/img/posts/selenium-to-playwright/01-playwright-run.png)
_qa-study의 Playwright 실습 워크플로. 6개 테스트 모두 통과_

| 항목 | Selenium | Playwright |
|---|---|---|
| 6개 실행 시간 | 약 15.7초 | 약 3.1초 |
| 장바구니 빼기 테스트 | **약 11초** | **약 0.4초** |
| 기다리기 코드 | `WebDriverWait` 직접 작성 | 없음 |
| Chrome 비밀번호 경고 | 설정 직접 끄기 | 대응 필요 없음 |
| 실패 기록 | 훅 직접 작성 (스크린샷 + HTML) | 옵션 하나 (스크린샷 + trace) |
| 코드 줄 수 (pages + tests + conftest) | 180줄 | 111줄 |

### 장바구니 빼기가 11초나 걸린 이유

결과를 보고 가장 놀란 부분입니다. 다른 테스트는 1초 안팎인데 장바구니 빼기만 11초가 걸렸습니다.

원인은 Selenium 드라이버에 걸어 둔 **암묵적 대기(implicit wait) 5초**였습니다.

```python
driver.implicitly_wait(5)
```

`find_elements`는 요소를 **하나도 못 찾으면 5초를 꽉 채워 기다린 뒤** 빈 목록을 돌려줍니다. 그런데 "상품이 사라졌는지" 확인하는 건 바로 **아무것도 없어야 성공**하는 상황입니다.

- 상품 수가 줄었는지 기다리는 코드에서 한 번 → 5초
- 테스트에서 장바구니가 비었는지 확인할 때 또 한 번 → 5초

테스트는 통과했지만, **없어야 정상인 것을 확인할 때마다 5초씩** 버리고 있었던 셈입니다. 테스트가 늘어나면 CI 시간이 쓸데없이 길어지는 원인이 됩니다.

Playwright의 `expect(...).to_have_count(0)`는 조건이 맞는 순간 바로 끝나기 때문에 0.4초면 충분했습니다.

> 공정하게 말하면, 이건 Selenium 자체가 느리다기보다 **암묵적 대기와 명시적 대기를 섞어 쓴 제 코드의 문제**입니다. 그래도 Playwright는 이런 실수를 하기 어려운 구조라는 점이 큰 차이로 느껴졌습니다.
{: .prompt-warning }

## 배운 것

**1. 도구를 바꿔 보니 기존 코드의 문제가 보였다**
Selenium 코드만 보고 있을 때는 11초가 걸리는 걸 이상하게 생각하지 않았습니다. 같은 테스트를 다른 도구로 짜서 나란히 놓으니 차이가 눈에 들어왔습니다. 비교 자체가 좋은 리뷰 방법이었습니다.

**2. "없어야 정상"인 검증은 조심해야 한다**
요소가 사라졌는지, 에러 메시지가 안 떴는지처럼 **없음을 확인하는 테스트**는 대기 방식에 따라 느려지거나, 너무 일찍 확인해서 잘못 통과하기도 쉽습니다. 앞으로 이런 검증을 쓸 때는 대기 방식을 먼저 확인하려고 합니다.

**3. 기다리기는 도구에게 맡기는 게 안정적이다**
지난번 CI 실패 때 기다리기 코드를 세 번이나 고쳤습니다. Playwright처럼 대기를 도구가 책임지는 구조라면, 그 시간에 테스트 시나리오를 더 고민할 수 있겠다는 생각이 들었습니다.

## 추가: Selenium 쪽 11초 고치기

글을 올린 뒤 바로 Selenium 프로젝트를 고쳤습니다. 드라이버 전체에 걸던 `implicitly_wait(5)`를 없애고, **필요한 곳에서만 무엇을 기다리는지 적는 명시적 대기**로 바꿨습니다. 대기 코드는 페이지 객체들이 함께 쓰는 `BasePage`에 모았습니다.

```python
class BasePage:
    TIMEOUT = 10

    def __init__(self, driver):
        self.driver = driver
        self.wait = WebDriverWait(driver, self.TIMEOUT)

    def find(self, locator):
        """요소가 화면에 보일 때까지 기다렸다가 돌려준다."""
        return self.wait.until(EC.visibility_of_element_located(locator))

    def find_clickable(self, locator):
        """요소를 누를 수 있을 때까지 기다렸다가 돌려준다."""
        return self.wait.until(EC.element_to_be_clickable(locator))

    def count_now(self, locator):
        """기다리지 않고 지금 화면에 있는 개수를 센다."""
        return len(self.driver.find_elements(*locator))
```

| | 고치기 전 | 고친 뒤 |
|---|---|---|
| 장바구니 빼기 테스트 | 약 11초 | **약 1.2초** |

CI에 `--durations` 옵션을 붙여 단계별 시간도 찍어 봤습니다. 그랬더니 이번엔 **첫 UI 테스트의 준비(setup)에만 약 13초**가 걸리는 게 보였습니다. 테스트 코드가 아니라 Chrome과 드라이버를 처음 띄우는 시간이고, 실행할 때마다 들쭉날쭉했습니다. 이 부분은 테스트마다 브라우저를 새로 띄우는 구조와도 관련이 있어서, 다음에 따로 살펴보려고 합니다.

## 다음에 해 볼 것

- Selenium에서 첫 브라우저 실행이 오래 걸리는 원인 살펴보기
- Playwright의 trace를 일부러 실패를 만들어서 직접 열어 보기
- 여러 브라우저(Firefox, WebKit)에서 같은 테스트 돌려 보기

## 참고

- 실습 코드: [qa-study / 01-selenium-to-playwright](https://github.com/judeinit/qa-study/tree/main/practice/01-selenium-to-playwright)
- 원본 Selenium 코드: [qa-automation-project](https://github.com/judeinit/qa-automation-project)
- [Playwright for Python — Auto-waiting](https://playwright.dev/python/docs/actionability)
- [Playwright for Python — Trace viewer](https://playwright.dev/python/docs/trace-viewer)
- [Selenium — Waiting strategies](https://www.selenium.dev/documentation/webdriver/waits/)
