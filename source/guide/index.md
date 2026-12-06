---
title: 操作指南
date: 2026-12-06 22:45:00
type: guide
---

这个博客的写作、构建和部署流程。日常发布只需要一次 `git push`。

## 一、部署原理

本地仓库只保存**源码**，构建和发布都在 GitHub 上自动完成：

```text
git push 到 main
  → 自动运行 .github/workflows/deploy.yml
  → npm install → hexo clean → hexo generate（生成 public/）
  → 把 public/ 发布到 GitHub Pages
  → https://99-wsj.github.io 生效（约 1 分钟）
```

`public/` 和 `node_modules/` 已在 `.gitignore` 中，不会被提交。

## 二、仓库位置

| 仓库 | 本地位置 | 远端 |
| --- | --- | --- |
| 博客 | `task/personal/personal_github/blog/99-WSJ.github.io`（git 仓库，main 分支，已关联远端） | `99-WSJ/99-WSJ.github.io` |
| 名片 | 没有本地仓库，只有草稿 `task/personal/personal_github/blog/99-WSJ/README.md` | `99-WSJ/99-WSJ` |

路径相对于桌面。名片草稿改了不会生效，需要按第八节接上远端后推送。

## 三、一次性设置

进入博客仓库目录后执行：

```bash
# 1. 让这个仓库走代理（git 直连 GitHub 不通时需要，端口换成你的代理端口）
git config --local http.proxy http://127.0.0.1:7897

# 2. 修复 npm 缓存目录不可写（现象：npm install 和 npx 报 EPERM）
npm config set cache "$LOCALAPPDATA/npm-cache"
```

- 第 1 条只对当前仓库生效，不影响其他项目。代理软件要开着，端口变了要同步改。
- 第 2 条是全局设置。PowerShell 或 cmd 下把 `"$LOCALAPPDATA/npm-cache"` 换成 `"%LOCALAPPDATA%\npm-cache"`。
- 这两条是针对本机环境的修复，没有在当前环境执行过，执行后建议各验证一次：

```bash
git config --local --get http.proxy   # 应输出 http://127.0.0.1:7897
npm config get cache                   # 应输出新的缓存目录
```

## 四、日常发文章

1. 在 `source/_posts/` 下新建 md 文件，头部格式：

```markdown
---
title: 文章标题
date: 2026-12-07 10:00:00
tags:
  - 随笔
categories:
  - 生活
---

正文……

<!-- more -->
```

`<!-- more -->` 之前的部分会作为首页摘要。

2. 本地预览（可选）：见第五节。

3. 提交并推送：

```bash
git add .
git commit -m "新增文章：文章标题"
git push
```

4. 到仓库的 Actions 页面等 `Deploy Hexo to GitHub Pages` 变成绿色对勾，再刷新 https://99-wsj.github.io 。

只发文章用不到 npm：不预览就直接推送，也可以在 GitHub 网页上直接往 `source/_posts/` 添加文件。

## 五、本地调试

### 1. 启动本地服务器

```bash
./node_modules/.bin/hexo server
```

打开 http://localhost:4000 ，`Ctrl+C` 停止。

已验证可访问：首页、`/guide/`、`/about/`、`/archives/`、文章页、`/atom.xml`、`/css/index.css`、`/js/main.js`、`/search.xml`。

保存 `source/` 下的文件后刷新浏览器即可看到效果（已验证）。server 模式不会在终端打印重新生成的日志，看页面就行。

| 参数 | 作用 |
| --- | --- |
| `-p, --port` | 换端口，例如 `./node_modules/.bin/hexo server -p 4001` |
| `-o, --open` | 启动后自动打开浏览器 |
| `-s, --static` | 只提供静态文件，不重新生成 |

### 2. 只验证构建

```bash
./node_modules/.bin/hexo clean      # 清空 public/ 和缓存 db.json
./node_modules/.bin/hexo generate   # 生成到 public/
```

末尾出现 `INFO 24 files generated in …` 且没有 `WARN`、`ERROR` 即正常（文件数随文章增加）。`_config*.yml` 缩进错误、文章头部格式错误都会在这里报出来。

### 3. 排查问题

| 目的 | 命令 |
| --- | --- |
| 输出详细日志 | 命令后加 `--debug`，例如 `./node_modules/.bin/hexo server --debug` |
| 确认文章是否被识别 | `./node_modules/.bin/hexo list post` |
| 改完配置没生效 | `Ctrl+C` 停止 server，`hexo clean` 后重新启动 |

### 4. 不启动 server 的预览方式

直接预览构建产物，同样已验证：

