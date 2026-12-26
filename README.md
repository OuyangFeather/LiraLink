# LiraLink

LiraLink 是面向 Windows 游戏电脑与 Android 手机的硬件串流套件。Windows 主机负责 Sunshine、设备连接确认和 IPv6 直连地址；Android 是 LumaLink 统一客户端；Windows 端还可作为控制器连接另一台 Sunshine/LumaLink 主机，并实时显示从 Moonlight 当前串流读取的性能数据。

## 下载

- [Windows IPv6 主机安装程序](https://github.com/OuyangFeather/LiraLink/releases/latest/download/LiraLink-Setup-IPv6.exe)
- [Android 客户端 APK](https://github.com/OuyangFeather/LiraLink/releases/latest/download/LiraLink-Android-2.1.apk)
- [官网 GitHub Pages](https://OuyangFeather.github.io/LiraLink/)

## 校验值（v2.1.0）

- `LiraLink-Setup-IPv6.exe`: `cf23811b8afed648786262eed4fd641d0d4a615317b92aafc1bb316d1d58c776`
- `LiraLink-Android-2.1.apk`: `2f86c76687e67fe9476c0903056569b938d27c5bc6f7141f02be544f7537a835`

## 功能

- Windows 10/11 x64 与 Android 5+。
- IPv6 直连模式不依赖自建目录服务器；手机输入主机展示的 `[IPv6]:47984` 地址。跨网络需要两端具有可用 IPv6，且路由器 IPv6 防火墙允许 Sunshine 的 TCP/UDP 端口入站。
- Windows 支持 NVIDIA NVENC 硬件编码、保留分辨率/30·60·120FPS/码率档位，使用页面内连接二次确认与 IPv6 地址显示。
- 电脑控制端复用随包的 Moonlight-Qt 6.1.0：实时读取 Moonlight 每秒叠层，显示 FPS、分辨率、RTT、主机处理/解码耗时、下行网络丢帧/抖动丢帧。
- 带宽是整机网卡估算而非串流独占；UDP包丢率、上行丢包率无可靠数据源，明确标注不可用，不伪造。
- 安装器可选择其他磁盘作为安装目录（浏览其他磁盘），自动创建桌面快捷方式、开始菜单和卸载项。

## 限制

- Windows 安装程序未购买商业 Authenticode 证书，SmartScreen 可能显示未知发布者；请核对 Release 附件哈希。
- IPv6 直连是否成功取决于两端网络与路由器 IPv6 入站策略；未对所有环境保证。
- 目录服务器模式/旧固定6位码为历史版本，当前官网主推 IPv6 直连低开销版。
- 第三方组件包括 Moonlight-Qt（GPL）、Sunshine、Virtual Display Driver 等，详见 Windows 包内 `THIRD-PARTY-NOTICES.md`。

## 复现构建

构建脚本和源码保留在交付工作区；Windows 主机通过 `LumaLinkPro/build-ui.ps1`，Android 通过 Gradle `assembleNonRootRelease`，安装器通过各安装器目录的 `build-installer.ps1`。版本当前为 Windows 2.1、Android 2.1 build439、IPv6 安装器。
