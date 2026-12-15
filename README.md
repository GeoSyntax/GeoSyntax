### Hi，我是郭浩宇（GeoSyntax）

一边折腾 **AI 网关与模型中转**，一边拿 AI 当杠杆，把冒出来的各种点子做成真能跑的工具。

比起纯写业务 CRUD，我更着迷于“把黑盒拆开看看里面到底怎么转的”——无论是推理集群的显存与排队超时、中转上游的掺水门道，还是让 AI 直接接管桌面控件干活。

---

#### 🔀 在 AI 网关与中转里的折腾

对「一条请求发出去之后到底经历了什么」有重度好奇，企业自部署网关和商业模型中转平台都深度趟过水：

- **推理路由与稳定性**：做过自部署模型网关的实例感知路由、KV Cache 亲和调度、槽位准入控速与放行后排队超时治理，也折腾过昼夜潮汐错峰与冷启动防雪崩。
- **中转网关与协议实验**：实战过大小模型意图混流、长上下文缓存保活、跨境低延迟加速与号池治理，也折腾过不少非标 / 多模态协议转 OpenAI 标准接口的代理实验。
- **模型质检与反掺水对抗**：出于“别糊弄我”的执念，研究过模型指纹、伪流式与意图劫持，写过全动态随机熵探针和加密探测去揪出偷偷降档掺水的上游渠道。

---

#### 🧪 用 AI 造过的一些好玩东西

遇到痛点或者突然冒出点子，就喜欢直接拿 AI 搭一版能跑的出来玩：

- **[dsh-plugin-time-machine](https://github.com/GeoSyntax/dsh-plugin-time-machine)** — 给 Agent 会话和工作区做的「时光机」插件：支持 checkpoint、安全回滚、DAG 分叉探索与失败反思。
- **[linuxdo-bot](https://github.com/GeoSyntax/linuxdo-bot)** — Linux.do 关键词监控 Telegram 机器人 + 本地 RAG 检索，自动盯帖查资料。
- **[xiaozhaogw](https://github.com/GeoSyntax/xiaozhaogw)** — 懒得天天刷招聘官网，顺手搭的 9 家大厂校招岗位自动监控看板 + Actions 定时推送。
- **[bilibili-auto-subtitle](https://github.com/GeoSyntax/bilibili-auto-subtitle)** / **[threejs-scene-editor](https://github.com/GeoSyntax/threejs-scene-editor)** — 看视频时做的 B 站 AI 字幕自动开启脚本，以及玩 3D 时顺手撸的浏览器端场景编辑器。
- **Coop 桌面协同智能体（自用折腾中）** — 不走高成本截屏识图，直接递归解析桌面控件树做紧凑语义快照 + UI 状态哈希复用，让 AI 跨工作台自主协同操作。

---

#### 📮 聊聊

如果你也在做 **AI 网关 / 推理基础设施 / Agent 工具**，或者有好玩的想法想一起折腾，欢迎随时找我聊：

- Email：`haoyug313@gmail.com`
