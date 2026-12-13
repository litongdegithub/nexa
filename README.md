# 守界 Vigil · 落地页

个人专属服务器与住宅 IP 的单页落地页（纯 HTML + 内联 CSS/SVG，无外部依赖、无图片、无 JS 框架）。

## 地址

| 用途 | 地址 |
|---|---|
| 正式页面（源在这里） | https://litongintl.com/nexa/ |
| 源文件所在仓库 | `litongdegithub/website` → `nexa/index.html` |
| 下载包（Release 附件） | https://github.com/litongdegithub/vigil/releases/latest |
| 本仓库 | 已改为跳转页，仅保留旧链接可用 |

## 本仓库现状

`index.html` 现在只是一个跳转页：访问 https://litongdegithub.github.io/vigil/ 会自动跳到
https://litongintl.com/nexa/ 。真实页面不在这里维护，改这个文件不会影响线上页面。

## 正式页面的更新流程

源文件是本地的 `vigil-standalone-v3.html`，改完后同步到 `website` 仓库：

```powershell
cd D:\project\vigil-review
# 1) 改 vigil-standalone-v3.html
# 2) 同步到 website 仓库的 nexa/index.html 并推送（建议 clone 到临时目录操作）
git clone --depth 1 https://github.com/litongdegithub/website.git $env:TEMP\website-deploy
Copy-Item vigil-standalone-v3.html "$env:TEMP\website-deploy\nexa\index.html" -Force
git -C $env:TEMP\website-deploy -c core.autocrlf=false commit -am "update nexa page"
git -C $env:TEMP\website-deploy push
```

推送后 GitHub Pages 自动重建，约 30 秒生效。

## 下载包发布流程

1. 在本仓库 Releases 新建 tag（如 `v1.0.1`）
2. 上传两个附件，**文件名必须固定**：
   - `Nexa-macOS.dmg`
   - `Nexa-Windows.zip`
3. 页面按钮用的是 `releases/latest/download/<文件名>`，发版后页面无需改动
