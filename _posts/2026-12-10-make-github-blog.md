---
title: "GitHub 블로그 만들기 — Chirpy 테마로 10분 만에 시작하기"
date: 2026-12-10 12:00:00 +0900
categories: [Blog, GitHub Pages]
tags: [github-pages, jekyll, chirpy, 블로그]
pin: true
image:
  path: /assets/img/posts/make-github-blog/08-blog-home.jpg
  alt: 완성된 블로그 첫 화면
---

첫 글은 지금 보고 계신 이 블로그를 **어떻게 만들었는지** 정리해 보려고 합니다.
GitHub 계정만 있으면 무료로, 내 이름이 들어간 `아이디.github.io` 주소의 블로그를 만들 수 있습니다.

![완성된 블로그 — https://judeinit.github.io](/assets/img/posts/make-github-blog/08-blog-home.jpg){: .shadow }
_완성된 블로그 — https://judeinit.github.io_

## 왜 GitHub 블로그인가

| | GitHub 블로그 | 티스토리 / 벨로그 |
|---|---|---|
| 비용 | 무료 | 무료 |
| 디자인 자유도 | 매우 높음 (테마·코드 직접 수정) | 스킨 범위 안에서 |
| 글 보관 | 내 저장소에 마크다운 파일로 | 플랫폼 서버에 |
| 포트폴리오 | GitHub 프로필과 바로 연결 | 별도 |
| 시작 난이도 | 처음 설정이 조금 필요 | 가입 후 바로 |

처음 설정만 한 번 해 두면, 그다음부터는 **마크다운 파일 하나 올리는 것**이 곧 글 발행입니다.

## 준비물

- GitHub 계정
- [Git](https://git-scm.com/)
- (선택) [GitHub CLI](https://cli.github.com/) — 터미널에서 저장소를 만들 때 편합니다

> 이 글에서는 계정 이름을 `judeinit`으로 예시를 듭니다. 본인 계정 이름으로 바꿔서 따라 하세요.
{: .prompt-info }

## 1. 테마 고르기 — Chirpy

GitHub Pages는 기본으로 [Jekyll](https://jekyllrb.com/)이라는 정적 사이트 생성기를 지원합니다.
Jekyll 테마는 많지만, 개발 블로그로는 [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy)를 골랐습니다.

- 다크 모드 / 라이트 모드 자동 전환
- 카테고리, 태그, 아카이브, 검색
- 글 목차(TOC), 코드 하이라이트, 수식, 다이어그램
- 한국어(`ko-KR`) 지원

![다크 모드 화면. 오른쪽에 글 목차(바로가기)가 자동으로 생깁니다](/assets/img/posts/make-github-blog/10-blog-dark.jpg){: .shadow }
_다크 모드 화면. 오른쪽에 글 목차(바로가기)가 자동으로 생깁니다_

## 2. 저장소 만들기

Chirpy는 바로 쓸 수 있는 **시작용 템플릿(chirpy-starter)** 을 제공합니다.
이 템플릿으로 저장소를 만들면 됩니다.

> 저장소 이름은 반드시 **`계정이름.github.io`** 여야 합니다.
> 그래야 `https://계정이름.github.io` 주소로 블로그가 열립니다.
{: .prompt-warning }

### 웹에서 만들기

**①** [chirpy-starter](https://github.com/cotes2020/chirpy-starter) 저장소에 들어가서 오른쪽 위 **Use this template** 를 누릅니다.

![chirpy-starter 저장소의 Use this template 버튼](/assets/img/posts/make-github-blog/01-chirpy-starter.jpg){: .shadow }
_chirpy-starter 저장소의 Use this template 버튼_

**②** 펼쳐진 메뉴에서 **Create a new repository** 를 누릅니다.

![Create a new repository 선택](/assets/img/posts/make-github-blog/02-use-template-menu.jpg){: .shadow }
_Create a new repository 선택_

**③** **Repository name** 에 `계정이름.github.io` 를 입력하고, 공개 범위는 **Public** 으로 두고 **Create repository** 를 누릅니다.

![저장소 이름은 반드시 계정이름.github.io](/assets/img/posts/make-github-blog/03-new-repo-form.jpg){: .shadow }
_저장소 이름은 반드시 계정이름.github.io_

잠시 기다리면 Chirpy 파일이 모두 들어 있는 내 저장소가 만들어집니다.

![만들어진 저장소. 글은 posts 폴더에 들어갑니다](/assets/img/posts/make-github-blog/04-repo-files.jpg){: .shadow }
_만들어진 저장소. 글은 posts 폴더에 들어갑니다_

### 터미널에서 만들기 (GitHub CLI)

```bash
gh repo create judeinit.github.io \
  --template cotes2020/chirpy-starter \
  --public
```

그리고 내 컴퓨터로 내려받습니다.

```bash
git clone https://github.com/judeinit/judeinit.github.io.git
cd judeinit.github.io
```

> Windows에서 `Filename too long` 오류가 나면 긴 경로를 허용하고 다시 받으세요.
>
> ```bash
> git -c core.longpaths=true clone https://github.com/judeinit/judeinit.github.io.git
> ```
{: .prompt-tip }

## 3. 블로그 설정 — `_config.yml`

저장소 최상단의 `_config.yml` 이 블로그 전체 설정 파일입니다. 아래 항목만 바꿔도 충분합니다.

```yaml
lang: ko-KR                 # 한국어 화면
timezone: Asia/Seoul        # 글 날짜 기준 시간대

title: Jude.init()          # 블로그 제목
tagline: 개발하며 배운 것을 기록합니다   # 부제목
description: >-             # 검색 엔진에 보이는 소개
  Jude의 개발 블로그.

url: "https://judeinit.github.io"   # 끝에 / 를 붙이지 않습니다

github:
  username: judeinit

social:
  name: Jude                # 글 작성자 / 저작권 표시 이름
  links:
    - https://github.com/judeinit

avatar: https://github.com/judeinit.png   # 사이드바 프로필 사진
```


![GitHub에서 본 config 파일. 웹에서 연필 아이콘을 눌러 바로 수정할 수도 있습니다](/assets/img/posts/make-github-blog/05-config-yml.jpg){: .shadow }
_GitHub에서 본 config 파일. 웹에서 연필 아이콘을 눌러 바로 수정할 수도 있습니다_

> `baseurl` 은 `""` 그대로 둡니다. `계정이름.github.io` 저장소는 주소 맨 앞이 곧 블로그이기 때문입니다.
{: .prompt-tip }

## 4. 첫 글 쓰기

글은 `_posts` 폴더에 **`YYYY-MM-DD-제목.md`** 형식의 파일로 만듭니다.
이 글의 파일 이름은 `2026-12-10-make-github-blog.md` 입니다.

파일 맨 위에는 글 정보(Front Matter)를 적습니다.

```markdown
---
title: "GitHub 블로그 만들기"
date: 2026-12-10 12:00:00 +0900
categories: [Blog, GitHub Pages]   # 대분류, 소분류 (최대 2단계)
tags: [github-pages, jekyll]       # 태그는 소문자 권장
pin: true                          # 홈 화면 맨 위에 고정 (선택)
---

여기부터 본문을 마크다운으로 씁니다.
```

> `date` 가 현재 시각보다 미래면 글이 보이지 않습니다. 시간대 `+0900` 을 꼭 붙여 주세요.
{: .prompt-warning }

## 5. 배포 설정 — GitHub Actions

Chirpy 템플릿에는 이미 배포용 워크플로(`.github/workflows/pages-deploy.yml`)가 들어 있습니다.
GitHub에서 **이 워크플로로 배포하도록** 한 번만 설정해 주면 됩니다.

1. 저장소의 **Settings → Pages** 로 이동합니다.
2. **Build and deployment → Source** 를 **GitHub Actions** 로 바꿉니다.

![Settings → Pages → Source를 GitHub Actions로](/assets/img/posts/make-github-blog/06-settings-pages.jpg){: .shadow }
_Settings → Pages → Source를 GitHub Actions로_

이제 `main` 브랜치에 push 할 때마다 자동으로 빌드되고 블로그에 반영됩니다.

## 6. 올리기

```bash
git add .
git commit -m "블로그 설정 및 첫 글 작성"
git push
```

저장소의 **Actions** 탭에서 `Build and Deploy` 가 초록색 ✅ 이 되면 완료입니다. 보통 1~2분 걸립니다.

![Actions 탭에서 배포 성공 확인](/assets/img/posts/make-github-blog/07-actions.jpg){: .shadow }
_Actions 탭에서 배포 성공 확인_
이제 `https://judeinit.github.io` 에 접속하면 블로그가 보입니다. 🎉

![배포된 이 글의 실제 화면](/assets/img/posts/make-github-blog/09-blog-post.jpg){: .shadow }
_배포된 이 글의 실제 화면_

## 앞으로 글 쓰는 법

정리하면, 글 하나를 발행하는 과정은 이게 전부입니다.

1. `_posts/YYYY-MM-DD-제목.md` 파일 만들기
2. Front Matter + 본문 작성
3. `git add` → `git commit` → `git push`

## 다음에 할 것

- [x] [Google Search Console에 등록해서 구글 검색에 노출시키기](/posts/google-search-console/)
- [x] [댓글 기능 달기 (giscus)](/posts/giscus-comments/)
- [ ] 방문자 통계 달기 (Google Analytics / GoatCounter)

다음 글: [GitHub 블로그를 구글 검색에 노출시키기 — Search Console 등록](/posts/google-search-console/)

## 참고

- [Chirpy 테마 저장소](https://github.com/cotes2020/jekyll-theme-chirpy)
- [Chirpy 공식 데모 & 문서](https://chirpy.cotes.page/)
- [GitHub Pages 문서](https://docs.github.com/ko/pages)
