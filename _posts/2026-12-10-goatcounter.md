---
title: "GitHub 블로그에 방문자 통계 달기 — GoatCounter로 조회수까지"
date: 2026-12-10 16:10:00 +0900
categories: [Blog, GitHub Pages]
tags: [github-pages, goatcounter, chirpy, 방문자통계, 조회수]
image:
  path: /assets/img/posts/goatcounter/06-dashboard.jpg
  alt: GoatCounter 대시보드에 쌓인 방문 기록
---

블로그를 열었으면 **몇 명이 들어오는지, 어떤 글을 많이 읽는지** 궁금해집니다.
이번 글에서는 **GoatCounter** 로 방문자 통계를 달고, 글마다 **"N 조회"** 를 표시하는 방법을 정리합니다.

## GoatCounter란?

[GoatCounter](https://www.goatcounter.com/)는 가볍고 개인정보를 적게 수집하는 오픈소스 웹 통계 서비스입니다.

- 개인·비상업용은 **무료**입니다.
- **쿠키를 쓰지 않아서** 쿠키 동의 배너가 필요 없습니다.
- 스크립트가 아주 작아서 블로그가 느려지지 않습니다.
- Chirpy 테마가 기본 지원해서, 글 상단에 **조회수**를 바로 보여 줄 수 있습니다.

### Google Analytics와 비교

| | GoatCounter | Google Analytics |
|---|---|---|
| 비용 | 무료 (개인용) | 무료 |
| 쿠키 | 사용 안 함 | 사용함 |
| 기능 | 페이지별 방문, 유입 경로, 브라우저, 지역 등 기본 통계 | 체류 시간, 실시간, 전환 등 매우 다양 |
| Chirpy 글 조회수 표시 | **지원** | 지원 안 함 |
| 설정 난이도 | 쉬움 | 보통 |

개인 기술 블로그라면 GoatCounter의 기본 통계로 충분합니다. 더 자세한 분석이 필요해지면 그때 Google Analytics를 함께 달아도 됩니다.

## 전체 흐름

1. GoatCounter 가입
2. 설정에서 **방문자 수 공개** 켜기
3. `_config.yml`에 GoatCounter 코드 입력
4. 배포 후 대시보드와 글 조회수 확인

## 1. GoatCounter 가입

[goatcounter.com/signup](https://www.goatcounter.com/signup) 에서 가입합니다.

![GoatCounter 가입 화면](/assets/img/posts/goatcounter/01-signup.jpg){: .shadow }
_가입 화면. 이메일과 비밀번호는 직접 입력합니다_

| 항목 | 입력값 | 설명 |
|---|---|---|
| Account name | `judeinit` | 대시보드 주소가 `https://judeinit.goatcounter.com` 이 됩니다. **이 값을 나중에 설정에 씁니다.** |
| Site domain | `judeinit.github.io` | 내 블로그 주소 |
| Email address | 로그인용 이메일 | 로그인, 비밀번호 재설정에 씁니다. 블로그에는 공개되지 않습니다. |
| Password | 8자 이상 | |
| Fill in 9 here | `9` | 사람인지 확인하는 칸 |

**Sign up** 을 누르면 바로 대시보드로 이동합니다. 가입한 이메일로 인증 메일이 오니 링크를 한 번 눌러 둡니다.

> Account name(코드)은 블로그 설정에 들어가는 값입니다. 영문 소문자와 숫자로 짧게 정하는 게 좋습니다.
{: .prompt-tip }

## 2. 방문자 수 공개 켜기

Chirpy는 글 상단에 조회수를 보여 주려고 GoatCounter에 **"이 페이지 조회수가 몇이야?"** 하고 물어봅니다.
GoatCounter는 기본적으로 이 질문에 답하지 않으니, 설정에서 허용해 줘야 합니다.

대시보드 오른쪽 위 **Settings** 로 들어가서, **Allow adding visitor counts on your website** 를 체크합니다.

![방문자 수 공개 옵션이 꺼진 상태](/assets/img/posts/goatcounter/02-settings-counter-off.jpg){: .shadow }
_처음에는 꺼져 있습니다_

![방문자 수 공개 옵션을 켠 상태](/assets/img/posts/goatcounter/03-settings-counter-on.jpg){: .shadow }
_체크한 모습_

페이지 맨 아래 **Save** 를 누르면 위에 **Saved!** 가 뜹니다.

![설정 페이지 아래의 Save 버튼](/assets/img/posts/goatcounter/04-settings-save.jpg){: .shadow }
_맨 아래 Save 버튼으로 저장합니다_

> 이 옵션을 켜도 공개되는 건 **페이지별 조회수 숫자**뿐입니다. 유입 경로, 브라우저, 지역 같은 자세한 통계는 여전히 로그인해야만 볼 수 있습니다.
{: .prompt-info }

## 3. 블로그 설정에 연결하기

블로그 저장소의 `_config.yml` 에서 두 군데를 고칩니다.

```yaml
analytics:
  goatcounter:
    id: judeinit        # 가입할 때 정한 Account name

# Page views settings
pageviews:
  provider: goatcounter # 글 상단에 조회수 표시
```
{: file="_config.yml" }

- `analytics.goatcounter.id` : 방문 기록을 GoatCounter로 보내는 스크립트를 켭니다.
- `pageviews.provider` : 글 상단에 **N 조회** 를 표시합니다.

![GitHub에서 본 설정 파일의 통계 부분](/assets/img/posts/goatcounter/05-config-goatcounter.jpg){: .shadow }
_goatcounter 아래 id 와 pageviews 아래 provider 를 채운 모습_

커밋하고 push하면 GitHub Actions가 1~2분 안에 다시 배포합니다.

> Chirpy는 통계 스크립트를 **배포된 사이트(production)** 에서만 넣습니다. 내 컴퓨터에서 `bundle exec jekyll serve` 로 볼 때는 기록되지 않으니, 확인은 실제 블로그 주소에서 하세요.
{: .prompt-warning }

## 4. 결과 확인

배포가 끝나고 블로그 글을 몇 개 열어 본 뒤 대시보드(`https://계정이름.goatcounter.com`)에 들어가면, 방문한 페이지가 바로 쌓여 있습니다.

![GoatCounter 대시보드](/assets/img/posts/goatcounter/06-dashboard.jpg){: .shadow }
_페이지별 방문 수, 전체 방문 수, 유입 경로가 보입니다_

대시보드에서 볼 수 있는 것:

- **Pages** : 페이지별 방문 수와 글 제목
- **Totals** : 기간별 전체 방문 수 그래프
- **Top referrers** : 어디서 들어왔는지 (구글 검색, GitHub 등)
- **Browsers / Systems / Sizes** : 방문자의 브라우저, OS, 화면 크기
- **Locations** : 방문 국가

그리고 글 상단 작성자 옆에는 **N 조회** 가 표시됩니다.

![글 상단에 표시된 조회수](/assets/img/posts/goatcounter/07-post-views.jpg){: .shadow }
_작성자 이름 옆에 조회수가 붙습니다_

> 글 상단 조회수는 대시보드보다 **조금 늦게** 반영됩니다. 방금 연 글이 0으로 보여도 잠시 뒤 새로고침하면 올라갑니다.
{: .prompt-tip }

### 내 방문은 빼고 싶다면

내가 글을 확인할 때마다 조회수가 오르는 게 싫다면, Settings → Tracking 의 **disable for this browser** 를 누르세요. 그 브라우저에서의 방문은 기록되지 않습니다.

## 정리

| 단계 | 할 일 |
|---|---|
| 1 | GoatCounter 가입 (Account name 기억) |
| 2 | Settings → **Allow adding visitor counts on your website** 체크 → Save |
| 3 | `_config.yml` → `analytics.goatcounter.id`, `pageviews.provider` 입력 |
| 4 | push 후 대시보드와 글 조회수 확인 |

이제 블로그에 **검색 등록, 댓글, 방문자 통계**까지 갖춰졌습니다. 남은 건 꾸준히 글을 쓰는 것뿐이네요. ✍️

## 참고

- [GoatCounter 공식 사이트](https://www.goatcounter.com/)
- [GoatCounter 문서 — Visitor counter](https://www.goatcounter.com/help/visitor-counter)
- [Chirpy 테마](https://github.com/cotes2020/jekyll-theme-chirpy)
- 이전 글: [GitHub 블로그 만들기](/posts/make-github-blog/), [Search Console 등록](/posts/google-search-console/), [giscus 댓글 달기](/posts/giscus-comments/)
