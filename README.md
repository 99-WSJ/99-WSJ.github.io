# 99-WSJ.github.io

个人博客（Hexo + Butterfly），线上地址：https://99-wsj.github.io

## 常用命令

在仓库根目录执行（Git Bash）：

```bash
# 本地预览，访问 http://localhost:4000
./node_modules/.bin/hexo server

# 发布：推送后 GitHub Actions 自动构建并部署到 GitHub Pages
git add .
git commit -m "新增文章：文章标题"
git push
```

本地调试的完整步骤见操作指南第五节。

## 写作与部署

完整步骤见 [操作指南](https://99-wsj.github.io/guide/)（源文件：[source/guide/index.md](source/guide/index.md)）。

## 目录结构

| 路径 | 内容 |
| --- | --- |
| `source/_posts/` | 文章正文 |
| `source/about/` | 关于页 |
| `source/guide/` | 操作指南 |
| `_config.yml` | Hexo 主配置 |
| `_config.butterfly.yml` | Butterfly 主题配置 |
| `.github/workflows/deploy.yml` | 自动部署工作流 |
