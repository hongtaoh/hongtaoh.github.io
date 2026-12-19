---
title: "기초 지식 없이 무료로 개인 웹사이트 만들기 (2024 업데이트)"
date: 2024-03-22T16:07:41-05:00
author: "Hongtao Hao"
slug: personal-website-tutorial
draft: false
toc: true
tags: 
---

*이 글은 [중국어 원문](/cn/2024/03/22/personal-website-tutorial/)을 AI로 번역한 것입니다.*

{{<block class="reminder">}}
이 튜토리얼대로 만들면 GitHub 저장소는 대략 이런 모습이 됩니다: [https://github.com/hongtaoh/mywebsite](https://github.com/hongtaoh/mywebsite). 완성된 웹사이트는 이런 모습입니다: [https://hugo-ht-example.vercel.app/](https://hugo-ht-example.vercel.app/).
{{<end>}}

이 글은 [이전 튜토리얼의 업데이트 버전](/cn/2021/03/02/personal-website-tutorial/)(중국어)입니다. 이전 글은 필요 이상으로 복잡했습니다.

먼저 이전 튜토리얼에서 「网站主题」('웹사이트 테마') 바로 앞부분까지 읽으세요. 그 뒤는 읽지 않아도 됩니다.

읽으면서 따라 했다면 바탕 화면이나 다른 경로에 `quickstart`라는 hugo 폴더가 만들어져 있을 것입니다.

아래 내용을 글로 읽고 싶지 않다면 [제가 만든 영상](https://www.bilibili.com/video/BV1af421f7Tw/)(중국어)을 보셔도 됩니다.

{{<bilibili 1201958871>}}

## GitHub 저장소 만들기

{{<figure src="/media/netlify/deploy-1.png" title="GitHub 저장소 만들기">}}

GitHub에 로그인한 뒤 프로필 사진 왼쪽의 더하기 기호를 클릭하고 'new repository'를 클릭합니다.

{{<figure src="/media/cnblog/website-tutorial-new-git-repo.png" title="새 저장소 설정">}}

Repository name에 mywebsite처럼 원하는 이름을 입력합니다. 나머지는 그대로 두고 Create repository를 클릭합니다.

{{<figure src="/media/cnblog/website-tutorial-new-git-repo-copy-url.png" title="저장소 URL 복사">}}

그런 다음 클릭해 URL을 복사합니다.

아래 코드를 복사해 터미널에 붙여 넣고 Enter 키를 누릅니다.

```bash
cd quickstart
git init
cd themes
git clone https://github.com/hongtaoh/hugo-ht
cd hugo-ht
rm -rf .git
cd ../..
cp -r themes/hugo-ht/exampleSite/* .
cp -r themes/hugo-ht/archetypes . 
cp themes/hugo-ht/config.toml .
rm hugo.toml
```

quickstart 폴더로 돌아가면 `vercel.json` 파일이 보일 것입니다([Rick Cogley의 글](https://discourse.gohugo.io/t/vercel-tips/34766)에서 아이디어를 얻었습니다). 이 파일을 열고 `HUGO_VERSION`을 자신의 hugo version으로 바꿉니다.

hugo version은 어떻게 확인할까요? 터미널에 `hugo version`을 입력하면 됩니다. 제 경우 결과는 다음과 같습니다

```bash
hugo v0.119.0-b84644c008e0dc2c4b67bd69cccf87a41a03937e+extended darwin/arm64 BuildDate=2023-09-24T15:20:17Z VendorInfo=brew
```

따라서 `HUGO_VERSION`은 `0.119.0`입니다.

또한 `config.toml`의 `baseURL = "https://example.com"`을 `baseURL = ""`로 바꾸세요.

그런 다음 터미널로 돌아가 아래 코드를 복사하고(`YOURREPO`를 위에서 복사한 URL로 바꾸는 것을 잊지 마세요), 모든 코드를 터미널에 붙여 넣은 뒤 Enter 키를 누릅니다.

```bash
git remote add origin YOURREPO
git add .
git commit -m "first commit"
git branch -M main
git push -u origin main
```

## Vercel

{{<figure src="/media/cnblog/vercel-login.png" title="Vercel 로그인">}}

[https://vercel.com/](https://vercel.com/)에 로그인하고 Continue with GitHub를 클릭합니다.

{{<figure src="/media/cnblog/vercel-add-new-project.png" title="Vercel에서 새 프로젝트 만들기">}}

Add New -> Project를 선택합니다.

{{<figure src="/media/cnblog/vercel-import-git-repo.png" title="Vercel에서 프로젝트 가져오기">}}

mywebsite를 찾아 Import를 선택하고, 다음 페이지에서 Deploy를 클릭합니다. 그러면 자신의 웹사이트를 볼 수 있습니다.

## 다음 단계

### 블로그 글 추가하기

먼저 터미널에서 Hugo 폴더로 cd한 다음, 이렇게 입력합니다:

```bash
hugo new content/cn/posts/2024-04-06-a-new-post.md
```

또는

```bash
hugo new content/en/posts/2024-04-06-a-new-post.md
```

2021-04-06은 예시일 뿐이니 오늘 날짜로 바꾸세요. a-new-post도 예시일 뿐이니 원하는 이름으로 바꾸세요.

이어서 입력합니다

```bash
hugo server -D
```

터미널에 표시된 http://localhost:1313/ 을 열면 최신 상태를 볼 수 있습니다.

문제가 없으면 터미널에서 Ctrl+C를 눌러 미리 보기를 중지합니다. 터미널을 닫을 필요는 없습니다.

### config.toml 수정하기

Hugo 폴더의 루트 디렉터리에 있는 config.toml에서 직접 바꿔야 할 부분이 몇 군데 있습니다:

- baseURL: 자신의 웹사이트 도메인으로 바꾸세요. `https://myblog-hongtao.vercel.app` 같은 형태입니다.

- Github: 모든 USERNAME을 자신의 GitHub 사용자 이름으로, 모든 REPONAME을 저장소 이름으로 바꾸세요. 제 경우는 mywebsite입니다(저장소 이름을 다르게 지었다면 그 이름을 쓰세요)

- `i18n` 폴더 안의 텍스트 내용.

### 웹사이트 업데이트하기

내용을 수정하거나 추가할 때마다 웹사이트를 어떻게 업데이트할까요?

업데이트 과정은 다음과 같습니다:

`git add`로 이번에 무엇을 업데이트할지 git에 알려 줍니다. README.md를 업데이트했다면 `git add README`를 씁니다. 중국어 블로그 글을 업데이트했다면 `git add cn/posts`를 씁니다. 수정한 내용이 많아 하나씩 추가하고 싶지 않다면 `git add .`를 쓰면 됩니다. 수정하거나 추가한 내용을 모두 올린다는 뜻입니다.

그런 다음 `git commit -m "Message"`를 씁니다. 예: `git commit -m "블로그 글 추가"`.

마지막으로 `git push`로 업로드합니다.

정리하면, 웹사이트를 업데이트할 때마다 먼저 Hugo 폴더로 `cd`한 다음 실행합니다:

```bash
git add . 
git commit -m "자신에게 남길 메시지"
git push
```

이것마저 번거롭다면 텍스트 편집기로 Hugo 폴더의 루트 디렉터리에 `deploy.sh`라는 파일을 만들고 다음 내용을 붙여 넣으세요:

```bash
git add .
msg="updating site on $(date)" 
git commit -m "$msg"
git push
```

그러면 업데이트를 올릴 때마다 Hugo 폴더로 `cd`한 뒤 다음만 실행하면 됩니다

```bash
bash deploy.sh
```

### 블로그 언어 바꾸기

중국어만 쓰고 싶다면 간단합니다:

1. `config.toml`에서 `[languages.en]` 부분을 모두 삭제합니다.
2. `config.toml`에서 `defaultContentLanguage = "en"`을 `defaultContentLanguage = "cn"`으로 바꿉니다
3. `config.toml`에서 `defaultContentLanguageInSubdir = true`를 `defaultContentLanguageInSubdir = true`로 바꿉니다.

혹시 몰라 중국어 전용 버전도 만들어 두었습니다:
    - Github Repo: [https://github.com/hongtaoh/hugoht-cn-demo](https://github.com/hongtaoh/hugoht-cn-demo)
    - Demo: [https://hugoht-cn-demo.vercel.app](https://hugoht-cn-demo.vercel.app)


### 댓글 기능 추가하기

[giscus](https://giscus.app/ko)를 추천합니다. 먼저 [자신의 GitHub 계정에 설치](https://github.com/apps/giscus)합니다. 그런 다음 현재 저장소(즉 mywebsite)에 Discussion 기능이 켜져 있는지 확인해야 합니다. 켜는 방법은 [여기](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/enabling-or-disabling-github-discussions-for-a-repository#enabling-or-disabling-github-discussions-for-your-repository)를 보세요.

{{<figure src="https://docs.github.com/assets/cb-58111/mw-1440/images/help/discussions/public-repo-settings-global-nav-update.webp" title="GitHub Discussions 켜기">}}

mywebsite 저장소에서 Settings를 열고 아래로 내려 Discussions가 선택되어 있는지 확인합니다. 옆의 Set up Discussions는 클릭하지 않아도 됩니다.

{{<figure src="/media/cnblog/github-discussions.png" title="GitHub Discussions 켜기">}}

그런 다음 [https://giscus.app/ko](https://giscus.app/ko)로 돌아가 저장소 칸에 `USERNAME/REPONAME`을 입력합니다. 제 경우는 `hongtaoh/mywebsite`입니다.

아래로 내려 Discussion 카테고리에서 Announcements를 선택합니다. 기능 항목에서는 1(반응), 3(댓글 상자를 댓글 위에 배치), 4(지연 로딩)를 선택하는 것을 추천합니다:

{{<figure src="/media/cnblog/giscus.png" title="giscus 설정">}}

'giscus 사용' 부분의 코드를 복사합니다. 그런 다음 `themes/hugo-ht/layouts/partials/comments.html`을 열고 `<script></script>` 코드 부분을 교체합니다.

이제 댓글 시스템이 보일 것입니다.





