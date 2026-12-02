# vrcm-team.github.io

VRCM 分享链接用的域名根站点。

- `.well-known/assetlinks.json`：Android App Links 验证。包名是 `io.github.vrcmteam.vrcm`，指纹是 GitHub 发布签名；如果走 Google Play App Signing，还要加上 Play 的签名指纹。
- `.well-known/apple-app-site-association`：iOS Universal Links 验证，Team ID 是 `YZ73QQ6N2X`。
- `404.html`：分享链接没被系统直接交给 App 时打开。iOS 和 Android 显示“在 VRCM 中打开”（iOS 用 `vrcm://`，Android 用带 vrchat.com 回退地址的 `intent://`）和“前往 VRChat 网站”两个按钮；其他平台原样跳到 vrchat.com。安卓的 QQ 和微信内置浏览器会拦截 `intent://` 和 `vrcm://`，所以在这两个 App 里不显示“在 VRCM 中打开”，改为提示从右上角“···”选择“在浏览器打开”；交给系统浏览器后，App Links 会直接打开 VRCM，或者再次显示这个页面并带上能用的按钮。页面文字支持简体中文、繁体中文、英文和日文：默认按浏览器语言选择，卡片下方可以手动切换，选择会记在浏览器的 localStorage 里。
- `index.html`：根路径跳到介绍页 `/VRCM/`（由 VRCM 仓库发布）。
- `.nojekyll`：防止 Jekyll 忽略 `.well-known` 目录。
