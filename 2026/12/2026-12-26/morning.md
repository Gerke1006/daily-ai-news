# 每日 AI 事件 · 2026-12-26

> 更新时间：2026-12-26 09:56（北京时间）｜收录范围：2026-12-25 ~ 2026-12-26｜摘要为自行整理，详情请以原文为准。

## 1. 蚂蚁 inclusionAI 开源 Ling-3.3-flash，560B 总参、MIT 协议

蚂蚁集团旗下 inclusionAI 12 月 25 日在 Hugging Face 开放 Ling-3.3-flash 权重，采用 MIT 协议。模型为原生多模态混合专家架构，总参数约 560B、每 Token 激活约 25B，支持文本、图像与视频输入和约 100 万 Token 上下文；官方自报 Artificial Analysis Intelligence Index v5.1.1 得分 41，较同规模的 Ling-3.2-flash 高 11 分，独立复测尚待跟进。

**来源**：[Hugging Face](https://huggingface.co/inclusionAI/Ling-3.3-flash)

## 2. 日本政府最高 220 亿日元支持 Sakana AI 开发物理 AI

日本经济产业省与 NEDO 12 月 25 日宣布，Sakana AI 入选物理 AI 相关研发事业，2026 至 2028 年度最高可获 220 亿日元支持。Sakana AI 计划从预训练阶段自研面向智能体的语言模型，以及从真实世界数据学习物理行为的世界模型，成果还将提供给日本国产 AI 基盘企业 Noetra。

**来源**：[あたらしい経済](https://www.neweconomy.jp/posts/637129)

## 3. 阿里发布快乐虾米 HappyShrimp 2.0，可局部改歌并生成最长 10 分钟

阿里巴巴 12 月 25 日发布音乐生成模型快乐虾米 HappyShrimp 2.0，国内 PC 网页端与安卓 App 上线，并开放 API。新版支持最多 3 条参考音频、按歌词句或时间段局部修改旋律与歌词，以及单次生成 10 秒至 10 分钟的音频；官方称其还能模仿演唱技巧、咬字习惯与地域口音，实际效果仍需用户自行试听判断。

**来源**：[AI NewsCove](https://ainewscove.com/news/21316/)

## 4. vLLM 发布 v0.36.0，新增 Qwen4 MoE 与 Hopper FP8-KV 支持

开源推理引擎 vLLM 12 月 25 日发布 v0.36.0，包含 1,055 次提交、427 名贡献者。新版在 NVIDIA、AMD ROCm 与 Intel XPU 上支持 Qwen4 MoE，并通过 FlashAttention 4 为 Hopper 架构加入原生 FP8-KV 注意力，Rust 前端还新增 Anthropic 兼容的 Messages 接口；升级时需留意部分旧内核与组件已被移除。

**来源**：[TSN](https://tsnmedia.org/vllm-v0-36-0-holiday-release/)

## 5. 任天堂将把 AI 图像识别企业 PUX 变为合并子公司

任天堂 12 月 24 日与 Morpho 签订股份转让协议，计划以 2.1 亿日元收购其持有的 PUX 全部 374 股，交易预计 2027 年 4 月 1 日完成。届时任天堂持股将从 49.22% 升至 70%，PUX 由权益法关联公司变为合并子公司；PUX 擅长人脸、人体等 AI 图像识别，并长期参与任天堂游戏开发系统与软件的开发测试。

**来源**：[MediaDogs](https://mediadogs.jp/2026/12/25/nintendo-pux-subsidiary/)

## 6. 范式智能开源 4B 端侧机器人规划模型 Phai-E1

范式智能 12 月 25 日发布并开源端侧机器人规划模型 Phai-E1，参数量 4B，权重已上线 Hugging Face 与魔搭社区。模型只负责长程任务拆解、工具调用与失败重规划，再通过 PhanthyMotus 框架把步骤交给执行器；官方称接入后 LIBERO 相关平均成功率从 0.53 升至 0.75，该数字为公司自报，真实硬件部署仍需安全兜底与人工复核。

**来源**：[AI最前沿](https://aiforefront.cn/article/cn-qbitai-519396)
