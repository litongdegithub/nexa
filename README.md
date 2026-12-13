# 守界 Vigil · 落地页

个人专属服务器与住宅 IP 的单页落地页（纯 HTML + 内联 CSS/SVG，无外部依赖、无图片、无 JS 框架）。

- 线上地址：https://litongdegithub.github.io/vigil/
- 发布文件：`index.html`（由 `vigil-standalone-v3.html` 同步而来）

## 更新流程

```powershell
cd D:\project\vigil-review
Copy-Item vigil-standalone-v3.html index.html -Force
git add index.html
git commit -m "更新页面"
git push
```

推送到 `main` 后 GitHub Pages 会自动重新构建，约 30 秒生效。

## 说明

- 页面是单文件自包含结构：样式、图标（内联 SVG base64）全部在 `index.html` 里。
- 评审用的 `*.png` 截图被 `.gitignore` 排除，只发布页面本体。
