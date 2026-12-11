# Eric's Blog

博客使用 Hugo 和仓库内的 Blowfish 模板、样式及脚本。

## 本地预览与构建

使用 **Hugo Extended 0.155.3**，与 GitHub Pages 和 Netlify 保持一致。
无需初始化 `themes/blowfish` 子模块，日常写作也无需安装 Node 依赖。

```sh
hugo server -D
hugo --minify
```

也可以使用 `npm run dev` 和 `npm run build`。构建结果在 `public/`。

修改 Tailwind 样式时，使用 Node.js 22 安装依赖并重新生成 CSS：

```sh
PUPPETEER_SKIP_DOWNLOAD=true npm ci
npm run build:css
```

实时编译样式使用 `npm run dev:css`，并在另一终端运行 Hugo。
编译后的 `assets/css/compiled/main.css` 需要随样式改动一起提交，部署直接使用它。

## 配置与部署

- `hugo.toml`：正式域名 `https://noobmeow.icu/` 和 Hugo 版本要求。
- `config/_default/`：站点选项、作者资料、导航和 Markdown 设置。
- `.github/workflows/gh-pages.yml`：推送到 `main` 后构建并发布到 `gh-pages`。
- `static/CNAME`：GitHub Pages 自定义域名。
- `netlify.toml`：从仓库根目录构建，发布 `public/`，不发布草稿。

文章保存在 `content/posts/`。导航中的 `life` 入口已移除，已有文章和分类仍保留。

## 待补充的文章资源

`content/posts/1771043013887-post18/index.md` 引用的 `image.png` 和
`image-1.png` 未包含在仓库中。需要将原图补到这篇文章所在目录，才能恢复显示。
