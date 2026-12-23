# 每日 AI 事件 · 2026-12-20

> 更新时间：2026-12-20 09:56（北京时间）｜收录范围：2026-12-19 ~ 2026-12-20｜摘要为自行整理，详情请以原文为准。

## 1. Anthropic 下一代 Opus 将拦截大模型预训练研究

Anthropic 联合创始人 Sam McCandlish 12 月 18 日宣布，自下一代 Opus 起，Claude 将拦截涉及大语言模型预训练数据、分词器、模型架构、优化器与缩放规律的研究请求，不分模型规模，被拦截的请求会回退到旧版 Claude。公司称目标是让公开模型在 AI 研发能力上不再大幅超过 Claude Opus 5.5，并承认自 Claude Fable 5.2 起已在训练侧放缓公开模型的这类能力增长，而内部研究模型不受此限。

**来源**：[The Loop](https://theloop.techdani.cc/posts/anthropic-blocks-claude-pretraining-research-opus-exempts-internal-december-18)

## 2. 世界人工智能合作组织在上海启动实体运行

世界人工智能合作组织（WAICO）理事会首次全体会议 12 月 19 日在上海召开，通过理事会议事规则、秘书处工作条例等文件，任命陈杰为首任秘书长、马朝旭为理事会主席，标志这一总部设在上海的政府间 AI 组织进入实体化运行。会议还讨论了 2027 年重点工作，但未公布秘书处编制、预算与详细工作计划，其实际影响仍待观察。

**来源**：[World Pulse Wire](https://worldpulsewire.com/2026/12/20/waico-begins-work-shanghai/)

## 3. 英伟达开源 Nemotron-Labs Cascade-3 编程智能体模型

英伟达发布开放权重模型 Nemotron-Labs Cascade-3，总参数约 300 亿、每 Token 激活约 30 亿，上下文约 100 万 Token，权重以 OpenMDW 1.1 许可放在 Hugging Face。英伟达称其用接近 100 万个软件工程、终端、前端、安全与 3D 创作环境做强化学习后训练，自报 Terminal Bench 2.1 得分 85.3、SWE Verified 75.7，尚无第三方复现。

**来源**：[NVIDIA Research](https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/)

## 4. 美国将 47 家实体列入出口管制清单，多涉 AI 芯片转运

美国商务部工业与安全局 12 月 18 日生效的最终规则把 12 个国家和地区的 47 家实体加入实体清单，其中多数被指涉及先进 AI 芯片与服务器转运或远程算力供给风险，包括 Megaspeed、Novagate Cloud 等关联企业。被列实体获取受美国出口管制条例管辖的物项均需许可证，且申请按推定拒绝审查，规则定于 12 月 22 日在《联邦公报》正式刊登。

**来源**：[GSM Global News](https://gsmglobalnews.com/article/d20261218-bis47list1.html)

## 5. OpenAI 称模型 28 小时为 Etched 芯片写出近上限推理内核

OpenAI 12 月 18 日称，在仅提供 Etched 芯片架构与编程模型文档、且该平台不在训练数据中的情况下，其模型从零写出 Kimi-K3 Gated MLA 内核，28 小时内优化到理论性能上限（roofline）的 97%，输出与参考实现的余弦相似度高于 0.999。OpenAI 还报告 DeepSeek-V3.1 在 Etched 硬件上的解码速度提升 27% 至 116%，但未公布绝对吞吐、所用模型与人工介入程度，数字为厂商自报。

**来源**：[OpenAI](https://openai.com/index/faster-inference-with-etched/)
