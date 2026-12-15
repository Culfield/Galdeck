<div align="center">
  <img src="docs/galdeck-logo.svg" width="96" height="96" alt="Galdeck Logo" />
  <h1>Galdeck</h1>
  <p><strong>Every story, in your hands.</strong></p>
  <p>让每一个故事，触手可及。</p>
  <p>为视觉小说而生的现代 Android 游戏播放器。</p>
  <p>
    <img src="https://img.shields.io/badge/Android-9%2B-34A853?style=flat-square" alt="Android 9+" />
    <img src="https://img.shields.io/badge/ABI-arm64--v8a-555555?style=flat-square" alt="ARM64" />
    <img src="https://img.shields.io/badge/Engine-KRKR%20%2F%20SDL3-FF335A?style=flat-square" alt="KRKR / SDL3" />
    <img src="https://img.shields.io/badge/Status-Development%20Preview-FF335A?style=flat-square" alt="Development Preview" />
  </p>
  <p><a href="#下载与安装">下载与安装</a> · <a href="#功能特性">功能特性</a> · <a href="#开发路线">开发路线</a> · <a href="#问题反馈">问题反馈</a></p>
</div>

---

## 关于 Galdeck

Galdeck 是一款面向 Android 平台的 Galgame / 视觉小说播放器，提供本地游戏管理、游戏引擎运行与移动端交互适配等功能。

我们希望让视觉小说的移动端体验更加自然：无需在多个播放器之间频繁切换，也不必为了阅读一部作品而反复进行繁琐的配置。Galdeck 采用独立的应用层与游戏引擎适配架构，以现代化界面统一管理和启动本地作品，并为未来的多引擎支持预留空间。

项目目前以吉里吉里（KiriKiri / KRKR）为核心开发方向，基于 SDL3 的 KRKR 内核已完成初步开发与完善，正在逐步进入实际游戏兼容性验证、稳定性修复和功能细化阶段。

**先保证游戏能够正常游玩，再追求更好的性能与体验。**

## 界面预览

<div align="center">
  <img src="docs/home.png" width="22%" alt="Galdeck 首页" />
  <img src="docs/library.png" width="22%" alt="游戏库" />
  <img src="docs/engineOptions.png" width="22%" alt="KRKR 运行设置" />
  <img src="docs/night.png" width="22%" alt="深色模式" />
</div>

<p align="center"><sub>历史开发版本的实际界面预览，具体功能与界面以安装版本为准。</sub></p>

## 功能特性

- **统一游戏库**：扫描、识别及导入本地游戏，集中管理作品与独立运行配置。
- **原生 KRKR 运行内核**：通过 Android NDK、SDL3 与 TJS2 运行吉里吉里游戏，并持续完善脚本和插件兼容性。
- **移动端操作**：触屏鼠标模拟、右键与快捷键适配、游戏内侧栏和部分实体输入设备支持。
- **灵活运行设置**：按作品配置脚本编码、帧率上限、渲染线程及缓存策略；提供游戏内音量、亮度等控制。
- **存档与还原点**：尊重游戏原生存读档机制，为部分 KRKR 游戏提供 `savedata` 目录还原点功能。
- **现代化界面**：基于 Flutter 与 Material 3，支持浅色及深色主题。
- **本地运行与诊断**：不依赖云端游戏运行服务；提供本地启动诊断及可手动分享的错误摘要。

## 引擎支持

| 引擎 / 类型 | 当前状态 | 说明 |
| --- | --- | --- |
| KiriKiri / KRKR | 初步完善 · 兼容性验证中 | 当前主要开发方向，已建立原生运行、资源读取、脚本、插件及移动端适配体系 |
| HTML / Web | 基础支持 | 可尝试运行受支持的本地网页作品 |
| ONS Lite | 有限支持 | 仅支持部分 UTF-8 纯文字脚本，不等同于完整 ONScripter |
| ONScripter（完整封包） | 识别 / 待开发 | 暂不提供完整运行支持 |
| Ren’Py | 识别 / 待开发 | 暂不提供运行支持 |
| Artemis | 识别 / 待开发 | 暂不提供运行支持 |

### KRKR 开发进展

当前已建立或补充以下功能模块：

- XP3 资源读取、标准与非标准游戏入口识别、TJS2 脚本执行。
- Android 原生窗口、图层渲染、全屏及触控适配。
- 中文、日文等脚本编码处理（UTF-8、CP932、GBK / GB18030、Big5 等）。
- 游戏菜单桥接、部分转场效果及音视频播放适配。
- AlphaMovie 透明动画插件适配。
- 运行时设置、启动阶段追踪与存档还原点机制。
- 后续开发工作树继续扩展图层处理、脚本数据读取、系统接口与存档相关兼容能力。

> [!IMPORTANT]
> 内核初步开发完善不代表所有 KRKR 游戏均已兼容。不同作品使用的引擎版本、插件、脚本、资源格式与存档机制存在差异。开发中的接口不一定已经进入公开 APK；实际支持情况以对应版本及真机测试结果为准。

## 下载与安装

Galdeck 当前处于 **Development Preview（开发预览阶段）**。已知签名交付基线为 `0.0.13`；后续内核改进仍需以正式发布记录为准。

如本仓库已发布 APK，请在 GitHub 仓库右侧的 **Releases** 栏目选择最新的开发预览版本，下载 Android ARM64 安装包。详细版本变更与安装说明以对应 Release 为准。

| 项目 | 要求 |
| --- | --- |
| 操作系统 | Android 9（API 28）及以上 |
| CPU 架构 | ARM64（arm64-v8a） |
| 安装方式 | APK 手动安装 |
| 存储空间 | 应用安装空间及游戏资源所需空间；复制、解压和还原点会额外占用空间 |

