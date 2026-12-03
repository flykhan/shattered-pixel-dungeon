# 关于这个 fork

这是 [Shattered Pixel Dungeon](https://github.com/00-Evan/shattered-pixel-dungeon) 的 fork，当前**源码与上游 `master` 完全一致**，只新增了构建流水线。

## 构建产物

- 工作流：`.github/workflows/build-apk.yml`（手动触发，或 push `v*` tag）
- 版本号沿用上游 `build.gradle` 里的 `appVersionName` / `appVersionCode`
- tag 格式：`v<上游版本>-flykhan.<run number>`
- 签名：自签证书（CN=flykhan），密钥存在仓库 Actions secrets（`KEYSTORE_BASE64` / `KEYSTORE_PASSWORD` / `KEY_ALIAS`），构建时还原，仓库里不留明文
- 证书 SHA-256：`CB:66:55:48:6D:47:9A:49:D0:2D:A2:95:E8:D3:52:5B:EF:47:45:29:B9:99:D4:A1:A8:BE:70:7B:5F:42:E3:DE`

自签证书与官方 / F-Droid 版本不同，首次安装需先卸载官方版；本仓库之后的版本之间可以互相覆盖升级。

## 许可

上游为 GPL-3.0。本仓库同样以 GPL-3.0 分发，源码即上游源码加这个工作流。

如果要把这个版本发布到 Google Play 之类的商店，按上游 `docs/recommended-changes.md` 的要求，应用名里不能含 "Pixel Dungeon"，核心视觉也要改，credits 里已有署名不能删。

## 上游同步

```bash
git remote add upstream https://github.com/00-Evan/shattered-pixel-dungeon.git
git fetch upstream master
git merge upstream/master
```