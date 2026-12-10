---
title: "GitHub 블로그를 구글 검색에 노출시키기 — Search Console 등록"
date: 2026-12-10 15:10:00 +0900
categories: [Blog, GitHub Pages]
tags: [github-pages, search-console, seo, chirpy]
image:
  path: /assets/img/posts/search-console/04-verified.jpg
  alt: Search Console 소유권 인증 완료 화면
---

[지난 글](/posts/make-github-blog/)에서 GitHub 블로그를 만들었습니다.
그런데 블로그를 만들었다고 해서 **구글 검색에 바로 나오지는 않습니다.**
구글에게 "여기 내 블로그가 있어요"라고 알려 줘야 하는데, 그때 쓰는 도구가 **Google Search Console** 입니다.

이번 글에서는 Chirpy 테마 블로그를 Search Console에 등록하는 과정을 처음부터 끝까지 정리합니다.

## 전체 흐름

1. Search Console에 블로그 주소(속성) 추가
2. 이 블로그가 내 것인지 **소유권 확인** — `_config.yml` 에 코드 한 줄 추가
3. **사이트맵** 제출 — 블로그의 글 목록을 구글에 알려 주기
4. (선택) 주요 페이지 **색인 생성 요청**

준비물은 구글 계정 하나면 됩니다.

## 1. 블로그 주소 추가하기

