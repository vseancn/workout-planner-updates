# workout-planner-updates

个人锻炼 App「自练」（workout-planner）的公开更新分发仓库，仅用于应用内自更新。

| 文件 | 说明 |
| --- | --- |
| `version.json` | 版本清单：versionCode、versionName、apkUrl、sha256、changelog、minSupportedCode |
| `self-practice-v<版本号>.apk` | 对应版本的安装包（固定签名，可覆盖安装） |

命名规范：`self-practice + 版本号`，与私有仓库的 Release 标题、Actions 产物保持一致。

版本清单地址（App 内置默认更新源）：
https://raw.githubusercontent.com/vseancn/workout-planner-updates/main/version.json

发布方式：把新版本 APK 与重新生成的 `version.json` 一起推到 `main` 根目录即可，
清单里的 `apkUrl` 指向本仓库对应文件的 raw 直链。
