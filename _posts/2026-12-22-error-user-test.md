---
title: "처음 보는 버그도 잡을까? — 테스트를 고치지 않고 error_user에 돌려 봤다"
date: 2026-12-22 10:25:00 +0900
categories: [테스트 자동화, 실습]
tags: [selenium, pytest, 테스트설계, 결함검출, 콘솔로그, saucedemo]
image:
  path: /assets/img/posts/error-user/01-missing-description.png
  alt: 상품 설명이 빠진 채로 나오는 error_user의 상품 상세 화면
---

[지난 글](/posts/problem-user-test/)에서 버그를 심어 둔 `problem_user` 계정으로 테스트를 점검하고, 놓친 버그를 잡도록 보강했습니다. 그런데 그건 정답지를 보고 추가한 테스트라 다 잡는 게 당연했습니다.

이번에는 순서를 바꿨습니다. 또 다른 버그 계정인 `error_user`에 **테스트를 한 줄도 고치지 않고** 먼저 돌린 다음, 화면을 직접 조사해서 무엇을 놓쳤는지 확인했습니다.

## 결과: 버그 7개 중 6개를 잡았다

UI 테스트 24개 중 12개가 통과하고 11개가 실패했습니다(나머지 1개는 xfail).

| 버그 | 고치지 않은 테스트로 |
|---|:-:|
| 정렬을 바꾸면 "Sorting is broken!" 경고 창이 뜬다 | 잡음 |
| 상품 3개가 장바구니에 담기지 않는다 | 잡음 |
| 상품 목록에서 Remove가 동작하지 않는다 | 잡음 |
| 성(Last Name)을 입력해도 칸이 비어 있다 | 잡음 |
| 성이 비어 있어도 다음 단계로 넘어간다 | 잡음 |
| Finish를 눌러도 주문이 완료되지 않는다 | 잡음 |
| 상품 상세 화면에 설명이 나오지 않는다 | **놓침** |

다만 앞의 네 개는 `problem_user`에서도 문제가 있던 기능이라, 그때 보강한 테스트가 잡은 것이 많습니다. 처음 보는 유형은 아래 세 개였고, **세 개 중 두 개**를 잡았습니다. 둘 다 결제 흐름 테스트가 잡았습니다.

## 놓친 하나: 설명이 사라진 상세 화면

![상품 설명이 없는 상세 화면](/assets/img/posts/error-user/01-missing-description.png)
_상품 이름과 가격 사이에 있어야 할 설명이 통째로 없다_

상세 화면을 여는 테스트는 있었지만 **상품 이름이 맞는지만** 확인했습니다. 화면을 열어 봤다고 그 화면을 다 테스트한 건 아니었습니다.

이 버그는 눈으로 찾은 게 아닙니다. 두 계정의 브라우저 콘솔을 비교하다가 `error_user`에서만 이런 오류를 발견하고 나서야 화면을 다시 봤습니다.

```text
Error: This component failed to render!
```

그래서 상세 화면의 설명과 가격이 **목록에 나온 것과 같은지** 비교하는 테스트를 추가했습니다. 설명 문구를 코드에 적어 두지 않고 목록과 비교하니, 문구가 바뀌어도 테스트를 고칠 필요가 없습니다.

```text
AssertionError: 목록과 다르게 나온 상품 (설명, 가격): {'Sauce Labs Backpack': ('', '$29.99'), ...}
```

## 실패 원인을 콘솔에서 가져오기

Finish 버튼 버그는 잡았지만, 메시지가 아쉬웠습니다.

```text
selenium.common.exceptions.TimeoutException: Message:
```

"완료 화면을 기다리다 끝났다"는 것뿐이라 버튼이 안 눌린 건지, 서버가 느린 건지 알 수 없습니다. 그래서 테스트가 실패하면 **브라우저 콘솔 오류를 결과에 함께** 보여 주도록 했습니다.

```python
def get_console_errors(driver):
    messages = [
        entry["message"].splitlines()[0] for entry in driver.get_log("browser")
        if entry["level"] == "SEVERE"
        and not any(noise in entry["message"] for noise in CONSOLE_NOISE)
    ]
    return list(dict.fromkeys(messages))  # 같은 오류는 한 번만
```

이제 같은 실패가 이렇게 나옵니다.

```text
TimeoutException: Message:
------------ 브라우저 콘솔 오류 ------------
Uncaught TypeError: Cannot read properties of undefined (reading 'value')
Uncaught TypeError: sl.cesetRart is not a function
```

첫 줄은 성을 입력할 때, 둘째 줄은 Finish를 눌렀을 때 난 오류입니다. 버튼을 누른 순간 코드가 멈췄다는 걸 바로 알 수 있고, 이 한 줄을 버그 리포트에 붙이면 개발자가 찾아야 할 범위가 크게 줄어듭니다.

콘솔 오류를 전부 보여 주지는 않습니다. 정상 계정에서도 늘 나오는 메시지(리소스 404, 권한 정책 경고)가 있어서 그 두 가지는 뺐습니다. 모든 실패에 똑같은 오류가 붙어 있으면 결국 아무도 읽지 않으니까요.

## 최종 결과

| 계정 | 통과 | 실패 | xfail |
|---|:-:|:-:|:-:|
| standard_user (정상) | 24 | 0 | 1 |
| problem_user | 8 | 16 | 1 |
| error_user | 12 | 12 | 1 |

UI 테스트는 25개가 됐습니다. `problem_user`에서도 하나 더 실패하는 건, 다른 상품의 상세 화면이 열리면서 설명과 가격까지 달라지기 때문입니다.

## 느낀 것

**같은 자리의 버그는 다시 나온다.** `problem_user` 때문에 만든 정렬·담기·입력값 테스트가 `error_user`에서도 그대로 일했습니다. 증상은 달랐는데도요(정렬이 조용히 안 되는 것과 경고 창이 뜨는 것). 버그가 나왔던 곳에 회귀 테스트를 남기는 이유를 체감했습니다.

**화면만 보지 않아도 된다.** 설명이 빠진 화면은 언뜻 보면 그런 디자인처럼 보입니다. 수동으로 테스트할 때도 개발자 도구의 콘솔을 열어 두면 눈으로 놓치는 문제를 찾을 수 있습니다.

지금 테스트는 글자와 동작만 확인합니다. 화면이 깨지는 `visual_user`는 거의 못 잡을 것 같아서, 다음에는 [스크린샷을 비교하는 테스트](/posts/visual-regression-test/)를 만들어 봤습니다.

## 참고

- [qa-automation-project](https://github.com/judeinit/qa-automation-project) — 전체 코드
- [버그투성이 계정에서도 내 테스트는 전부 통과했다](/posts/problem-user-test/)