[Google Search Console](https://search.google.com/search-console)에 구글 계정으로 들어가서 **웹사이트 추가** 를 누릅니다.

![Search Console 시작 화면](/assets/img/posts/search-console/01-welcome.jpg){: .shadow }
_Search Console 첫 화면에서 웹사이트 추가_

속성 유형을 고르는 창이 나옵니다. GitHub 블로그는 오른쪽 **URL 접두어** 를 고르고, 블로그 주소를 그대로 입력한 뒤 **계속** 을 누릅니다.

```text
https://judeinit.github.io/
```

![속성 유형 선택 화면](/assets/img/posts/search-console/02-property-type.jpg){: .shadow }
_GitHub 블로그는 URL 접두어를 선택_

> **도메인** 방식은 DNS 설정이 필요한데, `github.io` 주소는 내가 DNS를 바꿀 수 없어서 쓸 수 없습니다.
> 개인 도메인을 연결한 경우가 아니라면 **URL 접두어** 를 고르세요.
{: .prompt-info }

## 2. 소유권 확인하기

다음으로 "이 블로그가 정말 당신 것인가요?"를 확인하는 창이 나옵니다.
여러 방법 중 **HTML 태그** 를 펼치면 아래와 같은 메타태그가 보입니다.

```html
<meta name="google-site-verification" content="여기에_긴_코드가_있습니다" />
```

보통은 이 태그를 HTML의 `<head>` 안에 직접 붙여 넣어야 하지만,
**Chirpy 테마는 `_config.yml` 에 코드만 적으면 알아서 넣어 줍니다.**
`content="..."` 안의 값만 복사해서 `webmaster_verifications` 의 `google` 에 붙여 넣으세요.

```yaml
# Site Verification Settings
webmaster_verifications:
  google: 여기에_긴_코드가_있습니다   # content 값만, 따옴표 없이
```

![config 파일에 인증 코드를 넣은 모습](/assets/img/posts/search-console/03-config-verification.jpg){: .shadow }
_GitHub에서 본 config 파일. 50번째 줄에 인증 코드를 넣었습니다_

저장하고 push 합니다.

```bash
git add _config.yml
git commit -m "Google Search Console 소유권 확인 코드 추가"
git push
```

> GitHub Actions 배포가 끝날 때까지 **1~2분 기다린 뒤** Search Console로 돌아가 **확인** 을 눌러야 합니다.
> 배포 전에 누르면 구글이 아직 태그를 찾지 못해 실패합니다.
{: .prompt-warning }

배포가 끝나고 **확인** 을 누르면 "소유권이 확인됨" 창이 뜹니다.
나중에 **설정 → 소유권 인증** 에 들어가 보면 HTML 태그로 확인이 완료된 것을 볼 수 있습니다.

![소유권 인증 완료 화면](/assets/img/posts/search-console/04-verified.jpg){: .shadow }
_설정 → 소유권 인증. HTML 태그로 확인 완료_

> 확인이 끝난 뒤에도 `_config.yml` 의 코드는 **지우면 안 됩니다.**
> 구글이 주기적으로 다시 확인하기 때문에, 지우면 소유권이 풀립니다.
{: .prompt-danger }

## 3. 사이트맵 제출하기

사이트맵(`sitemap.xml`)은 블로그에 어떤 글들이 있는지 정리한 목록입니다.
Chirpy는 이 파일을 **자동으로 만들어 줍니다.** 브라우저에서 아래 주소를 열어 보면 확인할 수 있습니다.

```text
https://judeinit.github.io/sitemap.xml
```

Search Console 왼쪽 메뉴에서 **Sitemaps** 로 들어가, **새 사이트맵 추가** 칸에 `sitemap.xml` 만 입력하고 **제출** 을 누릅니다.

![Sitemaps 제출 화면](/assets/img/posts/search-console/06-sitemaps.jpg){: .shadow }
_sitemap.xml 제출 직후 모습_

> 제출 직후에는 상태가 **"가져올 수 없음"** 으로 보일 수 있습니다.
> 새로 등록한 사이트에서는 흔한 일이고, 보통 며칠 안에 **"성공"** 으로 바뀝니다.
> 위의 `sitemap.xml` 주소가 브라우저에서 잘 열린다면 기다리면 됩니다.
{: .prompt-tip }

## 4. (선택) 색인 생성 요청하기

사이트맵만 제출해도 구글이 언젠가 블로그를 읽어 가지만, 중요한 페이지는 **직접 요청** 해서 순서를 앞당길 수 있습니다.

1. 화면 맨 위 검색창에 페이지 주소를 넣고 Enter 를 누릅니다. (예: 블로그 홈, 첫 글)
2. "URL이 Google에 등록되어 있지 않음" 이 나오면 **색인 생성 요청** 을 누릅니다.
3. 1~2분 뒤 "색인 생성 요청됨" 이 뜨면 끝입니다.

![URL 검사와 색인 생성 요청](/assets/img/posts/search-console/07-url-inspect.jpg){: .shadow }
_URL 검사 → 색인 생성 요청_

> 색인 생성 요청은 하루에 보낼 수 있는 횟수가 정해져 있습니다.
> 글을 쓸 때마다 모두 요청할 필요는 없고, 새로 쓴 중요한 글 위주로 요청하면 충분합니다.
{: .prompt-info }

## 검색에 나왔는지 확인하는 법

구글에 아래처럼 검색하면, 내 블로그에서 구글에 등록된 페이지만 모아서 보여 줍니다.

```text
site:judeinit.github.io
```

아무것도 안 나온다면 아직 색인 전입니다. 보통 **며칠에서 2주** 정도 걸리니 조금 기다려 보세요.
Search Console의 **페이지** 메뉴에서도 색인된 페이지 수를 확인할 수 있습니다.

## 정리

| 단계 | 어디서 | 할 일 |
|---|---|---|
| 1 | Search Console | URL 접두어로 블로그 주소 추가 |
| 2 | `_config.yml` | `webmaster_verifications.google` 에 인증 코드 → push → 확인 |
| 3 | Search Console → Sitemaps | `sitemap.xml` 제출 |
| 4 | Search Console → URL 검사 | 주요 페이지 색인 생성 요청 |

한 번만 해 두면 그다음부터는 글을 push 할 때마다 사이트맵이 자동으로 갱신되고, 구글이 알아서 새 글을 가져갑니다.

## 참고

- [Google Search Console](https://search.google.com/search-console)
- [Search Console 고객센터 — 사이트 소유권 확인](https://support.google.com/webmasters/answer/9008080?hl=ko)
- [Chirpy 테마 저장소](https://github.com/cotes2020/jekyll-theme-chirpy)
