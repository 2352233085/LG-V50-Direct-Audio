<img width="240" height="240" alt="2330856E21C9CF593DC5F415DDC8A42534B06A" src="https://github.com/user-attachments/assets/6b1512f6-3dfe-4b2e-a453-09000ad521a1" />

肥美的模块

# LG-V50-Direct-Audio
LG V50 系统级音频优化与原生采样率研究｜System-level audio optimization, native sample rate routing, Qualcomm Audio HAL patching and ESS Quad DAC research for LG V50.
LG V50 Direct Audio Lab

LG V50 底层音频架构研究与优化项目

System-level Audio Architecture Research and Optimization for LG V50

项目介绍 | Introduction

本项目旨在深入研究 LG V50 的底层音频架构，通过逆向分析与修改 Qualcomm Audio HAL、Audio Policy 及相关音频配置，探索原生采样率输出、减少不必要的采样率转换，以及优化 ESS Quad DAC 的数字音频传输路径。

This project focuses on the low-level audio architecture of the LG V50. Through reverse engineering and modification of Qualcomm Audio HAL, Audio Policy and related configurations, it explores native sample rate output, reduction of unnecessary sample rate conversion, and optimization of the digital audio path to the ESS Quad DAC.

本项目不针对特定耳机进行调音，而是致力于改善音频系统本身的工作方式。

Rather than tuning for specific headphones, this project focuses on improving the underlying audio system itself.

主要特性 | Features

- 原生 44.1 kHz 音频路径研究 / Native 44.1 kHz audio routing research
- Qualcomm Audio HAL 底层修改 / Low-level Qualcomm Audio HAL patching
- Audio Policy 音频策略优化 / Audio Policy optimization
- 动态采样率切换 / Dynamic sample rate switching
- ESS ES9218P Quad DAC 音频路径研究 / ESS ES9218P Quad DAC research
- 减少不必要的 SRC / Reduction of unnecessary sample rate conversion
- Magisk 无系统分区修改方案 / Magisk systemless implementation
- 原厂音频路径恢复机制 / Stock audio restoration mechanism

实测平台 | Tested Platform

- Device：LG V50 LM-V500
- Codename：flashlmdd
- SoC：Qualcomm Snapdragon 855
- DAC：ESS ES9218P
- OS：Android 12 / SDK 31

已验证结果 | Verified Results

在 v1.2 D 方案中，LG 原厂音乐播放器已完成连续动态采样率切换测试：

44.1 → 48 → 96 → 44.1 kHz

ESS 驱动记录显示四次均接收到 24-bit 音频数据。

The LG stock music player successfully completed consecutive sample rate switching tests under the v1.2 D configuration.

The ESS driver reported 24-bit audio input during all four stages.

目前尚未完全验证 DSP 内部是否存在额外的重采样，因此不宣称已经实现完整的 Bit-perfect 输出。

Complete bit-perfect playback has not yet been established, as additional internal DSP resampling has not been fully ruled out.

未来研究方向 | Roadmap

- Android AudioFlinger 音频路径
- Qualcomm DSP 与 SRC 机制
- 内核音频时钟 / Kernel audio clock
- 物理 I²S 总线 / Physical I²S bus
- ESS DAC 数字滤波器 / ESS digital filters
- CPU 调度与系统干扰 / CPU scheduling and system interference
- 更完善的系统级原生音频输出 / Improved system-wide native audio output

下载 | Download

请前往本仓库的 Releases 页面获取最新公开版本、构建工具及技术文档。

Please visit the Releases section of this repository for the latest public version, build tools and technical documentation.

风险声明 | Disclaimer

本项目仍处于实验性开发阶段。安装前请备份数据，并确认设备型号、固件版本及恢复方式。其他机型和固件版本尚未得到完整验证。

v1.3 的启动机制已完成离线测试，但仍需要进一步实机验证。

This project is experimental. Back up your data and verify device compatibility, firmware version and recovery procedures before installation.

The v1.3 startup mechanism has undergone offline testing but requires further real-device validation.

关于项目 | About

本项目由 LG V50 用户发起，结合 AI 辅助逆向工程、底层音频架构分析与真实设备测试进行持续开发。

Initiated by an LG V50 user and developed through AI-assisted reverse engineering, low-level audio architecture analysis and real-device testing.

欢迎全球 Android 开发者、LG 用户及音频爱好者参与研究、测试和讨论。

Android developers, LG users and audio enthusiasts worldwide are welcome to contribute, test and discuss.

Audio research, not just sound tuning.

研究音频架构，而不仅仅是调音。
