---
title: "给 L4 管线打地基：热插槽 + CUA/EgoLite"
published: 2026-12-11
draft: false
pinned: false
image: "./2026-12-11-l4-pipeline-infra-hot-slots-cua-egolite/cover.png"
description: "想让多 Agent L4 管线真正跑顺，脚下必须先有两块硬地基：用 iOS 热插槽把 350+ Pods 批次编译从 39 分钟压到 8 分钟，用 CUA + EgoLite 实现 0 抢焦点后台操控与 1.68 秒全字段零截断读单。"
tags: ["AI", "全栈工程", "L4", "iOS", "CUA", "EgoLite", "Loop Engineering"]
category: AI
author: JerryLiu
---

> 本文整理自 2026 年 12 月全栈工程 L4 管线基建实践。文中涉及的内部工程名、分支名、工单编号、工具链配置及截图均已做脱敏和抽象处理，核心数据与实测方法保持原貌。

## 1. 先铺地基：L4 管线跑不动，卡的不是模型，是脚下

在推进全栈工程 L4 管线落地的过程中，有两件偏物理基建的事必须先单拎出来讲清楚——因为之前踩坑发现，**很多时候 L4 管线跑不通，真不是模型写不出代码，而是底下的工具底座拖垮了整个节奏：**

1. **一并发就等 20 分钟编译**：3 个 Agent 同时开 `git worktree` 修 Bug，每次冷编译 350+ Pods 工程直接把 16 GiB 内存的老 Mac 干死；
2. **一操作桌面和内网就抢焦点、截断页面**：模型改完代码要自己去点 `Device Hub` 看折叠态、翻 Jira 工单或对 Figma，要么把你当前鼠标和浏览器标签页直接覆盖，要么在长页面里截断丢失关键信息。

这两块底座——**`ios-fast-build-gate` 热插槽（含 `IOSSlotBar`）** 和 **`CUA + EgoLite` 双引擎**——已经稳定扛过几轮真实 L4 跑批，平时写需求也顺手。这篇文章把这两块底座的踩坑与实测一并整理出来。

---

## 2. 地基一：热插槽——终结 20 分钟 iOS 冷编译

### 2.1 为什么多 Agent 一并发，iOS 编译就卡死在 20 分钟？

大型模块化 iOS 工程（如小蜜蜂主工程，挂载 350+ 个 Pods 子工程、240+ 个 podspec 和数千个本地 Pod 文件），每次 `git worktree add` 新建目录，都会踩中三个把 Xcode 缓存彻底打穿的坑：

1. **CocoaPods 随机 GUID**：`Podfile` 开启了 `:deterministic_uuids => false`，在新目录重跑 `pod install` 会给所有 `.xcodeproj` 重新生成随机 UUID，Xcode 直接判定构建图全变，触发全量重编（顺带每次都要等 `close_xcode` 30 秒倒计时）；
2. **`SRCROOT` 绝对路径漂移**：Clang 的 `.pcm`、`.hmap` 和调试符号表强依赖物理绝对路径，目录一换，原有 `DerivedData` 全部作废；
3. **无用索引与 M 系列静态库假报错**：默认 `xcodebuild` 边编边写 Index Store 并打包 `dsymutil`；而且部分闭源老 `.a` 库缺少模拟器 `arm64` slice，直接编模拟器经常会在最后一步 `ld` 假报错。

结果就是 AI 改 3 行代码只花了 20 秒，等一次冷编译却要 20 分钟。

### 2.2 破局原理：`ios-fast-build-gate` 四层加速

我们不再每次临时建冷目录，而是直接在 `~/.cache/ios-fast-gate/slots/` 养 1～3 个固定路径的“热卡槽”，谁用谁借、用完释放：

![iOS 热插槽四层加速架构图](./2026-12-11-l4-pipeline-infra-hot-slots-cua-egolite/hot-slot-architecture.png)

整套门禁纯用 Python 3 标准库写成，零第三方依赖，核心分四层：

