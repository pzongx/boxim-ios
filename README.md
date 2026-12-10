# 盒子IM iOS 原生安装包工程（免费 7 天签名专用）

本目录是一个纯原生 Swift (UIKit + WKWebView) 的 iOS 工程，内置 GitHub Actions 免费 macOS 云编译工作流，**无需 Mac 电脑，无需 \$99/年苹果开发者账号**，即可生成无签名 `BoxIM-unsigned.ipa`，配合电脑上已装好的 **Sideloadly** 使用个人免费 Apple ID 进行 7 天签名并安装到 iPhone。

## 已内置的 iOS 适配特性

- 加载你的自建移动服务端界面：`https://chat.yu158.vip/h5/`（与微信一致的手机端布局）
- 完整中文系统权限描述：相机、麦克风、相册读写、本地网络
- iPhone 刘海屏 / 灵动岛顶部与底部 Home Indicator 原生安全区适配
- iOS 静音键外放语音消息（`AVAudioSession.Category.playback`）
- iOS 15+ 相机/麦克风媒体采集权限自动放行（避免反复弹窗）
- 后台切回前台自动触发 WebSocket 存活探测与断线补拉消息
- 无付费开发者专属 Entitlements，兼容 Sideloadly / 爱思助手免费个人 Apple ID 签名

## 3 步获取 `BoxIM-unsigned.ipa` 并装进 iPhone

1. 在 GitHub 新建一个仓库（公开或私有均可），将本文件夹 (`ios-app`) 里的所有文件推送进去（包含隐藏目录 `.github/workflows/build-ios.yml`）。
2. 打开仓库的 **Actions** 页面 -> 选择 **Build BoxIM iOS IPA (Unsigned)** -> 点击右侧 **Run workflow**（约 2~3 分钟编译完成），在结果页底部 **Artifacts** 下载 `BoxIM-unsigned-ipa` 并解压得到 `BoxIM-unsigned.ipa`。
3. 数据线连接 iPhone 到电脑 -> 打开桌面 **Sideloadly** -> 拖入 `BoxIM-unsigned.ipa` -> 输入你的免费 Apple ID 登录签名并安装（勾选 **Wi-Fi Refresh** 可同 Wi-Fi 自动无感续签）。
4. 首次打开前在 iPhone 上依次操作：
   - **设置 -> 隐私与安全性 -> 开发者模式**（iOS 16+ 需开启一次）
   - **设置 -> 通用 -> VPN 与设备管理** -> 点你的 Apple ID 证书 -> **信任**
