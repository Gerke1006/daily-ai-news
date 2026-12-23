# 每日 AI 事件 · 2026-12-23

> 更新时间：2026-12-23 09:57（北京时间）｜收录范围：2026-12-21 ~ 2026-12-23｜摘要为自行整理，详情请以原文为准。

## 1. Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6，价格不变、免费版默认换新

Anthropic 12 月 21 日推出 Claude Opus 5.6 和 Sonnet 5.6，两款模型每 Token 价格与上一代持平，Sonnet 5.6 成为免费方案的默认模型，并同步上线可按指令生成、修改 3D 模型的 Claude 3D Builds。官方称 Opus 5.6 在编程、视觉与空间理解上明显强于 Opus 5.5，Artificial Analysis 智能指数 v5.1 得 65 分居首；同时两款模型对生物、网络安全、密码学及大模型预训练研究等高风险请求加了更强的拦截与转交旧模型的防护，Anthropic 承认初期会偏严、可能误伤正常工作。

**来源**：[Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)

## 2. OpenAI 启动 Voyager 计划，首个模型 GPT-Ada 只向精选伙伴开放

OpenAI 12 月 21 日宣布 Voyager 计划，把尚未公开发布的前沿能力先交给一小批企业与研究机构，首个可用模型是 GPT-Ada，普通 ChatGPT 用户暂时用不到。官方举例称，Voyager 模型曾按书面规格从零设计出能在模拟器里启动 Linux 的 RISC-V 核心，GPT-Ada 智能体还让 Codex 中 GPT-6.3 Astra 的吞吐提升逾 30%，并参与了机器人控制与两周做两款游戏等测试；这些均为 OpenAI 与合作方的早期自测结果。

**来源**：[OpenAI](https://community.openai.com/t/introducing-openai-voyager-and-gpt-ada/1444596)

## 3. OpenAI 发布 GPT-6.2 Cyber，仅供审核通过的 Daybreak Red 防御方

OpenAI 同日推出网络安全专用模型 GPT-6.2 Cyber，只向部分 Daybreak Red 客户开放（含经 Amazon Bedrock），主打找漏洞、写利用、打补丁并反过来红队检验自己的补丁。官方数据称，它在 ExploitBench Plus 上 82.7% 的案例实现了任意代码执行，高于 Gemini Titanium 的 63.5% 与 Mythos 5.2 的 36.5%，输出 Token 还比前者少 5 倍以上；它也能在没有源码时分析编译好的软件与固件、直接给二进制打补丁，甚至自建模拟器验证修复。

**来源**：[OpenAI](https://openai.com/index/introducing-gpt-6-2-cyber/?ref=testingcatalog.com)

## 4. 月之暗面发布首个 Flash 模型 Kimi K3.2 Flash，百万上下文、输入 2 元/百万 Token

月之暗面 12 月 22 日推出 Kimi 家族首个 Flash 模型 K3.2 Flash，拥有 100 万 Token 上下文、原生支持图片与视频输入，定位速度与成本优先的高频日常任务。API 定价为每百万 Token 输入 2 元、输出 8 元、缓存命中输入 0.04 元，产品端先在 Kimi Work、Kimi Code、Kimi.com 与 Kimi App 上线，API 与模型权重未来几周才开放；它已针对华为昇腾 950DT、平头哥真武 890 等国产芯片做优化，官方也坦承其在更难任务上仍不及 K3.1 Pro，且有过度解释、过度思考等局限。

**来源**：[IT之家](https://www.ithome.com/1/045/486.htm)

## 5. 美国众议院 331 比 0 通过 AI 芯片出口管制法案，送交总统签署

美国众议院 12 月 21 日以 331 比 0 通过 98 页的出口管制法案，此前参议院已在周末一致同意通过，法案现送交总统特朗普签署，尚未成为法律。法案要求出口芯片带位置验证等防转运机制、提高违规处罚并延长追诉期，还要求政府批准向中国出售特定芯片时通知国会，并禁止向中国出售英伟达更先进的 Blackwell 芯片。

**来源**：[美联社（WVLT 转载）](https://www.wvlt.tv/2026/12/22/house-passes-bill-tighten-ai-export-controls-aftermath-nvidia-hearings/)