- **L0 固定热槽池 + 双锁并发租约（`slot-prepare / renew / release`）**：槽位目录永久固定，切分支复用时保留 `Pods/` 和各自的 `DerivedData`，从根上保住 `SRCROOT` 和缓存命中率；选槽同时持有 `<slot>.lock` 与 `repo.lock` 两把 `fcntl.flock` 互斥锁防止并发踩踏，默认签发 4 小时持久租约；遇到未提交改动会报 `dirty_slot` 保护现场，不会误删代码。
- **L0.5 Pod 三维全量结构指纹“0 秒跳过”**：同时对 `Podfile / 依赖清单 / xcconfig`、所有本地 `*.podspec` 内容、以及本地开发 Pod 源码与资源（`.png/.ttf/.lottie/.xcstrings` 等）的相对路径树计算 SHA-256。**只改已有 `.m/.swift` 正文时 3.7 秒跳过 `pod install`**；一旦增删文件或改了 podspec 自动触发同步，并用内存 `RUBYOPT` 干掉 `close_xcode` 30 秒倒计时（同时已补齐对 `Podfile.lock`/`Manifest.lock` 漂移和 `Pods.xcodeproj` 缺失的前置强校验）。
- **编译参数瘦身 + 本地 Xcode CAS 内容寻址缓存**：开启 `COMPILATION_CACHE_ENABLE_CACHING=YES`、共享 `COMPILATION_CACHE_CAS_PATH`（配 `cache-gc --max-cas-gb 10` 自动回收）、关闭 `COMPILER_INDEX_STORE_ENABLE=NO` 并使用 `DEBUG_INFORMATION_FORMAT=dwarf`。
- **L1 局部快检 vs L2 整包收口**：`--level auto`（L1）按 `git diff` 只编改动的 `<PodName>` Scheme（10～35 秒给反馈，但不检查公开头文件破坏）；交付与批末必须走 `--level both`（L2）链接主工程（静态代码检查走 `generic/platform=iOS` 免签名避开老 `.a` 假报错，UI 验收再切 `--destination-mode simulator`）。

### 2.3 实测提效账单：从 39 分钟压到 8 分钟，但也先把坑摊开

我们在 M1 Pro（10 核、16 GiB）、Xcode 27.1 上，用 3 个业务 Pod、4 个文件的 6 次真实修改做了严格对照：

![iOS 热插槽实测提效账单对比图](./2026-12-11-l4-pipeline-infra-hot-slots-cua-egolite/benchmark-comparison.png)

这里面最值钱的结论有两条：

1. **千万别单改反复跑全套 L1+L2**：如果每改完一个文件就调一次 `both`（L1 后紧跟 L2），6 次修改累计耗时高达 **39 分 04 秒（2,344.2 秒）**，比原生每次直接热编整包的 **13 分 38 秒（818.1 秒）**还慢 186.5%，因为频繁切 Scheme 带来了大量额外链接规划开销。
2. **正解是 L4 管线的「批次收敛模式」**：批内每次修改只跑 **L1 局部 Pod 快检**（25～43 秒拿到报错），批末用临时 Git Tree 把多单合成一次，**整批只编 1 次 L2 整包**！按每 3 改合并 1 次 L2 回放同一组 6 次修改，总编译等待直接降到 **8 分 05 秒（485.4 秒）**——**比原生热整包省 40.7%，比每次默认门禁省 79.3%**。在 Jira 5 单盲测里，5 张工单整批仅编了 1 次完整 Simulator 包（195.5 秒），后面验收走 `simctl install` **4 秒免卸载覆盖秒装**（还保留登录态）。

