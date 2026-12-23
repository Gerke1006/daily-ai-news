# 每日 AI 事件 · 2026-12-21

> 更新时间：2026-12-21 09:57（北京时间）｜收录范围：2026-12-20 ~ 2026-12-21｜摘要为自行整理，详情请以原文为准。

## 1. OpenAI 宣称证明 BSD 猜想秩等式，896 页手稿附 Lean 形式化证明

OpenAI 周末在其公开数学仓库放出四份共约 2569 页手稿，称一个未发布的内部模型证明了伯奇–斯温纳顿-戴尔（BSD）猜想的核心秩等式，即对所有有理数域上的椭圆曲线，其秩等于 L 函数在 1 处零点的阶数。麻省理工数学家 Andrew Sutherland 在隔离机器上重跑了随附的 Lean 形式化证明并报告全部检查通过；但完整猜想中首项系数的公式在一般情形下仍未确定，同行评审尚未开始，克雷数学研究所仍将该问题列为未解。

**来源**：[World Pulse Wire](https://worldpulsewire.com/2026/12/21/openai-birch-swinnerton-dyer-proof-claim/)

## 2. 美国参议院一致同意通过 AI 芯片出口管制打包法案，送交众议院

美国参议院 12 月 20 日凌晨以一致同意方式通过《出口管制现代化法案》（S.6088），把 AI OVERWATCH 法案、芯片安全法案与 MATCH 法案打包，分别强化国会对先进芯片对华等受关注国家销售许可的话语权、要求受管制芯片带位置验证等安全机制，并对继续向中国出售关键设备的外国芯片设备厂商施加出口管制。众议院预计 12 月 21 日以暂停规则程序审议、需三分之二多数，通过后还需总统签署才能成为法律。

**来源**：[SiliconANGLE](https://siliconangle.com/2026/12/20/senate-passes-ai-chip-export-control-package-after-hearings-on-nvidia-chip-smuggling/)

## 3. Gemini 曾把用户对话标题实时推送给未登录陌生人，谷歌付 31337 美元赏金

安全研究者 Paul Koeck 12 月 19 日披露，Gemini 网页版用于推送长任务状态的 Punctual 服务把每位用户的通知所有者误设为公开，去掉请求中的用户 ID 过滤后、甚至在未登录状态下，也能实时收到其他用户的对话标题、会话标识与稳定的伪名用户标识，不过完整提示词与回复并未暴露。Koeck 于 9 月 7 日报告，谷歌 11 月 19 日标记修复、12 月 3 日确认 31337 美元漏洞赏金，他 11 月 28 日复测已收不到任何会话事件。

**来源**：[Agent Wire](https://agentwire.news/a/2026-12-20-google-fixed-a-gemini-flaw-that-sent-chat-titles-to-signed-out-strangers)

## 4. 华为盘古重写三大核心算子并开源，昇腾 Atlas A3 上最高加速 3.5 倍

华为盘古团队把主流大模型共用的 Indexer、SFA 与 mHC 三个核心算子在昇腾生态上全部重写并陆续开源，在 Atlas A3 上相对原有实现取得约 2 至 3.5 倍加速，mHC 在新一代昇腾 950 上相对三段式 FP32 方案也达 3.34 倍。优化思路从减少浮点运算转为让硬件总代价最小，例如把加权求和改写成块对角矩阵乘交给矩阵单元、相邻名单去重后统一取数；这些算子已是 DeepSeek-V4、GLM-5.3、混元 4 等模型的共同标配，Indexer 已合入昇腾 CANN 公共算子库。

**来源**：[Token导航](https://www.tokendh.com/news/efb15bbb26)

## 5. DeepSeek 开源 3FS vnext，披露约 100 PiB 的 SSD KV 缓存集群

DeepSeek 12 月 19 日以 MIT 许可发布分布式文件系统 3FS 的 vnext 分支与 15 页系统论文，新增纠删码与直连 chunk API 的专用 KVCache 客户端，生产缓存采用 10+2 纠删码、磁盘利用率保持在 95% 以上。论文称其训练与推理集群合计每天服务逾 100 万亿 Token、存有约 1 EiB 数据，其中专用的 300 节点 3FS 集群以约 100 PiB 固态硬盘存放 KV 缓存，平均聚合读带宽 6.3 TiB/s；这些均为 DeepSeek 内部生产测量，尚无独立复现。

**来源**：[AI Frontier Post](https://aifrontierpost.com/articles/deepseek-3fs-vnext-exbibyte-kvcache-dec19/)
