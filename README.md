# 安之若命

个人博客：旅游、美食、科技。用 Hugo 生成，PaperMod 主题。

## 本地预览

```bash
hugo server
```

打开 http://localhost:1313 预览。

## 部署到 Cloudflare Pages

1. 把本仓库连接到 Cloudflare Pages。
2. 构建设置：
   - 构建命令：`hugo`
   - 输出目录：`public`
   - 环境变量：`HUGO_VERSION = 0.171.1`（主题 PaperMod 要求 Hugo ≥ 0.158.0，别用太旧的版本）
3. 保存后自动构建上线；每次推送新文章都会自动重新部署。

## 写新文章

在 `content/posts/` 下新建一个 `.md` 文件，参考已有文章的 front matter（标题、日期、分类、标签），推送后自动发布。

## 目录说明

- `content/posts/`：文章
- `content/about.md`：关于页
- `themes/PaperMod/`：主题文件（已直接放入仓库，构建时无需额外拉取）
- `hugo.toml`：站点配置
