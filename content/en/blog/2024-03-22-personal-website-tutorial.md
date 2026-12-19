---
title: "How to Build a Personal Website for Free with No Experience (2024 Update)"
date: 2024-03-22T16:07:41-05:00
author: "Hongtao Hao"
slug: personal-website-tutorial
draft: false
toc: true
tags: 
---

*This post was translated with AI from the [Chinese original](/cn/2024/03/22/personal-website-tutorial/).*

{{<block class="reminder">}}
If you follow this tutorial, your GitHub repo will look roughly like this: [https://github.com/hongtaoh/mywebsite](https://github.com/hongtaoh/mywebsite). The finished website will look like this: [https://hugo-ht-example.vercel.app/](https://hugo-ht-example.vercel.app/).
{{<end>}}

This is an [updated version of an earlier tutorial of mine](/cn/2021/03/02/personal-website-tutorial/) (in Chinese). The earlier one was more complicated than it needed to be.

First, read the earlier tutorial up to (but not including) the section 「网站主题」 ("Website theme"). You don't need to read anything after that.

Once you've read it and followed along, you should have a Hugo folder called `quickstart` on your desktop or somewhere else.

If you'd rather not read the rest, you can watch [a video I made](https://www.bilibili.com/video/BV1af421f7Tw/) (in Chinese) instead.

{{<bilibili 1201958871>}}

## Creating a GitHub Repo

{{<figure src="/media/netlify/deploy-1.png" title="Create a new GitHub repo">}}

Log in to GitHub, click the plus sign to the left of your avatar, then click 'new repository'.

{{<figure src="/media/cnblog/website-tutorial-new-git-repo.png" title="New repo settings">}}

Enter any name you like under Repository name, such as mywebsite. Leave everything else as it is and click Create repository.

{{<figure src="/media/cnblog/website-tutorial-new-git-repo-copy-url.png" title="Copy the repo URL">}}

Then click to copy the URL.

Copy the code below, paste it into your terminal, and press Enter.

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

Go back to the quickstart folder, where you'll see a file called `vercel.json` (inspired by [Rick Cogley's post](https://discourse.gohugo.io/t/vercel-tips/34766)). Open it and change `HUGO_VERSION` to your Hugo version.

How do you check your Hugo version? Just type `hugo version` in the terminal. For example, I get

```bash
hugo v0.119.0-b84644c008e0dc2c4b67bd69cccf87a41a03937e+extended darwin/arm64 BuildDate=2023-09-24T15:20:17Z VendorInfo=brew
```

So my `HUGO_VERSION` is `0.119.0`.

Also, in `config.toml`, change `baseURL = "https://example.com"` to `baseURL = ""`.

Then go back to the terminal. Copy the code below (remember to replace `YOURREPO` with the URL you copied above), paste all of it into the terminal, and press Enter.

```bash
git remote add origin YOURREPO
git add .
git commit -m "first commit"
git branch -M main
git push -u origin main
```

## Vercel

{{<figure src="/media/cnblog/vercel-login.png" title="Vercel login">}}

Log in to [https://vercel.com/](https://vercel.com/) and click Continue with GitHub.

{{<figure src="/media/cnblog/vercel-add-new-project.png" title="Create a new project on Vercel">}}

Choose Add New -> Project.

{{<figure src="/media/cnblog/vercel-import-git-repo.png" title="Import a project on Vercel">}}

Find mywebsite and choose Import, then click Deploy on the next page. You'll then be able to see your website.

## Next Steps

### Adding a Blog Post

First, cd to your Hugo folder in the terminal, then enter:

```bash
hugo new content/cn/posts/2024-04-06-a-new-post.md
```

or

```bash
hugo new content/en/posts/2024-04-06-a-new-post.md
```

2021-04-06 is just an example; replace it with today's date. a-new-post is also just an example; replace it with any name you like.

Then enter

```bash
hugo server -D
```

Open the http://localhost:1313/ address shown in the terminal to see the latest version.

If everything looks fine, press Ctrl+C in the terminal to stop the preview. There's no need to close the terminal.

### Editing config.toml

There are a few things you need to change in the config.toml file in the root of your Hugo folder:

- baseURL: replace it with your website's domain, which should look something like `https://myblog-hongtao.vercel.app`.

- Github: replace every USERNAME with your GitHub username and every REPONAME with your repo name. Mine is mywebsite (if you named your repo something else, use that name instead)

- The text in the `i18n` folder.

### Updating Your Website

How do you update the website each time you change or add something?

The process goes like this:

We use `git add` to tell git what we want to update. If you updated README.md, use `git add README`. If you updated Chinese blog posts, use `git add cn/posts`. If you changed many things and don't want to add them one by one, use `git add .`, which includes all changes and new content.

Next, use `git commit -m "Message"`, for example: `git commit -m "Add a blog post"`.

Finally, upload with `git push`.

To sum up, each time you update your website, first `cd` to your Hugo folder, then run:

```bash
git add . 
git commit -m "Leave yourself a message"
git push
```

If even that feels like too much trouble, use a text editor to create a file called `deploy.sh` in the root of your Hugo folder, and paste this into it:

```bash
git add .
msg="updating site on $(date)" 
git commit -m "$msg"
git push
```

Then, each time you want to upload an update, just `cd` to your Hugo folder and run

```bash
bash deploy.sh
```

### Changing the Blog's Languages

If you only want to use Chinese, it's simple:

1. In `config.toml`, delete the whole `[languages.en]` section.
2. In `config.toml`, change `defaultContentLanguage = "en"` to `defaultContentLanguage = "cn"`
3. In `config.toml`, change `defaultContentLanguageInSubdir = true` to `defaultContentLanguageInSubdir = true`.

Just in case, I also made a Chinese-only version:
    - Github Repo: [https://github.com/hongtaoh/hugoht-cn-demo](https://github.com/hongtaoh/hugoht-cn-demo)
    - Demo: [https://hugoht-cn-demo.vercel.app](https://hugoht-cn-demo.vercel.app)


### Adding Comments

I recommend [giscus](https://giscus.app/). First, [install it on your GitHub account](https://github.com/apps/giscus). Then make sure Discussions is enabled for your repo (that is, mywebsite). To see how to enable it, look [here](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/enabling-or-disabling-github-discussions-for-a-repository#enabling-or-disabling-github-discussions-for-your-repository).

{{<figure src="https://docs.github.com/assets/cb-58111/mw-1440/images/help/discussions/public-repo-settings-global-nav-update.webp" title="Enable GitHub Discussions">}}

In the mywebsite repo, open Settings, scroll down to Discussions, and make sure it's checked. You don't need to click Set up Discussions next to it.

{{<figure src="/media/cnblog/github-discussions.png" title="Enable GitHub Discussions">}}

Then go back to [https://giscus.app/](https://giscus.app/) and enter `USERNAME/REPONAME` under the repository field. Mine is `hongtaoh/mywebsite`.

Scroll down to Discussion Category and choose Announcements. Under Features, I suggest checking 1 (reactions), 3 (place the comment box above the comments), and 4 (lazy loading):

{{<figure src="/media/cnblog/giscus.png" title="giscus settings">}}

Copy the code in the "Enable giscus" section. Then open `themes/hugo-ht/layouts/partials/comments.html` and replace the `<script></script>` code in it.

You should now see the comment section.





