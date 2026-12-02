# vrcm-team.github.io

VRCM 分享链接用的域名根站点。

- `.well-known/assetlinks.json`：Android App Links 验证。包名是 `io.github.vrcmteam.vrcm`，指纹是 GitHub 发布签名；如果走 Google Play App Signing，还要加上 Play 的签名指纹。
- `.well-known/apple-app-site-association`：iOS Universal Links 验证，Team ID 是 `YZ73QQ6N2X`。
- `404.html`：分享链接没被系统直接交给 App 时打开。Android 上会立刻自动尝试打开 VRCM（带 vrchat.com 回退地址的 `intent://`）；2 秒后页面仍在前台，说明没装 VRCM 或跳转被拦截（例如 QQ、微信），就自动跳到 vrchat.com 的同一页面；页面期间失去焦点或被切到后台时取消跳转，用户回来后显示两个按钮。iOS 只允许用户点击后打开其他 App，自动发出的 `vrcm://` 会被忽略，所以 iOS 直接显示“在 VRCM 中打开”和“前往 VRChat 网站”两个按钮，不做自动跳转。其他平台直接跳到 vrchat.com。页面文字支持简体中文、繁体中文、英文和日文，默认按浏览器语言选择，按钮页下方可以手动切换。
- `index.html`：根路径跳到介绍页 `/VRCM/`（由 VRCM 仓库发布）。
- `.nojekyll`：防止 Jekyll 忽略 `.well-known` 目录。
