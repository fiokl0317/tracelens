# TraceLens V1.0 证据清单与来源索引

核查日期：2026-11-16（Asia/Shanghai）。V1.0 是作品集整理阶段，不是生产就绪声明。原产品版本 V0.2，核查基线提交 5e86b1d803ac370cfc966baa0ee03cb5b5ea378d。

## 可核查结论

| ID | 结论与分类 | 来源及核查方式 | 不能推导的结论 |
| --- | --- | --- | --- |
| E01 | 已有证据：线上 AI 未配置 | 本轮真实页面显示“AI 待服务端配置”；Sites 环境变量列表无 OPENAI_API_KEY；保留现有访问权限 | 本地已有密钥不等于线上可调用；没有再次核查账户余额 |
| E02 | 已有证据：47/47 程序用例通过，0 失败 | test-run-2026-11-16.txt；命令 node --test tests/*.test.js，基线代码复跑 | 不是 47 条真实访谈、不是模型准确率或目标用户完成率 |
| E03 | 已有证据：引用、版本、审核和导出过滤有实现 | implementation.txt 为 shared/evidence.js、src/ai-domain.js、server/api.js 与关键测试的代码副本；manifest.json 标出 SHA-256 | 逐字匹配不能证实解释正确 |
| E04 | 已有证据：真实请求失败及分类修复 | failure-record.json；normal-1794714733742.json 持久记录 + 2026-11-15 诊断工具输出的必要摘要；修复提交 5e86b1d | 无模型输出，无语义 Bad Case，无同样本真实成功复测 |
| E05 | 已有证据：11 条合成样本，9 回归、2 留出 | eval-cases.json 原始副本；所有 source 为虚构评测材料 | 准备样本不等于完成评测，不能算需求访谈 |
| E06 | 已有证据：原话定位、编辑与结果的实际截图 | /case-assets/review.jpg、edit.jpg、result.jpg，2026-11-16 线上操作采集；interaction-record.md | 虚构预设问题，不是模型成果；AI 操作不是目标用户可用性测试 |
| E07 | 待验证需求；过程取舍可追溯 | process-record.md 摘录当前对话需求及用户确认；本人未补充独立工作证据 | 不声称独立研发或已访谈用户；没有其他人的贡献证据 |
| E08 | 已实现但未验证：真实成功链路及模型质量 | server/prompt.js、Schema、接口已有；真实调用受阻；evaluation-plan.md | 不填结构通过率、引用准确率、支持度、遗漏率或 token 用量 |
| E09 | 后续计划：需求访谈、任务观察、公平对比 | research-templates.md、evaluation-template.json、comparison.md | 空白模板不是完成记录 |

## 来源索引（官方资料，2026-11-16 查看）

- S1 Dovetail Highlights：https://docs.dovetail.com/help/projects/highlights 。支持人工/AI 高亮、接受/拒绝建议、回到原文、范围调整；文档高亮调整有限制。
- S2 Dovetail Read and verify answers：https://docs.dovetail.com/help/chat/verify-answers 。引用有可展开来源预览。
- S3 Dovetail Download project data：https://docs.dovetail.com/help/projects/download-project-data 。CSV、PDF、转写及视频等导出有不同限制；整项目迁移文件不是通用可读报告。
- S4 ChatGPT 文件输入：https://help.openai.com/en/articles/8555545-uploading-files-and-audio-to-chatgpt 。文档输入、提取引用、追问调整，受账户等限制。
- S5 Dovetail Import data：https://dovetail.com/help/take-notes-and-upload-data/ 。文本、录音等导入项目。旧链接可能重定向至官方新文档。

本轮未登录竞品完成任务。没有测时、排名、价格或精度优劣判断。文档能力不等于本账户实际可用，具体功能与版本应在正式对比时再次核查。

## 文件与发布边界

仅公开白名单中的文本、合成材料、代码及无敏感信息截图；不复制 .env.local、完整工作区、私有访谈、账户标识或完整私人对话。2026-11-16 用户允许已有片段用于面试展示，但同时确认没有真实需求访谈；这不构成未来第三方材料的授权。

manifest.json 由 scripts/portfolio-assets.mjs 生成，包含公开证据文件的 SHA-256。哈希用于核对版本，不证明第三方审计。源记录、摘录与复盘解释在各文件中分开标注。线上 /case-study 继承原站点权限，未擅自改成公开。

## 2026-11-17 增补

展示页新增“与现有访谈分析软件的异同”，对应 comparison.md。重新核查 Dovetail 高亮（S1）、导出（S3），新增项目结构来源（S6）。仅增加范围与能力比较，未新增模型评测、用户观察或效率数据。原 47 项测试的执行日期仍为 2026-11-16。