三槽并发与其余分项实测同样经得起复算：
- **三槽并行 vs 单槽串行**：总墙钟从 **208.07 秒降到 136.63 秒（提速 1.52×，省 34.3%）**，三路 L1 墙钟从 **109.96 秒降到 32.09 秒**；不过首次冷建 3 个槽并预热共需约 **20 分 35 秒**（单槽 12 分 49 秒），约第 7 批开始摊平，所以热槽必须常驻复用。
- **单项收益**：跳过重复 `pod install` 从 **159.8 秒降到 3.7 秒（省 97.7%）**；热槽复用从 **56.8 秒降到 1.6 秒**；注入编译错误时 L1 在 **25.1 秒**即返回失败，比原生 **46.1 秒**早了 **21 秒**；Masonry 模块单开 Xcode CAS 从 **13.8 秒降到 9.6 秒（省 30.1%）**。

### 2.4 顺手做的原生卡槽监控面板：`IOSSlotBar`

热槽多起来之后，经常搞不清“1 号槽还是 2 号槽被哪个任务占着、还剩多久租约、现在卡在 `pod install` 还是 `xcodebuild`”。于是我们用原生 SwiftUI + AppKit 做了 macOS 菜单栏工具 **`IOSSlotBar`**（配套 `ios-slot-status --json` CLI）：

![IOSSlotBar 零副作用菜单栏监控原理图](./2026-12-11-l4-pipeline-infra-hot-slots-cua-egolite/ios-slot-bar-architecture.png)

核心靠四个模块做到零副作用实时监控：`LockAndProcess.swift` 用只读非阻塞 `flock(LOCK_SH | LOCK_NB)` 配合单次 `ps` 进程树探测，精确识别 5 种构建状态而不干扰任何正在编译的卡槽；`SlotScanner.swift` 扫描锁文件一致性与 `DerivedData` 体积区分四档热度；`LeaseAndGit.swift` 兼容 ISO8601 与 Unix epoch 双格式租约；`GateActions.swift` 支持在弹窗里直接一键预热或释放卡槽。

下面是 `IOSSlotBar` 离线渲染导出的真实界面效果（菜单栏动态三槽闪电图标、实时仪表盘、一键预热与多槽位设置面板）：

![IOSSlotBar 仪表盘与一键预热界面](./2026-12-11-l4-pipeline-infra-hot-slots-cua-egolite/ios-slot-bar-pair1.png)

![IOSSlotBar 菜单栏图标与设置面板](./2026-12-11-l4-pipeline-infra-hot-slots-cua-egolite/ios-slot-bar-pair2.png)

---

## 3. 地基二：CUA + EgoLite——不抢焦点的手，不截断页面的眼

### 3.1 为什么砍掉自研 Computer Use？

早先我们在全栈工程客户端里自研过一套双层 Computer Use（Swift AX + 虚拟光标 + Sandbox Chrome CDP），现实中很快踩出四个硬伤：近 50 个源码文件的双层维护税太重；面对 Device Hub、Qt/Electron 客户端泛化弱；接管日常 Chrome 会覆盖用户当前标签页，走 Sandbox 又丢公司 SSO，靠 AX 读 Jira 还会在 194 节点处把正文截断；且跟主流 Coding Agent / MCP 客户端生态割裂。

于是我们干脆把自研运行时彻底下线，拆成两条专业赛道：**原生桌面与模拟器交给 `CUA（cua-driver）`，企业内网与复杂网页交给 `EgoLite（ego-browser）`**。

![CUA + EgoLite 双引擎分工](./2026-12-11-l4-pipeline-infra-hot-slots-cua-egolite/dual-engine-architecture.png)

### 3.2 引擎一：CUA（`cua-driver`）——在后台无感点模拟器

实测 `cua-driver-rs 0.73.1` 最爽的点只有四个字：**不抢焦点**。你在前台写代码、回消息、看网页，`cua-driver` 在后台通过窗口绑定 AX 树、Snapshot Token、菜单直调和 `delivery_mode="background"` 坐标点击驱动 `Device Hub` 或桌面 App，你的真实鼠标和前台焦点窗口纹丝不动。

![CUA + EgoLite 实测成绩单](./2026-12-11-l4-pipeline-infra-hot-slots-cua-egolite/cua-benchmark-card.png)

