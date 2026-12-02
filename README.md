# vrcm-team.github.io

VRCM 分享链接用的域名根站点。

- `.well-known/assetlinks.json`：Android App Links 验证。包名是 `io.github.vrcmteam.vrcm`，指纹是 GitHub 发布签名；如果走 Google Play App Signing，还要加上 Play 的签名指纹。
- `.well-known/apple-app-site-association`：iOS Universal Links 验证，Team ID 是 `YZ73QQ6N2X`。
- `404.html`：分享链接没被系统直接交给 App 时打开。页面不做任何自动跳转，只有用户点按钮才会打开 App 或其他站点，因为 QQ、微信会拦截自动跳转的分享页（2026-12 曾因自动跳转被 QQ 拦截）。iOS 和 Android 显示“在 VRCM 中打开”（iOS 用 `vrcm://`，Android 用带 vrchat.com 回退地址的 `intent://`）和“前往 VRChat 网站”；安卓 QQ 和微信会拦截打开 App 的链接，只显示网站按钮，并提示复制链接后打开 VRCM（VRCM 会识别剪贴板里的链接）；电脑上只显示网站按钮。页面不加载任何外部资源，GitHub 访问慢时也只需要下载这一个文件。页面文字支持简体中文、繁体中文、英文和日文，默认按浏览器语言选择，卡片下方可以手动切换。
- `index.html`：根路径跳到介绍页 `/VRCM/`（由 VRCM 仓库发布）。
- `.nojekyll`：防止 Jekyll 忽略 `.well-known` 目录。
