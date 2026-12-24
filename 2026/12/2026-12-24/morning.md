# 每日 AI 事件 · 2026-12-24

> 更新时间：2026-12-24 10:00（北京时间）｜收录范围：2026-12-23 ~ 2026-12-24｜摘要为自行整理，详情请以原文为准。

## 1. 智谱开放 GLM-5.4 权重，754B 模型靠循环层把 78 层跑成 106 层

智谱 Z.ai 12 月 23 日在 Hugging Face 开放旗舰模型 GLM-5.4 的权重，MXFP8 版本约 780GB、总参数约 754B、每 Token 激活约 32B，上下文约 100 万 Token。它是智谱首个 Loop Transformer 架构模型：78 个物理层中中间 28 层循环执行两遍，等效 106 层计算深度；许可证为自定义 GLM-5.4 License，模型即服务业务收入超过 10 亿美元的运营方商用前需通过智谱安全审查。

**来源**：[Flavio Copes](https://flaviocopes.com/glm-5-4/)

## 2. 蚂蚁开源智能体模型 Agent-Venus，大款 20 项基准 17 项第一

蚂蚁集团 Venus 团队开源多模态 MoE 智能体模型 Agent-Venus，含 125B 总参数、6B 激活的 125BA6B 与 35B 总参数、3B 激活的 35BA3B 两款，面向工具调用、文件操作、浏览器与桌面应用等跨端任务。团队自测称大款在 20 项能力基准中 17 项单独第一，10 项行为安全基准平均 85.6 分；两款许可证不同，大款为 Qwen Community License 1.0，小款为 Apache 2.0，部署前需分清。

**来源**：[Hugging Face](https://huggingface.co/inclusionAI/Agent-Venus-125BA6B)

## 3. 英伟达 2026 年投资至少 700 亿美元，参与 148 轮融资

据 CNBC 12 月 23 日汇总英伟达财报、已公布交易与 Dealroom 数据，英伟达 2026 年已向 AI 相关公司投入至少 700 亿美元，参与 148 轮融资，高于 2025 年的 97 轮。其 12 月 9 日提交的文件显示，截至 10 月 25 日的九个月内股权证券购买达 581 亿美元，约为上年同期 50 亿美元的十余倍；被投公司不少同时是其 GPU 客户，循环融资的审视随之升温。

**来源**：[StockAnalysis](https://stockanalysis.com/news/nvidia-invests-70-billion-ai-companies-2026/)

## 4. 腾讯混元发布 Hy World 3，生成可漫游、可编辑的 3D 世界

腾讯混元 12 月 22 日发布 3D 世界模型 Hy World 3，输入文字、单张或多张参考图或全景图，即可生成可切换视角、操纵角色漫游的 3D 空间。系统由生成 8K 全景与新视角的 Generator、做 3D 高斯重建的 Reconstructor 和用编程智能体拆分、替换、修复场景组件的 Composer 三部分组成，组合后的场景可导出为可编辑的 Blender 场景；官方人工评测总分 3.07，3D 几何质量仍是短板。

**来源**：[次世代模型库](https://www.nextmodel.cn/knowledges/news/35924/)

## 5. Anthropic 与数学家用 Claude 建成约 7700 万行量子拓扑 Lean 库

Anthropic 12 月 23 日发布量子拓扑学家 David Jordan 的客座文章，介绍双方用 Claude 系列模型把量子拓扑主要成果形式化进 Lean 的工作：全库约 7700 万行 Lean 代码、35 万余个文件、24,957 个定义，含 385 条标志性定理与 36 个高关注度猜想的表述。团队同时提醒，多数审计由 AI 完成、证明尚未经数学家同行评审，定义是否忠实于原数学仍是这类 AI 形式化工作的关键风险。

**来源**：[Anthropic](https://www.anthropic.com/research/tools-for-a-golden-library)
