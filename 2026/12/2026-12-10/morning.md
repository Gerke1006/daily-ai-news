# 每日 AI 事件 · 2026-12-10

> 更新时间：2026-12-10 10:00（北京时间）｜收录范围：2026-12-08 ~ 2026-12-10｜摘要为自行整理，详情请以原文为准。

## 1. Anthropic 禁止用 Claude 研究破解通用密码学

Anthropic 12 月 8 日更新使用政策，禁止利用 Claude 开发破解广泛使用的密码学的新方法，或求解其安全性所依赖的数学难题，相关防护已在 Claude Opus 5.5、Fable 5.2 与 Mythos 5.2 上生效。禁令覆盖现行标准算法、后量子替代方案与安全通信协议设计，且适用于所有用户，包括其网络安全验证计划的成员。Anthropic 坦言新防护可能误伤部分合法工作，如新密码设计与数论研究，预计受影响的 Opus 会话不足 0.006%。

**来源**：[Anthropic](https://claude.com/changelog/cyber-safeguards-cryptanalysis)

## 2. 谷歌发布图像模型 Nano Banana 3，主打分层精修

谷歌 12 月 8 日发布新一代图像模型 Nano Banana 3，定位为“最精准”的图像模型，核心是把图片编辑变成可逐层修改的工作流：可点选单个物体单独改动、把平面图拆成背景、物体与文字三层分别编辑，还支持按十六进制色值精确改色、按字体名重设文字样式，以及导出透明背景素材。模型同步在 Gemini 应用、谷歌搜索、Gemini API 与 Flow 等产品中全球上线，原生输出 1K/2K，可超分至 4K/8K，生成内容均带有 SynthID 水印与 C2PA 凭证。

**来源**：[Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)

## 3. 谷歌 Gemini 企业智能体全球上线，推出“Minis”同事型助手

谷歌 12 月 9 日宣布，面向企业的 Gemini 智能体开始全球推广，直接接入 Gmail、Docs、Sheets 等 Workspace 应用，并可跨 Slack、Jira、Salesforce 等第三方工具执行多步骤任务，管理员还可为其接入 Anthropic 的 Claude Opus 5.5 与 Sonnet 5.5，OpenAI 模型将于下周进入预览。同步推出的“Minis”是可按自然语言创建的专职小助手，其中团队版拥有独立的 Workspace 账号、邮箱与日历，像新同事一样协作处理入职、周报等重复流程，个人版则在用户本人身份下运行。

**来源**：[Neowin](https://www.neowin.net/news/google-rolls-out-its-universal-gemini-agent-to-businesses-worldwide/)

## 4. 中国信通院发布 12 月“方升”大模型榜：Claude Fable 5.2 居首，MiniMax M4 国产第一

中国信息通信研究院 12 月 9 日发布 12 月“方升”大模型基准测试结果，对 30 余个国内外大模型或智能体开展 132 次系统评估，覆盖复杂学科推理、代码、智能体能力与 Token 服务性能。综合榜单中 Anthropic 的 Claude Fable 5.2 位居榜首，OpenAI 的 GPT-6.2 Astra 第二；国产模型中 MiniMax M4 以 61.5 分排名第十，是前十中唯一的国产模型。测试还显示，国产开源大模型的词元吞吐速率较 2025 年提升约 116%，但与国际领先水平的综合竞争力仍有差距。

**来源**：[快科技](https://news.mydrivers.com/1/1172/1172194.htm)

## 5. 微软 NemesIIS 严重漏洞补丁发布数小时即遭在野利用

微软 12 月 8 日修复的 .NET Framework 严重漏洞 NemesIIS（CVE-2026-142748，CVSS 9.8）在补丁发布数小时后就遭到在野利用，可通过单个 HTTP 请求对运行经典 ASP.NET 的 IIS 服务器实现未授权远程代码执行。该漏洞由 Searchlight Cyber 研究员借助 OpenAI 的 Codex 与 Daybreak 模型发现，12 月 2 日上报微软，微软在 12 月补丁日随 1300 余个修复一并发布。安全厂商观测到 12 月 9 日已有大规模利用活动，受影响的服务器需尽快安装更新并重启。

**来源**：[SecurityWeek](https://www.securityweek.com/microsoft-nemesiis-vulnerability-exploited-within-hours-of-disclosure/)
