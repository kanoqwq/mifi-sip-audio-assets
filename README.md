# 蜂窝 SIP 网关音频模块

这里提供 [OpenWrt 蜂窝 SIP 网关](https://github.com/kanoqwq/mifi-sip-openwrt) 的 ARM64 音频模块归档。每套模块对应特定内核构建。归档内的 `BUILD.json` 记录依赖、加载顺序及文件校验值。

> [!WARNING]
> **合规使用与免责声明**
>
> 本仓库的音频模块和 DSP 固件仅可用于合法且已获授权的设备调试、开发或部署。严禁将这些资产用于诈骗、骚扰、非法外呼、未经授权接入通信系统，或非法监听、录制、截取及传播通信内容。
>
> 使用前请确认你有权操作目标设备，并核对模块与固件、内核及 ABI 的兼容性。涉及通话录音或其他通信内容时，应依法取得必要授权或同意，并妥善保护相关数据。使用者须遵守适用的法律法规，并对自己的部署和使用行为负责。

## 下载

- [Pro · 6.12.94-u30pro-p1 · 11 个模块](https://github.com/kanoqwq/mifi-sip-audio-assets/releases/download/audio-r26/pro-audio-module-candidate-aarch64.tar.gz)
- [MU300 · 6.18.54 · 29 个模块及对应源码](https://github.com/kanoqwq/mifi-sip-audio-assets/releases/download/audio-r26/mu300-audio-modules-6.18.54-aarch64.tar.gz)
- [MU300 · 7.2.8 · 29 个模块及对应源码](https://github.com/kanoqwq/mifi-sip-audio-assets/releases/download/audio-r26/mu300-audio-modules-7.2.8-aarch64.tar.gz)
- [MU300 DSP · agdsp.bin](https://github.com/kanoqwq/mifi-sip-audio-assets/releases/download/audio-r26/agdsp.bin)

MU300 用户先运行 `uname -r`，再选与所用固件内核 ABI 匹配的归档或 APK。

归档包含模块和许可文本。MU300 归档同时包含已导入的驱动源码和来源记录。插件侧构建入口位于 [SIP 网关源码仓库](https://github.com/kanoqwq/mifi-sip-openwrt)，对应固件项目为 [Pro](https://github.com/kanoqwq/u30pro_openwrt) 和 [MU300](https://github.com/kanoqwq/mu300-linux)。归档通过离线完整性检查，实际音频功能需按目标固件验证。
