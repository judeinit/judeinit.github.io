---
title: "버그투성이 계정에서도 내 테스트는 전부 통과했다 — 테스트가 버그를 잡는지 확인하기"
date: 2026-12-22 09:30:00 +0900
categories: [테스트 자동화, 실습]
tags: [selenium, pytest, 테스트설계, 결함검출, parametrize, saucedemo]
image:
  path: /assets/img/posts/problem-user/01-same-images.png
  alt: 모든 상품에 같은 강아지 사진이 나오는 problem_user의 상품 목록 화면
---

[결제 흐름 테스트](/posts/checkout-e2e-test/)를 만들고 나니 궁금해졌습니다. 테스트가 모두 통과한다는 건 **제품이 멀쩡하다**는 뜻일까요, 아니면 **테스트가 버그를 못 본다**는 뜻일까요?

확인할 방법이 있습니다. 연습 사이트 [Sauce Demo](https://www.saucedemo.com/)에는 버그를 일부러 넣어 둔 `problem_user` 계정이 있습니다. 같은 테스트를 이 계정으로 돌렸을 때 **실패해야 좋은 테스트**입니다.

## 계정만 바꿔서 돌리기

계정이 테스트 코드에 직접 적혀 있어서, 먼저 실행할 때 고를 수 있게 바꿨습니다.

```python
# conftest.py
parser.addoption("--sauce-user", default="standard_user")

# tests/conftest.py
@pytest.fixture
def sauce_user(request):
    return request.config.getoption("--sauce-user")
```

```bash
python -m pytest tests --ignore=tests/api --sauce-user problem_user
```

## 결과: 처음 만든 6개는 전부 통과했다

| 테스트 | problem_user 결과 |
|---|---|
| 로그인 3개, 상품 목록 1개, 장바구니 2개 (처음부터 있던 것) | **6개 모두 통과** |
| 결제 흐름 9개 (이번에 만든 것) | 6개 실패, 2개 통과, 1개 xfail |

화면은 이런 상태였는데도요.

![모든 상품에 같은 강아지 사진이 나오는 화면](/assets/img/posts/problem-user/01-same-images.png)
_상품 6개의 사진이 모두 같다. 하지만 "상품이 6개인가?"만 확인하는 테스트는 통과한다_

두 계정의 화면을 하나씩 비교해 보니 버그는 여섯 가지였습니다.

| 버그 | 처음 6개 | 결제 테스트 추가 후 |
|---|:-:|:-:|
| 모든 상품의 이미지가 같다 | 놓침 | 놓침 |
| 정렬을 바꿔도 순서가 그대로다 | 놓침 | 놓침 |
| 상품 3개는 장바구니에 담기지 않는다 | 놓침 | 잡음 |
| 상품 목록에서 Remove가 동작하지 않는다 | 놓침 | 놓침 |
| 상품 이름을 누르면 다른 상품이 열린다 | 놓침 | 놓침 |
| 성(Last Name)을 입력하면 이름 칸이 바뀐다 | 놓침 | 잡음 |

## 왜 놓쳤을까

**첫 번째 상품만 확인했습니다.** 장바구니 테스트는 항상 첫 상품을 담았는데, 그 상품은 멀쩡했습니다. 담기지 않는 건 세 번째, 네 번째, 여섯 번째 상품이었습니다.

**개수만 셌습니다.** 상품이 6개인지는 봤지만, 그 6개가 제대로 된 상품인지는 보지 않았습니다.

**같은 기능의 다른 경로를 빠뜨렸습니다.** 장바구니 화면의 Remove는 동작하고, 상품 목록 화면의 Remove는 동작하지 않았습니다. "빼기는 테스트했다"고 생각했지만 절반만 한 셈입니다.

## 놓친 버그를 잡는 테스트 추가하기

이유를 알고 나니 무엇을 추가할지 분명했습니다. 예를 들어 담기 테스트는 모든 상품을 확인하도록 했습니다.

```python
def test_every_product_can_be_added(inventory):
    names = inventory.get_product_names()
    failed = [name for i, name in enumerate(names)
              if inventory.click_item_button(i) != "Remove"]
    assert failed == [], f"담기지 않는 상품: {failed}"
```

첫 실패에서 멈추지 않고 **실패한 상품을 모아서** 알려 줍니다.

```text
AssertionError: 담기지 않는 상품:
['Sauce Labs Bolt T-Shirt', 'Sauce Labs Fleece Jacket', 'Test.allTheThings() T-Shirt (Red)']
```

### 우연히 통과하는 테스트 조심하기

정렬 테스트에는 함정이 있었습니다. 처음 화면이 이미 이름 오름차순이라, "오름차순을 고르면 오름차순인가?"는 **정렬이 고장 나 있어도 통과**합니다. 그래서 반대로 정렬한 다음 되돌리고, 순서가 실제로 바뀌었는지도 확인했습니다.

### 실패 이유가 바로 보이게 하기

이름 칸이 바뀌는 버그는 결제 테스트가 이미 잡고 있었지만, 메시지가 `TimeoutException`뿐이라 원인을 알 수 없었습니다. 주문 확인 화면으로 넘어가지 못해 기다리다 끝난 것입니다. 입력값을 직접 확인하는 테스트를 하나 추가했더니 이렇게 나옵니다.

```text
assert ('t', '', '12345') == ('Jude', 'Test', '12345')
```

성에 "Test"를 입력했는데 이름 칸에 마지막 글자 `t`가 들어가고, 성은 비어 있습니다. 이 한 줄이면 버그 리포트를 쓸 수 있습니다.

## 최종 결과

테스트 9개를 추가해 UI 테스트는 24개가 됐고, 여섯 가지 버그를 모두 잡습니다.

| 계정 | 통과 | 실패 | xfail |
|---|:-:|:-:|:-:|
| standard_user (정상) | 23 | 0 | 1 |
| problem_user (버그 있음) | 8 | 15 | 1 |

실패는 15개지만 버그는 6개입니다. 정렬 버그 하나로 테스트 4개가, 이름 칸 버그 하나로 5개가 실패했습니다. **실패한 테스트 수가 곧 버그 수는 아닙니다.** 리포트할 때는 원인별로 묶어야 합니다.

CI에서도 수동 실행할 때 계정을 고를 수 있게 했습니다. `problem_user`는 실패하는 게 정상이라 [실패 알림 이슈](/posts/regression-failure-issue/)는 만들지 않도록 뺐습니다.

## 느낀 것

초록불만 보고 있었다면 제 테스트가 이렇게 많이 놓친다는 걸 몰랐을 겁니다. 테스트 개수나 통과율보다 중요한 질문은 **"제품이 고장 났을 때 이 테스트가 실패하는가"**였습니다.

실무에는 `problem_user` 같은 계정이 없습니다. 대신 이미 나왔던 버그를 쓸 수 있습니다. 버그를 고치기 전 빌드에서 테스트를 돌려 보고, 실패하지 않으면 그 버그를 잡는 테스트를 추가하는 식입니다.

한계도 있습니다. 이번에는 정답지를 보고 테스트를 추가했으니 여섯 개를 다 잡은 건 당연합니다. 처음 보는 버그도 잡는지는 `error_user`, `visual_user` 같은 다른 계정으로 확인해 봐야 합니다.

## 참고

- [qa-automation-project](https://github.com/judeinit/qa-automation-project) — 전체 코드 (`tests/test_catalog.py`)
- [결제 흐름 E2E 테스트를 만들다가 0달러 주문을 발견했다](/posts/checkout-e2e-test/)