实测四组关键指标：
- **Device Hub 折叠屏四态切换**：`get_window_state` 读 46 节点耗时 `0.335 s`，连续切换 `Closed → Book → Open → Rotate Right` 稳定在 **`0.80～0.95 s/步`**，点击模拟器页面内返回按钮 `1.577 s`，全程 `frontmost` 停留在原应用上（切完折叠动画建议留 2.5～3.5 s 等待稳定帧）；
- **Jira 5 单 L4 管线高压实测**：修前取证 + 独立审查 + 回修复验累计 **76 次后台交互，前台抢焦点次数严格为 `0`**；
- **桌面设计工具与常规软件泛化**：后台读 Figma Desktop 顶栏/侧栏 104 节点 `0.375 s`、无焦点切 Tab `1.586 s`；对网易云音乐和 QQ 音乐也能后台菜单直调播放与像素输入搜索（`0.289 s ~ 2.008 s`）。

以下是 `cua-driver` 在前台焦点完全不动的前提下，后台连续切换折叠屏四态、点击 `Rotate Right` 与模拟点击 App 内返回按钮的实录与稳定帧截图：

![Device Hub 折叠屏四态后台切换实录](./2026-12-11-l4-pipeline-infra-hot-slots-cua-egolite/tc01_devicehub_postures.gif)

| 后台无感点击 `Rotate Right` | 横屏稳定帧（`0.953 s`，未抢焦点） | 模拟器内点击 `"返回"` 联动响应（`1.577 s`） |
| :---: | :---: | :---: |
| ![后台无感点击 Device Hub Rotate 按钮特写](./2026-12-11-l4-pipeline-infra-hot-slots-cua-egolite/cua_background_pose_click.png) | ![Device Hub 横屏稳定帧](./2026-12-11-l4-pipeline-infra-hot-slots-cua-egolite/tc01_4_rotated_landscape.png) | ![Device Hub 应用内返回点击](./2026-12-11-l4-pipeline-infra-hot-slots-cua-egolite/tc01_6_inapp_back.png) |

### 3.3 引擎二：EgoLite（`ego-browser`）——自带 SSO 的多 Space 浏览器

碰到公司内网或者多标签并行页面，`cua-driver` 操 Chrome 就会露怯：拿真实企业内网 Jira 缺陷单做同 URL 实测，CUA 驱动 Chrome 耗时 `5.82 s`，覆盖了用户正在看的标签页，而且在第 194 个 AX 节点把 `"bug描述:"` 截断了。

换上 **`EgoLite`（`ego-browser`，Chromium 158）** 后：首次从 Chrome 导入一次公司 SSO Cookie 即可全内网免重登；每个任务隔离在独立的 **`Task Space`** 里跑（结束 `finish()` 自动清理，零打扰前台浏览器）；通过 Playwright 风格的 `page.evaluate()` 与 `page.screenshot()` 直接读 DOM，**`1.68 s`（含创建 Space 193 ms）100% 全字段零截断读完 Jira 全文**，遇到人机/扫码时还可 `handOff()` 交给人工点一下继续。

![CUA 驱动 Chrome vs EgoLite Task Space 读 Jira 实测对比](./2026-12-11-l4-pipeline-infra-hot-slots-cua-egolite/jira-chrome-vs-egolite.png)

为了让团队同学不用折腾路径与环境变量，我们顺手踩平了**多端 Coding Agent 的独立配置目录、MCP 接入以及 Skill 软链同步**，在 **全栈工程桌面端「工具」Tab** 里做成了启动自动预热 CUA + 一键安装 EgoLite & 6/6 全绿自检：

![全栈工程桌面端工具 Tab 一键安装与 6/6 全绿自检](./2026-12-11-l4-pipeline-infra-hot-slots-cua-egolite/workbench_tools_tab.png)

---

## 4. 两块地基怎么接进真实 L4 管线：Jira 批量修 Bug 与 Figma 走查

