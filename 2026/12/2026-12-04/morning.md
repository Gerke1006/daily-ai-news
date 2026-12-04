# 每日 AI 事件 · 2026-12-04

> 更新时间：2026-12-04 10:00（北京时间）｜收录范围：2026-12-03 ~ 2026-12-04｜摘要为自行整理，详情请以原文为准。

## 1. NSA 敦促立即转向后量子密码，八大科技公司联合支持

美国国家安全局 12 月 2 日敦促国家安全系统立即加速向后量子密码迁移，称前沿 AI 公司向政府披露的新发现可能影响部分现行密码系统的安全性；亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 与甲骨文同日发表联合声明，支持采用 NIST 后量子标准并尽快迁移。NSA 与 CISA、白宫国家网络主任办公室的联合声明评估称，目前尚无直接、广泛的威胁，但基础设施升级刻不容缓；Cloudflare 还把全网后量子化的目标提前到 2027 年。

**来源**：[The Hacker News](https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html)

## 2. OpenAI 常驻助手 Dots 向全球 Plus 用户开放

OpenAI 12 月 2 日宣布，常驻型 AI 助手 Dots 向全球 ChatGPT Plus 用户开放，月费 20 美元的 Plus 套餐无需额外付费即可使用，此前仅限 100 美元的 Pro 及企业用户；同时覆盖欧洲经济区、英国与瑞士。Dots 可在独立云端持续执行长期任务，如代订餐厅、监控房源等，并新增密码管理器登录与美国区 ChatGPT Wallet 结账功能。Plus 的接入将分批推送，并非所有账号能立刻看到入口。

**来源**：[9to5Mac](https://9to5mac.com/2026/12/02/openai-just-made-chatgpt-dots-way-more-affordable-while-vastly-expanding-availability/)

## 3. MiniMax 发布 M4：2.74T 参数 MoE，面向国产芯片优化

上海 MiniMax 12 月 3 日发布旗舰模型 M4，总参数 2.74 万亿、每 token 激活 660 亿，原生多模态，支持 100 万 token 上下文，专为包括华为昇腾 950DT 在内的非英伟达芯片优化。公司称通过稀疏注意力 MSA2 与 SSD 卸载 KV 缓存技术，单芯片推理速度达每秒 1589 token，并宣称在 30 项评测中的 27 项上取得开源权重最佳成绩。模型已上线 API，权重将在完成安全评估后的数周内开源。

**来源**：[AI Weekly](https://aiweekly.co/alerts/minimax-unveils-274t-m4-model-built-for-huawei-ascend-chips)

## 4. Jeff Dean 的 Discovery Loop 完成 12 亿美元种子轮

前谷歌首席科学家 Jeff Dean 12 月 2 日宣布，其 8 月创立的 AI 研究公司 Discovery Loop 已完成 12 亿美元超额认购种子轮，由 Radical Ventures 与 Khosla Ventures 领投，Alphabet、Lightspeed 等参投，创下史上最大种子轮之一。公司目标是让 AI 智能体自动完成"提出假设—做实验—分析结果"的科研循环，首个方向是机器学习研究本身。团队目前 43 人，公司称内部已运行超过 5000 个自动化改进循环。

**来源**：[Discovery Loop](https://www.discoveryloop.com/blog/our-seed-round/)

## 5. 欧洲 OpenEuroLLM 发布首个完全开源模型 Prelude 9B

欧洲 OpenEuroLLM 联盟 12 月 3 日发布首个官方模型 Prelude 9B，90 亿参数的稠密基座模型，训练数据约 10 万亿 token，覆盖 35 种语言，在 CINECA 的 Leonardo 超算上以 1024 块 GPU 完成训练。权重、训练数据、代码、检查点与训练日志全部以 Apache 2.0 协议公开，是今年开放程度最高的模型发布之一。需要注意的是，这是一个未经指令微调的原始基座模型，不适合直接作为聊天机器人部署。

**来源**：[Paktechstan](https://paktechstan.com/article/europe-s-openeurollm-releases-prelude-9b-its-first-fully-open-ai-model)
