# HelloModel Releases

本仓库只发布 HelloModel 桌面版安装包、SHA-256 校验文件与版本清单，不包含任何源代码。

## 最新版本

- 版本：1.1.0-desktop.5
- Release：v1.1.0-desktop.5
- 安装包：HelloModel_1.1.0-desktop.5_x64-setup.exe
- 校验文件：SHA256SUMS.txt
- 版本清单：latest.json

## 下载与校验

从 Releases 页面下载安装包，或用版本清单里的 `url` 直接下载。下载后可在同一目录校验：

```
certutil -hashfile HelloModel_1.1.0-desktop.5_x64-setup.exe SHA256
```

结果应与 `SHA256SUMS.txt` 和 `latest.json` 中的 `sha256` 一致。

## 安装

双击 `HelloModel_1.1.0-desktop.5_x64-setup.exe` 即可安装。若安装包所在目录的完整性级别导致 NSIS 无法写入临时目录，请运行同目录的 `install-setup.cmd`；它会把安装包暂存到 `%TEMP%` 后再启动。

## 版本清单

`latest.json` 位于默认分支根目录，包含：`version`、`tag`、`installer`、`url`、`size`、`sha256`、`publishedAt` 和 `assets`。

## 许可

本仓库仅用于发布 HelloModel 安装包。HelloModel 为专有软件，版权所有，保留所有权利。允许下载并安装使用；未经书面许可，不得修改、再分发、出售或用于其他商业用途。

第三方组件许可见 `THIRD-PARTY-NOTICES.md` 与 `licenses/llamaCpp-LICENSE.txt`。