地基铺平后，看两个真正跑通的 L4 场景，就能直观感受到“编译 + 操控”合在一起后的威力。

### 场景一：Jira 批量修 Bug 闭环（读单 → 改码快检 → 整批一编 → 后台复验）

过去 AI 批量修 5 张 Jira 单，最容易在读单、编译、真机点开验证三个环节断档。接上两块地基后，整条链路是串着的：

1. **无干扰读单**：Agent 在后台通过 EgoLite 打开独立 `Task Space`，`1.68 s` 无截断读完 5 张工单的复现路径、截图与关联页面（完全不碰开发者前台正在用的 Chrome）；
2. **热插槽借槽与 L1 快检**：从热槽池借出常驻 `ios-slot`（跳过 350+ Pods 重装，每次 L1 局部 Pod 快检 **25～43 秒**出报错），等 5 张单都修改收敛后，整批用临时 Git Tree 合成只触发 **1 次 L2 完整模拟器构建（`195.5 s`）**；
3. **保登录态秒装 + CUA 76 次零抢焦点验证**：用 `simctl install` **4 秒免卸载覆盖安装**（原有账户登录态完整保留），再让 `cua-driver` 在后台对 `Device Hub` 发起 **76 次状态切换与页面点击** 拍齐修前/修后对比帧，开发者桌面焦点全程没被抢走哪怕一次。

下面就是这套底座在 iOS Jira 批量修复管线里直接交付的模拟器修前/修后复验对比（单批 5 单 `5/5` 治愈）：

![三张真实缺陷单的模拟器修前与修后对比](./2026-12-11-l4-pipeline-infra-hot-slots-cua-egolite/jira-3tickets-compare.jpg)

### 场景二：Figma 视觉走查与折叠屏四态验收

做完 UI 修复或视觉走查时，往往还要对齐设计稿、切折叠屏横竖态确认页面不遮挡、安全区不错位。这里两套工具同样各司其职：

- **设计侧**：`cua-driver` 可以在后台 `0.375 s` 读取 `Figma Desktop` 左侧页面树（104 个 AX 节点）、`1.586 s` 无焦点切换页面 Tab 截图确认语境，再配合 **Figma MCP** 精确拿图层尺寸与 Design Token；
- **端侧多态验证**：`cua-driver` 直接驱动 `Device Hub` 后台走完 `Closed → Book → Open → Rotate Right` 四态录屏与 2.5～3.5 秒稳定帧截屏，把「设计稿要点 → 折叠态实拍 → 修前修后对比」闭环收齐。

![Figma Desktop 后台读取与切 Tab 实测](./2026-12-11-l4-pipeline-infra-hot-slots-cua-egolite/tc02_figma_after_click.png)

![折叠屏三页横屏修前修后真实对比](./2026-12-11-l4-pipeline-infra-hot-slots-cua-egolite/duo-three-pages-comparison.jpg)

> 顺便一提：为了验证 `cua-driver` 对复杂非标准 Qt/Electron 客户端的通用性，我们也测过网易云音乐、QQ 音乐的后台菜单直调和坐标输入（`0.289 s ~ 2.008 s`）——遇到 AX 盲区（如 Qt `AXRow None`）时，用后台相对坐标照样能稳定点进输入与跳转，后面扩展到其他桌面 IDE/客户端也能直接复用。

---

## 5. 小结

很多时候 L4 管线跑不顺，不是模型不够聪明，而是脚下缺两块扎实的地基：**一块是让多 Agent 并发编译不再等 20 分钟的热插槽与卡槽面板，另一块是给它装上一双不抢焦点的手和一双不截断页面的眼（`cua-driver` + `ego-browser`）**。

把编译和操控这两块底座焊死之后，我们不仅日常单改反馈压进了 30 秒级，还在真实 Jira 5 单管线里跑出了 **整批只编 1 次模拟器、76 次后台交互 0 抢焦点、1.68 秒零截断读单** 的表现。
