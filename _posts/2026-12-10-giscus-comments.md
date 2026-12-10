---
title: "GitHub 블로그에 댓글 달기 — giscus로 5분 만에"
date: 2026-12-10 15:30:00 +0900
categories: [Blog, GitHub Pages]
tags: [github-pages, giscus, chirpy, 댓글]
image:
  path: /assets/img/posts/giscus/09-comment-box.jpg
  alt: 블로그 글 아래에 생긴 giscus 댓글 창
---

GitHub 블로그는 정적인 사이트라서 기본으로는 **댓글 기능이 없습니다.**
이번 글에서는 **giscus** 로 댓글 기능을 다는 방법을 정리합니다. 이 글 맨 아래에 있는 댓글 창이 바로 그 결과입니다. 👇

## giscus란?

[giscus](https://giscus.app/ko)는 **GitHub Discussions** 를 댓글 저장소로 쓰는 댓글 시스템입니다.

- **무료**이고 광고나 사용자 추적이 없습니다.
- 별도 데이터베이스가 필요 없습니다. 댓글은 내 저장소의 Discussions에 저장됩니다.
- 방문자는 **GitHub 계정으로 로그인**해서 댓글과 반응(👍 🎉 ❤️ 등)을 남깁니다.
- 마크다운, 코드 블록, 다크 모드를 지원합니다.

개발 블로그는 독자 대부분이 GitHub 계정을 갖고 있어서 잘 어울립니다.

> 비슷한 도구로 utterances(Issues 기반)도 있지만, giscus는 답글·반응 기능이 더 풍부하고 Chirpy 테마가 기본으로 지원합니다.
{: .prompt-info }

## 전체 흐름

1. 블로그 저장소에서 **Discussions** 켜기
2. **giscus 앱** 설치하기
3. [giscus.app](https://giscus.app/ko)에서 **설정값(ID) 받기**
4. `_config.yml` 에 넣고 push

## 1. Discussions 켜기

블로그 저장소(`계정이름.github.io`)의 **Settings → General** 로 들어가서, 아래로 내리면 나오는 **Features** 항목에서 **Discussions** 를 체크합니다.

![Discussions 체크 전](/assets/img/posts/giscus/01-discussions-off.jpg){: .shadow }
_Settings → General → Features 의 Discussions_

체크하면 바로 저장되고, 옆에 초록색 체크 표시가 나타납니다.

![Discussions 체크 후](/assets/img/posts/giscus/02-discussions-on.jpg){: .shadow }
_Discussions 활성화 완료_

이제 저장소 상단 메뉴에 **Discussions** 탭이 생기고, 기본 카테고리(Announcements, General, Q&A 등)가 자동으로 만들어집니다.

## 2. giscus 앱 설치하기

[github.com/apps/giscus](https://github.com/apps/giscus)에 들어가서 **Install** 을 누르고, 설치할 계정을 고릅니다.

권한 화면에서는 **Only select repositories** 를 골라 **블로그 저장소 하나만** 선택하는 것을 추천합니다.
giscus가 요구하는 권한은 *메타데이터 읽기* 와 *Discussions 읽기/쓰기* 두 가지뿐입니다.

![giscus 앱 설치 화면](/assets/img/posts/giscus/04-giscus-install.jpg){: .shadow }
_Only select repositories → 블로그 저장소만 선택 → Install_

> **All repositories** 를 고르면 앞으로 만드는 모든 저장소에도 접근 권한이 생깁니다.
> 필요한 저장소에만 주는 것이 안전합니다.
{: .prompt-tip }

## 3. giscus.app에서 설정값 받기

[giscus.app/ko](https://giscus.app/ko)에 들어가 **설정** 부분을 위에서부터 채웁니다.

### 저장소

`계정이름/계정이름.github.io` 를 입력합니다.
1, 2단계를 제대로 했다면 **"통과했습니다! 이 저장소는 모든 조건을 만족합니다."** 가 뜹니다.

![저장소 입력과 통과 메시지](/assets/img/posts/giscus/05-giscus-repo-check.jpg){: .shadow }
_공개 저장소 + giscus 앱 설치 + Discussions 활성화 = 통과_

> 통과하지 못하면 메시지에 어떤 조건이 빠졌는지 나옵니다. 저장소가 **Public** 인지도 확인하세요.
{: .prompt-warning }

### 페이지 ↔ Discussions 연결

기본값인 **"Discussion 제목이 페이지 경로를 포함"** 을 그대로 둡니다.
글마다 주소(경로)가 다르니, 글 하나에 Discussion 하나가 자동으로 연결됩니다.

### Discussion 카테고리

**Announcements** 를 고릅니다.
Announcements 카테고리는 관리자와 giscus만 새 글을 만들 수 있어서, 엉뚱한 Discussion이 생기는 것을 막아 줍니다.

![카테고리로 Announcements 선택](/assets/img/posts/giscus/06-giscus-category.jpg){: .shadow }
_Discussion 카테고리는 Announcements 권장_

### 설정값 확인

페이지 아래 **giscus 사용** 부분에 `<script>` 코드가 만들어집니다.
보통은 이 코드를 HTML에 붙여 넣지만, **Chirpy는 여기서 4개 값만 가져가면 됩니다.**

![giscus가 만들어 준 script 코드](/assets/img/posts/giscus/07-giscus-script.jpg){: .shadow }
_필요한 건 data-repo, data-repo-id, data-category, data-category-id 네 줄_

| script 속성 | `_config.yml` 항목 |
|---|---|
| `data-repo` | `repo` |
| `data-repo-id` | `repo_id` |
| `data-category` | `category` |
| `data-category-id` | `category_id` |

## 4. `_config.yml` 에 넣기

`_config.yml` 의 `comments` 부분을 아래처럼 채웁니다.

```yaml
comments:
  provider: giscus          # 비어 있으면 댓글 꺼짐
  giscus:
    repo: judeinit/judeinit.github.io
    repo_id: R_kgDOxxxxxx         # data-repo-id 값
    category: Announcements
    category_id: DIC_kwDOxxxxxx   # data-category-id 값
    mapping:            # 비워 두면 pathname
    strict:
    input_position:     # 비워 두면 bottom
    lang:               # 비워 두면 블로그 언어(ko-KR)를 따라감
    reactions_enabled:  # 비워 두면 1 (반응 켜짐)
```

![GitHub에서 본 comments 설정](/assets/img/posts/giscus/08-config-comments.jpg){: .shadow }
_실제로 넣은 설정. provider와 giscus 아래 4개 값만 채웠습니다_

> 테마(라이트/다크)는 따로 설정하지 않아도 됩니다. **Chirpy가 블로그의 다크 모드에 맞춰 댓글 창 색도 자동으로 바꿔 줍니다.**
{: .prompt-tip }

저장하고 push 합니다.

```bash
git add _config.yml
git commit -m "giscus 댓글 기능 추가"
git push
```

## 결과

배포가 끝나면 모든 글 아래에 댓글 창이 생깁니다.

![글 아래에 생긴 댓글 창](/assets/img/posts/giscus/09-comment-box.jpg){: .shadow }
_반응 버튼과 댓글 입력 창. 방문자는 GitHub으로 로그인해서 댓글을 남깁니다_

- 누군가 처음 댓글이나 반응을 남기면, giscus 봇이 저장소 **Discussions → Announcements** 에 그 글의 Discussion을 자동으로 만듭니다.
- 댓글 수정·삭제·신고 같은 관리는 GitHub의 Discussions 화면에서 할 수 있습니다.
- 새 댓글 알림도 GitHub 알림으로 받을 수 있습니다.

> 처음 댓글을 달 때 방문자에게 "giscus가 내 대신 글을 쓰도록 허락할까요?" 라는 GitHub 권한 창이 뜹니다.
> 이건 정상이고, 허락하지 않고 GitHub Discussions에서 직접 댓글을 다는 것도 가능합니다.
{: .prompt-info }

## 테스트 댓글 달아 보기

설정이 끝났으니 직접 첫 댓글을 달아 봤습니다.

1. 댓글 창의 **GitHub으로 로그인** 을 누릅니다.
2. GitHub 권한 창에서 **Authorize** 를 누르면 다시 글로 돌아옵니다.
3. 댓글을 쓰고 **댓글 등록** 을 누릅니다.

![글 아래에 달린 첫 댓글](/assets/img/posts/giscus/10-comment-posted.jpg){: .shadow }
_첫 댓글이 등록된 모습. 블로그 주인이라 소유자 표시가 붙습니다_

댓글을 달자마자 저장소의 **Discussions** 탭에 이 글의 Discussion이 자동으로 생겼습니다.
제목은 글의 경로(`posts/giscus-comments/`)이고, giscus 봇이 **Announcements** 카테고리에 만들었습니다.

![저장소 Discussions에 자동으로 생긴 글](/assets/img/posts/giscus/11-discussions.jpg){: .shadow }
_Discussions → Announcements 에 giscus 봇이 만든 Discussion_

이 Discussion에 달린 댓글이 곧 블로그 댓글입니다. 여기서 댓글을 지우거나 고치면 블로그에도 그대로 반영됩니다.

## 정리

| 단계 | 어디서 | 할 일 |
|---|---|---|
| 1 | 저장소 Settings → General | Discussions 체크 |
| 2 | github.com/apps/giscus | 블로그 저장소에만 앱 설치 |
| 3 | giscus.app | 저장소 입력 → 카테고리 Announcements → ID 확인 |
| 4 | `_config.yml` | `provider: giscus` + 4개 값 입력 → push |

이제 이 글 아래에서 댓글로 질문이나 의견을 남겨 주세요! 첫 댓글을 기다립니다. 🙌

## 참고

- [giscus 공식 사이트](https://giscus.app/ko)
- [giscus GitHub 저장소](https://github.com/giscus/giscus)
- [Chirpy 테마 저장소](https://github.com/cotes2020/jekyll-theme-chirpy)
- 이전 글: [GitHub 블로그를 구글 검색에 노출시키기 — Search Console 등록](/posts/google-search-console/)