首次安装时，如 Android 要求允许当前文件管理器安装未知来源应用，请确认 APK 来源可信后再授权。升级前备份游戏存档；只有包名及签名相容的安装包才能直接覆盖安装，不要为解决签名冲突而直接卸载旧版或清除应用数据。

## 快速开始

1. 准备自己合法取得的游戏文件，并解压到独立的作品目录，保留原始目录结构。
2. 打开 Galdeck，选择游戏总目录，或在游戏库中添加单个文件夹、导入受支持的 ZIP 压缩包。
3. 在游戏库中选择作品，根据提示启动 KRKR 引擎。常见入口包括 `startup.tjs` 和 `data.xp3`。
4. 若出现乱码或脚本读取错误，尝试在该作品的 KRKR 运行设置中调整脚本编码。
5. 优先使用游戏自带的存档、读档功能，并定期将重要存档另行备份。

**默认 KRKR 操作**

| 手势 | 功能 |
| --- | --- |
| 单指轻点 / 拖动 | 模拟鼠标左键 / 拖动 |
| 双指轻点 | 模拟鼠标右键 |
| 双指长按 | 模拟 Ctrl；是否快进由游戏决定 |
| 三指轻点 / 左边缘右滑 / 系统返回键 | 打开 Galdeck 游戏侧栏 |

Galdeck 不包含商业游戏资源，不提供游戏下载、破解或授权绕过服务。仅运行可信来源的作品；游戏脚本可能访问应用已获授权的文件。当前无法直接执行任意 Windows DLL，游戏专用扩展可能需要单独适配。

## 开发路线

- [x] Android 应用主体、游戏库与基础导入流程
- [x] Flutter 界面、浅色与深色主题
- [x] KRKR SDL3 原生内核接入及初步功能完善
- [x] 基础触控适配、运行设置及诊断系统
- [ ] 扩大真实游戏测试范围，完善插件、脚本、图层和媒体兼容性
- [ ] 验证游戏存读档、后台恢复、长时间运行及异常退出等场景
- [ ] 建立可持续维护的游戏兼容性记录及回归测试体系
- [ ] 在兼容性稳定后优化启动速度、运行性能、内存及安装包体积
- [ ] 评估更多视觉小说引擎及进一步完善多内核架构

路线图表示项目方向，不构成发布日期或游戏兼容性的承诺。

## 技术架构与开发

Galdeck 由应用层、Android 平台适配层及游戏引擎层构成。

| 模块 | 技术 / 说明 |
| --- | --- |
| 应用界面与游戏库 | Flutter / Dart / Material 3 |
| Android 平台适配 | Java、Android SDK、Flutter MethodChannel、SAF |
| 原生游戏运行 | C/C++、Android NDK、SDL3、KRKR / TJS2 |
| 构建与依赖 | Gradle、CMake、Ninja、vcpkg |

项目源码目录（以已知工程结构为准）：

```text
Galdeck/
├── lib/              # Flutter 界面与应用逻辑
├── android/          # Android 宿主、文件访问及启动桥接
├── ports/krkr/       # KRKR 移植脚本、补丁与测试
├── test/             # 应用测试
└── docs/             # 开发文档、验证记录及第三方声明
```

如当前仓库包含完整构建所需的应用源码与引擎适配文件，可参考 [KRKR 移植与构建文档](ports/krkr/README.md) 准备环境，使用独立的上游检出目录构建。历史基线使用 Flutter 3.35.7、Android SDK 35、NDK 28.0.13004108、CMake 3.31.1；实际版本以当前分支的构建配置为准。

验证与开发记录见 [CHECKS](docs/CHECKS.md) 和 [NEXT](docs/NEXT.md)（随源码提供时）。请区分源码实现、编译通过、自检通过与真机游戏验证，不以编译成功代替可玩性结论。

## 问题反馈

欢迎通过 GitHub Issues 提交可复现的问题、兼容性报告与功能建议。反馈运行问题时，建议提供以下信息：

- Galdeck 版本、Android 版本、设备型号。
- 游戏名称、版本及已知引擎类型（无需上传游戏资源）。
- 游戏导入方式、相关运行设置、复现步骤。
- 实际表现、预期表现，以及错误截图或启动诊断摘要。

KRKR 启动错误可从「设置 → 反馈 → KRKR 启动诊断」复制摘要。再次启动游戏可能覆盖上一次诊断，请先保存。分享日志前，请移除私人路径、账号、存档及其他敏感数据。

## 致谢与许可

Galdeck 的开发离不开已有的视觉小说引擎生态及开源基础设施，感谢以下项目与其贡献者：

- [KrKr2](https://github.com/2468785842/krkr2) — 当前 KRKR 移植基础。
- [KiriKiri Z](https://github.com/krkrz/krkrz) — 吉里吉里引擎生态与技术参考。
- [SDL](https://github.com/libsdl-org/SDL) — 跨平台多媒体与输入支持。
- [AlphaMovie](https://github.com/wamsoft/AlphaMovie) — 透明动画适配参考与代码基础。
- [Flutter](https://github.com/flutter/flutter) — 应用界面框架。
- [vcpkg](https://github.com/microsoft/vcpkg) — 原生依赖管理。

第三方组件遵循各自的许可证，详细声明以源码中的 `docs/NOTICES.txt`、`docs/KRKR-NOTICES.txt` 和应用内开源许可页为准。Galdeck 自有代码的许可及发布授权以项目方正式公布的条款为准；在明确授权之前，请勿将源码可见等同于已获得开源再分发许可。

Galdeck 为独立开发项目，与上述项目及商业游戏开发商不存在未经声明的官方隶属关系。

---

<div align="center">
  <strong>Galdeck</strong><br />
  <sub>Built for the stories you love.</sub>
</div>
