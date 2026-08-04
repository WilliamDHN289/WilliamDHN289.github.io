# Haonan DENG — Personal Academic Website

个人学术网站，基于 [Academic Pages](https://github.com/academicpages/academicpages.github.io)（Jekyll + GitHub Pages）。

网站地址（部署后）：**https://williamdhn289.github.io**

---

## 一、首次部署（约 5 分钟）

1. 在 GitHub 上新建一个**空仓库**，名字必须是 `WilliamDHN289.github.io`（用户名 + `.github.io`，这样才是永久个人主页地址）。不要勾选 "Add a README"。

2. 在本目录下执行（仓库已经初始化好并完成首次 commit）：

   ```bash
   cd "/Users/denghaonan/Desktop/找工作找实习/personal_website"
   git remote add origin https://github.com/WilliamDHN289/WilliamDHN289.github.io.git
   git push -u origin main
   ```

3. 打开仓库的 **Settings → Pages**，把 **Source** 设为 **GitHub Actions**。

4. 等 1–2 分钟，Actions 里的 "Deploy site to GitHub Pages" 跑完，访问 https://williamdhn289.github.io 即可。

之后每次 `git push` 到 `main`，网站会自动重新构建、自动更新。

### 想用自己的域名（可选）

买域名后，在仓库根目录新建 `CNAME` 文件，内容写域名（如 `haonandeng.com`），并在域名商处把 DNS 指向 GitHub Pages；然后把 `_config.yml` 里的 `url` 改成该域名。

---

## 二、目录结构

| 路径 | 作用 |
| --- | --- |
| `_config.yml` | 全站配置：姓名、简介、邮箱、社交链接、collections |
| `_data/navigation.yml` | 顶部导航栏 |
| `_pages/about.md` | **首页**（个人简介 / 研究兴趣 / News / 教育背景） |
| `_pages/cv.md` | CV 页面（HTML 版完整简历） |
| `_pages/research.html` | Research 列表页 |
| `_pages/workingpapers.html` | Working Papers 列表页 |
| `_pages/portfolio.html` | Projects 列表页（permalink 是 `/projects/`） |
| `_workingpapers/` | **每篇 working paper 一个 md 文件**（只有 front matter，无正文） |
| `_research/` | 每个研究项目一个 md 文件 |
| `_portfolio/` | 每个课程 / 工程项目一个 md 文件 |
| `_publications/` | 正式发表的论文（目前为空） |
| `files/` | CV PDF（`Haonan_Deng_CV.pdf`） |
| `images/profile.jpg` | 侧边栏头像 |

---

## 三、日常怎么改

### 加一篇新的 Working Paper

Working Papers 页面**只显示三样东西：标题、作者、状态**。标题直接链到 SSRN/DOI，没有站内详情页（`_config.yml` 里这个 collection 是 `output: false`，纯数据）。

在 `_workingpapers/` 下复制一份现有文件（文件名格式 `YYYY-MM-DD-短标题.md`），整个文件就只有 front matter：

```yaml
---
title: "论文标题"
collection: workingpapers
date: 2026-08-04                                   # 只用于排序（新的排在上面）
authors: 'Haonan Deng, Coauthor Name'
status: 'MSOM Major Revision · INFORMS RMP 2026'   # 显示在标题右边的小字
paperurl: 'https://doi.org/...'                    # 标题的超链接；留空标题就不可点
---
```

### 论文正式发表后

把它从 `_workingpapers/` 移到 `_publications/`，把 `collection:` 改成 `publications`，`status` 改成期刊卷期即可。Working Papers 页面会自动在下方多出一个 "Publications" 区块（`_publications/` 非空时才显示），样式和上面一致。

### 加一个研究项目 / 课程项目

分别在 `_research/` 或 `_portfolio/` 里复制一个文件改内容即可。这两类**有**站内详情页：`excerpt` 显示在列表页，`---` 以下的正文是详情页内容；其余字段含义看现有文件（`role`、`institution`、`advisor`、`daterange`、`methods` / `stack`）。

### 加一个 Conference Presentation

Talks 栏目已删除，会议报告记录在 `_pages/cv.md` 的 "Conference Presentations" 一节，直接加一行即可。

### 更新 CV PDF

直接覆盖 `files/Haonan_Deng_CV.pdf`（文件名保持不变，页面链接就不用改）。同时记得更新 `_pages/cv.md` 里的 HTML 版内容。

### 换头像

覆盖 `images/profile.jpg`（正方形效果最好），或改 `_config.yml` 里的 `author.avatar`。

### 换配色

改 `_config.yml` 里的 `site_theme`，可选：`default`、`air`、`sunrise`、`mint`、`dirt`、`contrast`。

---

## 四、本地预览（可选）

需要 Ruby ≥ 3.0（macOS 自带的是 2.6，装 Homebrew 后 `brew install ruby` 即可）：

```bash
bundle install
bundle exec jekyll serve -l -H localhost
# 打开 http://localhost:4000
```

不装 Ruby 也可以直接 push 到 GitHub，用 Actions 的构建结果来验证。

---

模板来源：[academicpages](https://github.com/academicpages/academicpages.github.io)（MIT License），fork 自 [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes)。
