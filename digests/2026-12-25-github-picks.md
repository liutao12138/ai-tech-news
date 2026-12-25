# GitHub 有趣项目精选（2026-12-25）

> 近两个月创建、星数飙升的新仓库 + 有梗项目，共 8 条。数据取自 GitHub Search API（2026-12-25 查询）。

## 1. freefall — 语音+屏幕 Agent，开源 Skydive 替代

- **是什么**：macOS 上的语音+屏幕智能体，"说话即点击"，兼容任意模型，自称 OpenAI Skydive 的头号开源替代。
- **为什么有趣**：创建仅 10 天即 4.3 万星，是本月增速最快的项目；把"语音指挥 + 屏幕操作"做成了本地可用的开源形态。
- 链接：https://github.com/walidboulanouar/freefall （Python，43k★）

## 2. sculta — 给 AI agent 的纯 Rust 3D 建模引擎

- **是什么**：1.2 MB 的纯 Rust 无头 3D 建模引擎，替代 headless Blender：声明式管道语言、严格流形 CSG 布尔、内置零 GPU studio 渲染器、4 工具 MCP server。
- **为什么有趣**：实测对比 Blender 快约 80 倍、token 省 3.5 倍、体积小 130 倍以上；报错自带"did you mean"和合法操作列表，对 agent 极友好。本机实测生成法兰与带螺纹螺栓均在 100ms 内完成。
- 链接：https://github.com/wrong-nebula/sculta （Rust，38k★）

## 3. mitnc — "MIT + NO CLAUDE" 许可证

- **是什么**：MIT 风格的宽松许可证，唯独对 Anthropic（PBC）例外。
- **为什么有趣**：2.4 万星的抗议式开源声明，许可证本身成了话题；"对所有人宽松、对某家公司除外"的写法引发大量模仿与讨论。
- 链接：https://github.com/the-shop/mitnc （24k★）

## 4. iDroid — 在 Android 上原生运行 iOS 应用

- **是什么**：在普通 Android app 里原生运行未修改的 iOS 应用，还支持 iPadOS/macOS/watchOS/tvOS，无 root、无模拟器。
- **为什么有趣**：tiann（VirtualXposed 作者）出品，跨系统原生运行是逆向/兼容层的硬核路线，2.1 万星。
- 链接：https://github.com/tiann/iDroid （C++，21k★）

## 5. Arke — 永远不让你等的 Windows 文件管理器

- **是什么**：Rust + GPUI 编写的 Windows 文件Explorer替代品，主打极速响应。
- **为什么有趣**：2.7 万星；"快"作为唯一卖点做到极致，是 Rust GUI 生态（GPUI）少数出圈作品。
- 链接：https://github.com/Koimsurai/Arke （Rust，27k★）

## 6. phonebox — 旧安卓手机变桌面触控副屏

- **是什么**：把旧 Android 手机变成 Windows/Linux/macOS 的桌面面板与触控控制器，160+ 小组件、35 模板，USB 或 Wi-Fi 连接，无 root/账号/云。
- **为什么有趣**：旧硬件再利用 + 本地化（不依赖云）双卖点，1.9 万星；适合做 PC 状态监控和 AI 编码配额面板。
- 链接：https://github.com/ersinkoc/phonebox （JavaScript，19k★）

## 7. rust-anything — 把任意应用逐块重写成 Rust

- **是什么**：将现有应用"piece by piece"重写为 Rust，每一步都与原版对拍验证，支持 TS/JS/Python/Go/Ruby/Java/C/PHP/C#/Kotlin/PowerShell/Swift。
- **为什么有趣**：1.8 万星；"重写 + 等价性校验"解决了 Rust 迁移最大的信任问题，是"Rust 重写一切"趋势的方法论代表。
- 链接：https://github.com/erkamyaman/rust-anything （Rust，18k★）

## 8. microsoft/FreeHand — 只留一个 bash 工具的 agent harness

- **是什么**：微软实验：预置工作流帮弱模型却拖慢前沿模型，于是只保留一个 bash 工具、约 200 词 prompt、模型自管上下文，配上下文/成本/时间计量。
- **为什么有趣**：1.4 万星；对"agent 框架该做多少"给出了反直觉答案——把自由度全还给模型。
- 链接：https://github.com/microsoft/FreeHand （Python，14k★）

## 筛选标准

- 创建时间在近两个月内（或本周持续高热），星数 ≥ 1.4 万；
- 描述独特或有梗（许可证抗议、跨系统原生运行、旧硬件利用等），排除纯 awesome-list；
- 语言/赛道覆盖 Rust 重写、AI agent 工具、系统工具三类当期热点。