```bash
./node_modules/.bin/hexo generate
python -m http.server 4000 --directory public
```

需要边改边看时，另开终端执行 `./node_modules/.bin/hexo generate --watch`，保存后 `public/` 自动更新。

必须通过 http://localhost:4000 访问。直接双击 `public/index.html` 会样式丢失，因为页面里的 CSS 和 JS 用的是 `/css/…`、`/js/…` 这样的根路径。

### 5. hexo server 的来历

`server` 命令来自插件 hexo-server 3.0.0，2026-12-06 加入 `package.json`。hexo 6.3.0 自带的命令入口和 hexo-cli 4.3.2 都不提供它，所以 `npm install` 必须按 `package-lock.json` 装上这个插件，否则 `hexo server` 会提示命令不存在。

## 六、换电脑或重建仓库

### 换电脑

```bash
git clone https://github.com/99-WSJ/99-WSJ.github.io.git
cd 99-WSJ.github.io
npm install
```

之后按第三节做一次性设置。`npm install` 会按 `package-lock.json` 安装相同版本的依赖。

### 从零部署

适用于仓库被删除后重建。

1. 在 GitHub 新建 Public 仓库，名字必须是 `99-WSJ.github.io`。
2. 检查第七节的硬约束。
3. 安装依赖并本地验证：

```bash
npm install
./node_modules/.bin/hexo clean
./node_modules/.bin/hexo generate
```

末尾出现 `INFO 24 files generated in …` 且没有 `ERROR` 即正常（文件数会随文章增加）。

4. 变成 git 仓库并关联远端：

```bash
git init -b main
git remote add origin https://github.com/99-WSJ/99-WSJ.github.io.git
```

5. 提交并推送：

```bash
git add -A
git commit -m "初始提交"
git push -u origin main
```

首次推送会弹出 GitHub 登录窗口，授权一次即可。

6. 仓库 Settings → Pages → Build and deployment → Source 选 **GitHub Actions**。

7. 推送后 Actions 自动运行，跑完后打开站点检查。

如果远端不是空仓库（例如在网页上建仓库时勾选了 README），在第 4、5 步之间加这三条，让本地提交接在远端提交之后，变成普通推送而不是强推：

```bash
git fetch origin
git reset origin/main
git checkout -- README.md
```

## 七、硬约束

| 约束 | 原因 |
| --- | --- |
| 不创建 `CNAME` 文件 | 会让 99-wsj.github.io 被 301 跳走，站点打不开 |
| `_config.yml` 的 `url` 为 `https://99-wsj.github.io` | RSS、sitemap、评论、OG 都依赖它 |
| Pages 来源只用 GitHub Actions | 与"从分支发布"混用会互相覆盖 |
| Butterfly 锁 4.x（`~4.13.0`） | 5.x 配置结构不同 |
| 文章正文只存博客仓库 | 避免两份内容不同步 |

## 八、改名片

名片就是 `99-WSJ/99-WSJ` 仓库的 README，显示在 https://github.com/99-WSJ 。草稿在 `blog/99-WSJ/README.md`，先把它接上远端：

```bash
cd ../99-WSJ
git init -b main
git remote add origin https://github.com/99-WSJ/99-WSJ.git
git config --local http.proxy http://127.0.0.1:7897
git fetch origin
git reset origin/main
```

之后改 `README.md`，再 `git add .`、`git commit -m "更新名片"`、`git push`。名片不需要构建，推送后立即生效。

这组命令没有在当前环境执行过，做法与博客仓库相同。

## 九、故障排查

| 现象 | 原因与处理 |
| --- | --- |
| `git push` 连接超时 | 代理没开或端口变了，检查 `git config --local --get http.proxy` |
| Actions 里出现 `pages-build-deployment` 失败 | Pages 来源还是"从分支发布"，按第六节第 6 步改成 GitHub Actions |
| `Deploy Hexo to GitHub Pages` 失败 | 点进红色运行看日志，多为 `_config*.yml` 缩进错误或文章头部格式错误 |
| `npm install` 或 `npx` 报 EPERM | npm 缓存目录不可写，按第三节第 2 条处理 |
| `hexo server` 提示命令不存在 | 依赖没装全，执行 `npm install` |
| 本地预览样式丢失 | 用了文件管理器直接打开 HTML，必须通过 http://localhost:4000 访问 |
| 站点内容不对，想回到上一版 | `git log --oneline` 找到提交号，`git revert 提交号` 后 `git push`，会触发重新部署 |
| 想手动重新部署 | Actions 页面左侧选 `Deploy Hexo to GitHub Pages`，点 Run workflow |
