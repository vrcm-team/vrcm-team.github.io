# vrcm-team.github.io

VRCM 分享链接用的域名根站点。

- `.well-known/assetlinks.json`：Android App Links 验证。包名是 `io.github.vrcmteam.vrcm`，指纹是 GitHub 发布签名；如果走 Google Play App Signing，还要加上 Play 的签名指纹。
- `.well-known/apple-app-site-association`：iOS Universal Links 验证，Team ID 是 `YZ73QQ6N2X`。
- `404.html`：分享链接没被系统直接交给 App 时打开。iOS 和 Android 直接显示“在 VRCM 中打开”和“前往 VRChat 网站”两个按钮。Android 页面加载完后还会自动尝试打开一次 VRCM（不带回退地址的 `intent://`）：从其他 App 打开链接时 Chrome 允许，VRCM 会直接弹出；在地址栏输入或粘贴的链接 Chrome 不允许自动打开，页面停在按钮页（Chrome 顶部也会提示“继续访问 VRCM”），点按钮即可打开。按钮里的 `intent://` 带 vrchat.com 回退地址，没装 VRCM 时点了会去 vrchat.com。iOS 只允许用户点击后打开其他 App（`vrcm://`），所以不自动尝试。手机上页面不会自动跳到其他站点，因为分不清“没装 VRCM”和“浏览器拒绝打开”。其他平台直接跳到 vrchat.com。页面文字支持简体中文、繁体中文、英文和日文，默认按浏览器语言选择，卡片下方可以手动切换。
- `index.html`：根路径跳到介绍页 `/VRCM/`（由 VRCM 仓库发布）。
- `.nojekyll`：防止 Jekyll 忽略 `.well-known` 目录。
