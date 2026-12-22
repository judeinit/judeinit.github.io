---
title: "결제 흐름 E2E 테스트를 만들다가 0달러 주문을 발견했다"
date: 2026-12-22 09:00:00 +0900
categories: [테스트 자동화, 실습]
tags: [selenium, pytest, e2e, page-object-model, parametrize, xfail, decimal]
image:
  path: /assets/img/posts/checkout-e2e/01-empty-cart-order.png
  alt: 상품 없이 총액 0달러로 주문을 확정할 수 있는 화면
---

제 [자동화 프로젝트](https://github.com/judeinit/qa-automation-project)의 UI 테스트는 6개뿐이었습니다. 로그인 3개, 상품 목록 1개, 장바구니 2개. 쇼핑몰([Sauce Demo](https://www.saucedemo.com))을 테스트하면서 정작 **물건을 사는 데까지는 가 보지 않은** 셈입니다.
그래서 결제 흐름을 끝까지 따라가는 테스트를 추가했고, 그 과정에서 예상하지 못한 문제를 하나 찾았습니다.

## 무엇을 확인할까

| 테스트 | 확인하는 것 | 건수 |
|---|---|---|
| 주문 완료 | 로그인 → 담기 → 배송 정보 → 주문 확인 → 완료 | 1 |
| 필수 입력 | 이름·성·우편번호를 하나씩 비우면 막히는가 | 3 |
| 금액 계산 | 상품 합계 + 세금 = 총액이 맞는가 (상품 1·3·6개) | 3 |
| 취소 | 결제를 취소해도 장바구니가 그대로인가 | 1 |
| 빈 장바구니 | 상품 없이 결제할 수 없는가 | 1 |

이 중 **주문 완료 하나만 스모크 테스트**에 넣었습니다. 쇼핑몰에서 주문이 안 되면 다른 기능이 멀쩡해도 배포할 수 없으니까요. 나머지는 회귀 테스트에서 돕니다.

## 1. 주문 완료까지 한 번에

```python
@pytest.mark.smoke
def test_checkout_complete(driver, inventory):
    names = start_checkout(inventory, item_count=2)

    info = CheckoutInfoPage(driver)
    info.fill("Jude", "Test", "12345")
    info.click_continue()

    overview = CheckoutOverviewPage(driver)
    assert overview.get_item_names() == names
    overview.finish()

    complete = CheckoutCompletePage(driver)
    complete.wait_until_open()
    assert complete.get_header() == "Thank you for your order!"
    assert inventory.count_now(inventory.CART_BADGE) == 0
```

완료 문구만 보지 않고 두 가지를 더 확인합니다. **담은 상품이 주문 확인 화면에 그대로 있는지**, 그리고 **주문이 끝난 뒤 장바구니가 비었는지**입니다. 엉뚱한 상품이 주문돼도 "Thank you" 문구는 똑같이 나올 수 있기 때문입니다.

## 2. 금액은 화면을 믿지 않고 직접 계산한다

```python
prices = overview.get_item_prices()
expected_tax = (sum(prices) * TAX_RATE).quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)

assert overview.get_subtotal() == sum(prices)
assert overview.get_tax() == expected_tax
assert overview.get_total() == sum(prices) + expected_tax
```

금액에는 `float` 대신 `Decimal`을 썼습니다. 파이썬에서 `0.1 + 0.2`는 `0.30000000000000004`가 되기 때문에, `float`으로 비교하면 멀쩡한 금액도 틀렸다고 나올 수 있습니다.

세율 8%는 사이트 어디에도 적혀 있지 않아서 **화면에 나온 금액에서 역산한 값**입니다. 실무라면 이 숫자는 화면이 아니라 기획서에서 가져와야 합니다. 화면에서 가져온 기준으로 화면을 검증하면, 처음부터 틀린 세율이었어도 통과해 버립니다.

### 테스트가 정말 틀린 금액을 잡는지

통과한 테스트만 보고는 제대로 검사하는지 알 수 없습니다. 그래서 세율을 잠깐 7%로 바꿔 돌려 봤습니다.

```text
AssertionError: 세금은 상품 합계의 8%여야 함
assert Decimal('4.48') == Decimal('3.92')
```

금액이 어긋나면 확실히 실패합니다.

## 3. 빈 장바구니로 주문이 된다

마지막으로 "상품이 없으면 결제할 수 없어야 한다"는 테스트를 넣었는데, 실패했습니다. 테스트를 잘못 짠 줄 알았지만 그대로 따라가 보니 **아무것도 담지 않고도 주문이 끝까지 완료**됐습니다.

![상품 없이 총액이 0달러인 주문 확인 화면](/assets/img/posts/checkout-e2e/01-empty-cart-order.png)
_상품 목록이 비어 있고 총액이 $0.00인데 Finish 버튼을 누를 수 있다. 누르면 주문 완료 화면이 나온다_

버그 리포트로 쓴다면 이렇게 됩니다.

| 항목 | 내용 |
|---|---|
| 재현 절차 | 로그인 → 상품을 담지 않고 장바구니 → Checkout → 배송 정보 입력 → Finish |
| 기대 결과 | 장바구니가 비어 있으면 결제 단계로 넘어갈 수 없다 |
| 실제 결과 | $0.00 주문이 완료되고 완료 문구가 나온다 |

다만 이 사이트에는 기획서가 없습니다. "막아야 한다"는 건 일반적인 쇼핑몰을 기준으로 한 **제 판단**입니다. 실무라면 버그로 단정하기 전에 의도한 동작인지 먼저 물어봤을 겁니다.

### 고칠 수 없는 문제는 xfail로 표시한다

제가 고칠 수 있는 사이트가 아니니 이 테스트는 계속 실패합니다. 그대로 두면 회귀 테스트가 매일 실패하고, [어제 만든 실패 알림](/posts/regression-failure-issue/)도 매일 울립니다. 그렇다고 테스트를 지우면 발견한 문제도 같이 사라집니다.
이럴 때 쓰는 것이 pytest의 `xfail`(실패가 예상됨)입니다.

```python
@pytest.mark.xfail(strict=True, raises=AssertionError,
                   reason="빈 장바구니로도 결제 단계에 들어갈 수 있음")
def test_checkout_with_empty_cart_is_blocked(driver, inventory):
    ...
```

- 실패해도 전체 결과는 통과로 처리되고, 리포트에는 `XFAIL`로 남습니다.
- `strict=True`를 주면 **반대로 통과했을 때 실패**합니다. 사이트가 고쳐지면 바로 알 수 있습니다.
- `raises=AssertionError`는 예상한 이유로 실패했을 때만 인정합니다. 로그인이 안 되는 것 같은 다른 문제가 `XFAIL`에 묻히지 않습니다.

## 결과

| | 전 | 후 |
|---|---|---|
| UI 테스트 | 6개 | 15개 |
| 스모크 | 5개 | 6개 |
| 회귀 전체 | 18개 | 27개 (26개 통과, 1개 xfail) |
| 회귀 실행 시간 (CI) | 약 18초 | 약 31초 |

## 느낀 것

**정상 흐름만 봤다면 못 찾았을 문제였습니다.** 상품을 담고 주문하는 테스트는 한 번에 통과했습니다. 문제는 "아무것도 안 담으면?"이라고 물었을 때 나왔습니다. 자동화 코드를 짜는 것과 무엇을 확인할지 떠올리는 것은 다른 일이고, 뒤쪽은 수동 테스트에서 하던 고민 그대로였습니다.

**알려진 문제를 다루는 방법도 테스트 설계의 일부**라는 것도 배웠습니다. 늘 실패하는 테스트가 하나 있으면 진짜 실패가 묻힙니다.

다음 글에서는 Sauce Demo가 일부러 버그를 넣어 둔 `problem_user` 계정으로 같은 테스트를 돌려, [테스트가 버그를 얼마나 잡아내는지 확인했습니다](/posts/problem-user-test/).

## 참고

- [qa-automation-project](https://github.com/judeinit/qa-automation-project) — 전체 코드 (`tests/test_checkout.py`, `pages/checkout_page.py`)
- [pytest 문서 — skip and xfail](https://docs.pytest.org/en/stable/how-to/skipping.html)
- [Python 문서 — decimal](https://docs.python.org/ko/3/library/decimal.html)
