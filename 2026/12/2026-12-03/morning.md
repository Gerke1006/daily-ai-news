# 每日 AI 事件 · 2026-12-03

> 更新时间：2026-12-03 10:00（北京时间）｜收录范围：2026-12-02 ~ 2026-12-03｜摘要为自行整理，详情请以原文为准。

## 1. 亚马逊发布开源权重模型 Ergo：1.1T 参数，主打智能体编程

亚马逊在 AWS re:Invent 上发布首个自研开源权重模型 Ergo，采用 MoE 架构，总参数 1.1T、每次推理激活 55B，面向软件工程与长程智能体任务，上下文窗口达 100 万 token。模型权重可在 Hugging Face 免费下载，也可通过 Amazon Bedrock 使用，定价为每百万 token 输入 1 美元、输出 3 美元，在 Trainium3 芯片上输出速度超过每秒 400 token。亚马逊称，Ergo 在其内部评测中领先已测试的开源权重模型，但仍落后于最新一代闭源前沿模型。

**来源**：[SiliconANGLE](https://siliconangle.com/2026/12/01/aws-adds-open-weight-ai-model-ergo-for-agentic-coding-and-complex-workloads/)

## 2. OpenAI 在 AWS 上线 GPT-6.2 Cyber 与 Daybreak 安全计划

OpenAI 与 AWS 扩大合作，在 Amazon Bedrock 上推出面向网络攻防的 GPT-6 Cyber 模型，并将其纳入受控安全计划 Daybreak：红线面向授权红队与渗透测试，蓝线面向日常代码审查与防守核验。OpenAI 将向医疗、金融、能源等关键服务行业的合格客户提供总额 2500 万美元的 AWS 额度，每家最高 5 万美元，有效期至 2027 年 3 月 31 日。双方还将把 AWS 的漏洞发现工具 Continuum 与 Daybreak 打通，并联合派驻工程师帮助企业把 AI 落地到生产环境。

**来源**：[OpenAI](https://openai.com/index/openai-aws-reinvent-2026/)

## 3. 英伟达联合 SpaceX 推出轨道 AI 数据中心平台 Kyber Galaxy

英伟达在 GTC 华盛顿大会上发布 NVIDIA Space Computing 平台，核心是由其与 SpaceX 联合设计的 Kyber Galaxy 轨道 AI 基础设施，将 Vera Rubin NVL72 的算力装进约三分之一体积的太空级机柜，单系统集成 72 颗 Rubin GPU 与 36 颗 Vera CPU。系统具备抗辐射与单粒子翻转恢复能力，计划搭载于 SpaceX 的太阳能供电卫星进入低地球轨道，在轨处理卫星数据，用于灾害响应、气候监测与地理空间研究，首飞目标为 2027 年。

**来源**：[NVIDIA Newsroom](https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex)

## 4. 阶跃星辰发布旗舰模型 Step 5：600B 参数，每 token 仅激活 27B

阶跃星辰正式发布新一代旗舰基座模型 Step 5，延续稀疏 MoE 架构，总参数约 600B、每 token 激活参数仅 27B，支持 100 万 token 上下文，原生支持文本、图像与视频输入。模型面向编程、知识工作、视觉设计与科学研究等真实工作场景，API 端提供五档推理强度调节。在 Artificial Analysis 综合智能指数上，Step 5 Preview 得分 40 分，阶跃星辰强调以参数效率而非单纯堆规模参与前沿竞争。

**来源**：[界面新闻](https://www.jiemian.com/article/15396250.html)

## 5. 谷歌发布 Gemini 4 Live：实时语音首音频延迟降至 0.39 秒

谷歌发布实时语音模型 Gemini 4 Live 与实时翻译模型 Gemini 4 Live Translate，首音频延迟从上一代的 1 秒以上降至 0.39 秒，提速三倍以上，并新增可调思考档位与 2000 多个带地方口音的预设音色。Live Translate 则把 70 多种语言的实时翻译启动时间从 3 秒多缩短至 1.83 秒左右，同时提升翻译准确率并加入自动回声消除。两款模型已在 Gemini 应用、Google 翻译与 Google Meet 中上线，并将搭载于 12 月 10 日上市的谷歌智能眼镜。

**来源**：[VentureBeat](https://venturebeat.com/technology/google-unveils-gemini-4-live-and-live-translate-undercutting-elevenlabs-and-flagship-openai-voice-models-by-3x)
