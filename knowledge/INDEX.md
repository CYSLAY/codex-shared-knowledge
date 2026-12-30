---
updated_at: "2026-12-30"
scope: shared-sanitized
---

# 共享知识库索引

先做语义匹配，再读取最相关的 1—3 个页面。不要一次性加载整个知识库。

## 通用主题

- [Agent 搜索基础设施与证据路由](02_active/topics/agent-search-infrastructure.md)
- [Codex 知识工作流与外部记忆](02_active/topics/codex-knowledge-workflows.md)
- [AI 设计语言与 Skill 化](02_active/topics/ai-design-skills.md)，包含小尺寸地图角色的取舍与验收。
- [一页式可视化解释与 ELI5](02_active/topics/visual-explanation-patterns.md)
- [AI 编码的最小正确实现与过度工程门禁](02_active/topics/ai-coding-minimalism.md)
- [AI 科研绘图的可编辑性与证据边界](02_active/topics/ai-research-visualization.md)
- [多格式文档转 Markdown 与知识摄取](02_active/topics/document-to-markdown-ingestion.md)
- [AI 视频镜头配方与动效选择](02_active/topics/ai-video-motion-recipes.md)
- [AI 演示文稿的可编辑性与职场验收](02_active/topics/ai-presentations-and-editability.md)
- [原生 iOS App 的数据保护与交付验收](02_active/topics/native-ios-app-delivery.md)
- [本地优先、同步与防丢数](02_active/topics/local-first-data-safety.md)
- [AI 生产系统的状态机、证据与人工确认](02_active/topics/ai-production-state-machines.md)
- [交付状态与验收门](02_active/topics/delivery-and-acceptance-gates.md)

## 去隐私化项目经验

- [家庭资产分析工具](02_active/projects/family-asset-analyzer.md)
- [健身小程序](02_active/projects/fitness-miniprogram.md)
- [视频内容生产系统](02_active/projects/video-content-production.md)
- [客户看板](02_active/projects/cec-customer-dashboard.md)
- [3D 阅读档案网站](02_active/projects/reading-gallery-3d.md)

## 学习与来源

- [候选洞见](learning/candidates.md)
- [每周复盘](learning/weekly/2026-W36.md)
- [公开视频来源笔记](douyin/)
- [Skill 与工具清单](../skills-manifest.md)

## 部署指南

- [飞书机器人内容同步：从私聊链接到本地知识队列](../guides/feishu-bot-content-sync.md)

## 证据规则

- 项目实践可作为较强经验，但迁移到新业务时仍需验证。
- 单一视频或网页只提供候选方法，不自动成为确定事实。
- 官方资料核验只能证明公开能力和约束，不能替代当前版本、账号权限和实际文件验收。
- Skill 是否可调用以当前机器实际发现的技能列表为准。

## 最近更新

- 2026-12-30 新增 [从参考图到定稿](02_active/topics/ai-design-skills.md#从参考图到定稿)，按用途找图、比较不同构图并择优整合，见 C-055。

- 2026-12-29 新增 [自动同步列表的时间与顺序](02_active/topics/local-first-data-safety.md)，区分检查、内容更新和个人操作，见 C-054。

- 2026-12-29：补全 [演示工具选型](douyin/7696861941726737315.md)、[项目约定](douyin/7701516658423598577.md)、[pstack 评审](douyin/7715004448866618667.md) 和 [Reframe 与 Sharpen](douyin/7722472265669037347.md)；新增 C-050 至 C-053。

- 2026-12-29：新增 [Orca 分层调度案例](douyin/7720167724290198810.md) 与 C-049，补充单任务和多工作区的选择条件、复核责任及后台成本。

- 2026-12-20：补充原生 iOS 数据恢复和验收的证据边界，并修复安装脚本重复运行时的空行变化。

- 2026-11-29：补充 Lark Slides 在线协作与导出验收边界，更新 AnyDoc 托管 OCR 的数据边界，并修正来源笔记中的环境状态表达；产品能力不代表 Skill 已安装。

- 2026-09-08：新增原生 iOS 数据保护与交付验收主题及 C-048，沉淀真机探针、数据恢复演练、风险匹配验证与分层交付证据；外部 Skill 许可证未显示，接收者须自行核验可用性。

- 2026-09-08：新增 Craft Website 完整来源和 C-047，补充网站/UI 从需求、设计方向与设计系统到跨端视觉 QA 的闭环及反模板门；未取得该视频名称对应的官方实现，不能作为已安装能力。

- 2026-09-04：新增 Awesome DESIGN.md、六种旅行照片海报风格与 ELI5 图文三条完整来源；新增 C-044 至 C-046，更新 AI 设计主题并建立一页式可视化解释主题。`awesome-design-md` 是参考资料库，ELI5 是未取得官方身份的自定义草案；接收者应按本机可用状态选择或创建能力。
- 2026-09-03：新增 AnySearch 完整来源、Agent 搜索基础设施与证据路由，以及 C-042、C-043；记录通用/垂直/批量搜索、Skill/MCP/API、正文提取、敏感查询和一手来源复核边界。
- 2026-08-24：补充 CyberPPT 与 PPT-Master 的任务路由边界；共享知识库不宣称接收者的本机安装状态，调用前仍需重新核验。
- 2026-08-23：新增 CyberPPT 完整来源、咨询式 PPT 的证据链—SCR—蓝图—逐页混合还原—PowerPoint/strict QA 方法，以及 2026-W34 周复盘；来源机器未安装该 Skill，接收者需按本机状态判断是否可调用。
- 2026-08-20：新增效果优先的跨媒体设计协同框架和第一方 `design-director` Skill；按网站/UI、PPT、图片和视频工作组组合专项能力，并以一次成品验收完成闭环。
- 2026-08-20：新增 Superpowers 软件开发工作流、Apple 流体交互与动画质量门、知识/能力薄路由三组方法；新增 3 条完整视频来源和 C-037 至 C-040 候选洞见。
