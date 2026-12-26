# 蜂窝 SIP 网关音频模块

这里提供 [OpenWrt 蜂窝 SIP 网关](https://github.com/kanoqwq/mifi-sip-openwrt) 的 ARM64 音频模块归档。每套模块对应特定内核构建。归档内的 `BUILD.json` 记录依赖、加载顺序及文件校验值。

## 下载

- [Pro · 6.12.94-u30pro-p1 · 11 个模块](https://github.com/kanoqwq/mifi-sip-audio-assets/releases/download/audio-r26/pro-audio-module-candidate-aarch64.tar.gz)
- [MU300 · 7.2.8 · 29 个模块](https://github.com/kanoqwq/mifi-sip-audio-assets/releases/download/audio-r26/mu300-audio-module-candidate-aarch64.tar.gz)

归档包含模块和许可文本。MU300 归档同时包含已导入的驱动源码和来源记录。插件侧构建入口位于 [SIP 网关源码仓库](https://github.com/kanoqwq/mifi-sip-openwrt)，对应固件项目为 [Pro](https://github.com/kanoqwq/u30pro_openwrt) 和 [MU300](https://github.com/kanoqwq/mu300-linux)。归档通过离线完整性检查，实际音频功能需按目标固件验证。
