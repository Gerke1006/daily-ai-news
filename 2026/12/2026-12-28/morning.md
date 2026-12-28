# 每日 AI 事件 · 2026-12-28

> 更新时间：2026-12-28 10:01（北京时间）｜收录范围：2026-12-27 ~ 2026-12-28｜摘要为自行整理，详情请以原文为准。

## 1. Google DeepMind 为 Gemini 加上密码分析护栏

Google DeepMind 12 月 27 日宣布，已开始为最新 Gemini 模型 Carbon 与 Neon 部署专用密码分析护栏，阻止模型被用于破解广泛使用的加密方案、削弱密码学困难假设，或以影响密码学的方式缩小计算复杂度类之间的差距。Google 还将更新生成式 AI 禁用政策，更明确地禁止用其模型降低主流密码体系的安全性；防御性安全、后量子迁移、教材学习与证明核查仍被列为允许用途。

**来源**：[The Threshold](https://thethreshold.media/blog/gemini-cryptanalysis-safeguards-carbon-neon-2026)

## 2. 特朗普称不签署 AI 芯片出口管制法案，但也不会否决

特朗普 12 月 27 日表示，他不会签署《2026 年出口管制现代化法案》，但会让其在没有他签名的情况下成为法律；该法案此前在众议院以 331 比 0 通过、参议院也一致通过。法案要求出口芯片具备位置验证等防转运措施、提高违规处罚，并禁止向中国出售英伟达更先进的 Blackwell 芯片；特朗普称法案会损害美中关系，但明确表示不会否决。

**来源**：[Arageek](https://www.arageek.com/en/trump-refuses-to-sign-ai-chip-export-bill-but-will-let-it-become-law)

## 3. SK 海力士提前量产 8 层 32GB HBM4E

SK 海力士 12 月 27 日宣布完成新一代 AI 高带宽内存 HBM4E 的开发并开始量产，首个量产版本为 8 层堆叠、32GB 容量。该产品由八颗 32Gb DRAM 芯片堆叠而成，公司称每引脚速度超过 16Gbps、能效较 HBM4 提升 20% 以上；提前量产旨在向全球客户供应可用于认证的量产级产品，但公司尚未公布具体客户与出货日期。

**来源**：[Dealroom](https://dealroom.co/news/184997-sk-hynix-starts-early-mass-production-of-8-layer-hbm4e-ai-memory/)

## 4. AI 债务保险成本升至纪录水平

《金融时报》12 月 27 日报道，为 AI 基础设施建设大量举债的企业，其债务违约保险成本已升至纪录水平，甲骨文五年期信用违约互换本月一度超过 420 个基点，SpaceX 也超过 300 个基点。摩根士丹利预计，AI 相关债务发行 2027 年将达到约 9400 亿美元，高于今年约 6500 亿美元；市场担忧在于数据中心投入若遇行业下行，信用投资者可能承受较大损失。

**来源**：[StockAnalysis](https://stockanalysis.com/news/ai-default-insurance-records-oracle-softbank/)

## 5. 纯代码程序在 ImageNet 跑出 66.0%，超过 AlexNet

OpenAI 研究工程师翁家翌的实验显示，由 GPT-6.3 Astra 生成、完全不使用神经网络与梯度下降的纯代码程序，在 ImageNet-1K 官方 5 万张验证集上取得 66.0% 的 Top-1 准确率，高于 AlexNet 的 56.5%，但仍低于 ResNet-18 的 69.8%。该推理程序仅 237 行 Python，采用 Fisher 向量提取特征并结合岭回归求解分类权重；结果目前来自作者自述，尚无独立复现报道。

**来源**：[AI最前沿](https://aiforefront.cn/article/cn-qbitai-519778)
