# TB 工具箱（自用）

安卓自研工具箱，包名 `com.tb.toolbox`，TB 签名，未 root，靠 Shizuku 做系统级动作。

## 能干什么

- 防锁机护盾：1 秒级轮询前台 + 逃生页 + 白名单/黑名单/信任 + Shizuku 硬拆；普通模式（不接 Shizuku）也能挡一部分
- 帧率/分辨率：读真机支持的档位，`cmd display set-user-preferred-display-mode 宽 高 帧率` 真切模式
- APK 查毒：本地静态扫描（权限/组件/dex 特征/加固特征），出风险分，SHA-256 一键复制去 VirusTotal
- 辅助功能：字体缩放、颜色反转、外接键鼠手柄检测、悬浮快捷面板
- 界面：真实视频背景 + 实时粒子层 + 玻璃卡，全透明

## 更新通道

主通道（Tiana Cloud，国内可达）：

- 版本清单 https://tiana-amm23fq5tj7o.pages.dev/latest.json
- 云端黑名单 https://tiana-amm23fq5tj7o.pages.dev/blacklist.json

备用通道（本仓库 + jsDelivr 国内加速）：

- 版本清单 https://cdn.jsdelivr.net/gh/ccc22222525252/tb-toolbox@main/latest.json
- 云端黑名单 https://cdn.jsdelivr.net/gh/ccc22222525252/tb-toolbox@main/blacklist.json

字段说明：`latest.json` 用 `code`(versionCode) / `name` / `url` / `notes` / `at`；
`blacklist.json` 用 `updated` / `pkgs`（包名数组，客户端只做并集合并，不删本地条目）。

## 版本记录

- 8.2 双通道更新检查：Tiana 拉不到自动回落 jsDelivr
- 8.1 在线检查更新 + 云端黑名单拉取
- 8.0 辅助功能、悬浮快捷面板、APK 查毒；文案修正
