# Facet（Ad Hoc 重签名）

上游 [huami1314/Facet](https://github.com/huami1314/Facet)（GPL-3.0）v0.2.6 未签名 IPA 的个人重签名仓库：改包名为 `com.qiuyuebai.facet`（小组件扩展 `com.qiuyuebai.facet.Widgets`），用 Apple Distribution 证书 + Ad Hoc 描述文件在 GitHub Actions 手动触发签名，签好包提交到 `ota/`。

安装（iPhone Safari 打开）：https://oesp.tail15a791.ts.net/facet/

直链：`itms-services://?action=download-manifest&url=https://oesp.tail15a791.ts.net/facet/manifest.plist`

升版：把新版未签名 IPA 换成仓库根目录 `Facet.ipa`，改 `.github/workflows/sign.yml` 里的 bundle-version 与提交信息，手动 Run workflow。
