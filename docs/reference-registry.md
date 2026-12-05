# PMO Toolkit · Reference-driven design registry

2026-12-06；公开来源初筛。以下是设计参照，不是各公司的内部PMO流程，也不是已上线功能。通用管理工具按成熟专业实践选择；部分仅为邻近参照，需二次验证。不得复制未获许可代码或专有UI资产。

|工具|主参考|交互范式|借鉴边界|
|---|---|---|---|
|立项申请书|[Basecamp Shape Up Pitch](https://basecamp.com/shapeup/1.5-chapter-06)|Pitch文档＋投资上限|问题、预算边界、方案、风险、排除项；阅读案例后编辑文档|
|项目章程|[GitLab Product Development Flow](https://handbook.gitlab.com/handbook/product-development/how-we-work/product-development-flow/)|授权文档＋责任卡|DRI、目标、里程碑和权限；正式授权另需发起人签署|
|商业论证|[Basecamp Shape Up Pitch](https://basecamp.com/shapeup/1.5-chapter-06)|方案对比画布|现状/备选/不做的取舍；成本收益扩展是自定义|
|可行性分析|[GitLab Product Development Flow](https://handbook.gitlab.com/handbook/product-development/how-we-work/product-development-flow/)|验证证据板|验证问题、证据和准入条件|
|项目任务书|[Plane](https://github.com/makeplane/plane)|工作项详情|交付物、责任人、验收与期限|
|OKR与KPI|[OpenAI evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)|指标树＋基线趋势|明确评测口径、目标及连续评测；非通用OKR范本|
|技术路线比选|[MADR](https://github.com/adr/madr/blob/develop/template/README.md)|决策文档＋备选卡|上下文、选项、取舍、后果；加权分数是自定义|
|立项评审|[GitLab Product Development Flow](https://handbook.gitlab.com/handbook/product-development/how-we-work/product-development-flow/)|准入评审看板|验证通过才进入研发；审批证据|
|启动会议|[Basecamp Shape Up Pitch](https://basecamp.com/shapeup/1.5-chapter-06)|Pitch阅读与行动清单|复用已批准方案，产生责任与行动|
|WBS|[NASA PP&C guidance](https://www.nasa.gov/ocfo/ppc-corner/ppc-guidance-documents/)|可折叠工作包树|交付物导向、WBS词典、范围完整性|
|甘特图|[OpenProject](https://github.com/opf/openproject)|时间轴|任务层级、日期、里程碑、依赖|
|里程碑|[OpenProject](https://github.com/opf/openproject)|里程碑时间轴|可验收事件、目标日期与状态|
|关键路径|[OpenProject](https://github.com/opf/openproject)|依赖网络＋计算|以排程交互为参照；CPM算法独立验证|
|范围说明|[Basecamp Shape Up Pitch](https://basecamp.com/shapeup/1.5-chapter-06)|范围画布|明确no-go与预算边界|
|需求跟踪|[GitLab Product Development Flow](https://handbook.gitlab.com/handbook/product-development/how-we-work/product-development-flow/)|需求到交付追踪|关联工作项、验证、发布和验收|
|预算|[NASA EVM handbook](https://ntrs.nasa.gov/citations/20210024466)|预算基线与实际对比|按工作包记录计划与实际；避免重复输入|
|RACI|[GitLab Product Development Flow](https://handbook.gitlab.com/handbook/product-development/how-we-work/product-development-flow/)|职责矩阵|借鉴DRI单点负责，RACI矩阵为适配设计|
|沟通矩阵|[GitLab Product Development Flow](https://handbook.gitlab.com/handbook/product-development/how-we-work/product-development-flow/)|角色与事件订阅图|沟通随工作流触发；不是原生RACI模板|
|任务看板|[Plane](https://github.com/makeplane/plane)|Kanban|状态流转、责任与迭代|
|资源分配|[OpenProject](https://github.com/opf/openproject)|容量与工作包视图|资源和时间冲突检查为适配设计|
|会议纪要|[GitLab Product Development Flow](https://handbook.gitlab.com/handbook/product-development/how-we-work/product-development-flow/)|决策与行动项文档|行动项关联工作项，不重复录入|
|采购跟踪|[GitLab procurement](https://handbook.gitlab.com/handbook/finance/procurement/)|采购阶段看板|需求、RFP、供应商选择与合同状态|
|供应商评分|[GitLab procurement](https://handbook.gitlab.com/handbook/finance/procurement/)|供应商对比矩阵|基于采购选型流程；评分量表自定义|
|相关方登记|[GitLab Product Development Flow](https://handbook.gitlab.com/handbook/product-development/how-we-work/product-development-flow/)|角色关系图|借鉴DRI和协作者；权力利益分类为适配设计|
|风险登记|[Google SRE launch checklist](https://sre.google/sre-book/launch-checklist/)|风险与证据检查板|以发布风险清单为依据；概率影响矩阵为适配设计|
|问题日志|[Google SRE postmortem](https://sre.google/workbook/postmortem-culture/)|事件时间线|影响、缓解、负责人、恢复和复盘|
|变更申请|[MADR](https://github.com/adr/madr/blob/develop/template/README.md)|版本化变更决策|记录背景、备选、决定与影响；审批流程自定义|
|周报|[GitLab Product Development Flow](https://handbook.gitlab.com/handbook/product-development/how-we-work/product-development-flow/)|数据聚合状态报告|聚合交付、阻塞和待决策；不宣称为GitLab原版周报|
|质量检查|[Label Studio](https://github.com/HumanSignal/label-studio)|样本复核工作台|从样本与标注结果出发；验收规则独立定义|
|帕累托图|[ASQ quality tools](https://asq.org/quality-resources/quality-tools)|排序柱图＋累计曲线|同口径缺陷计数及累计比例|
|控制图|[ASQ quality tools](https://asq.org/quality-resources/quality-tools)|SPC时序图|明确采样类型和控制限，不能用普通柱图冒充|
|燃尽图|[Plane](https://github.com/makeplane/plane)|迭代趋势|以周期管理为参照，燃尽算法独立实现|
|挣值管理|[NASA EVM handbook](https://ntrs.nasa.gov/citations/20210024466)|绩效仪表板|PV/EV/AC、SV/CV、SPI/CPI|
|S曲线|[NASA EVM handbook](https://ntrs.nasa.gov/citations/20210024466)|累计价值曲线|同口径计划、挣值、实际成本|
|鱼骨图|[ASQ quality tools](https://asq.org/quality-resources/quality-tools)|因果树|原因假设与证据；不自动认定根因|
|项目验收|[Google SRE launch checklist](https://sre.google/sre-book/launch-checklist/)|证据驱动准出检查|验收项、证据、责任人、例外|
|项目复盘|[Google SRE postmortem](https://sre.google/workbook/postmortem-culture/)|无责复盘文档|影响、时间线、原因、改进动作|
|经验教训|[Google SRE postmortem](https://sre.google/workbook/postmortem-culture/)|改进措施追踪|复盘行动关联责任和验证|
|归档清单|[Hugging Face model cards](https://huggingface.co/docs/hub/model-cards)|版本化模型卡与资产索引|链接模型、数据、版本和限制|
|科研立项|[OpenAI evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)|研究假设与评测设计|目标、基线、数据集、成功标准；科研预算另行设计|
|实验追踪|[MLflow Tracking](https://mlflow.org/docs/latest/ml/tracking)|实验对比工作台|Run、参数、指标、产物及版本|
|算力预算|[Megatron training examples](https://github.com/NVIDIA/Megatron-LM/blob/main/docs/user-guide/training-examples.md)|训练配置＋资源计算器|配置与训练依赖来自技术文档；卡时成本模型自定义|
|阶段验收|[Google SRE launch checklist](https://sre.google/sre-book/launch-checklist/)|Go/No-Go证据门|安全、稳定、复现、部署；Pivot是适配扩展|
|决策日志|[MADR](https://github.com/adr/madr/blob/develop/template/README.md)|ADR文档时间线|上下文、决策因素、备选、结果及后果|
|训练点火|[Megatron training examples](https://github.com/NVIDIA/Megatron-LM/blob/main/docs/user-guide/training-examples.md)|训练就绪检查＋证据|环境、数据、配置、checkpoint恢复|
|数据生产|[Apache Airflow](https://github.com/apache/airflow)|DAG运行图|任务依赖、状态与重试；不替代调度器|
|数据版本|[DVC user guide](https://doc.dvc.org/user-guide)|版本血缘|代码、数据、配置、实验资产关联|
|数据清洗|[Hugging Face DataTrove](https://github.com/huggingface/datatrove)|算子流水线与漏斗|读入、过滤、去重、写出；统计量为适配设计|
|Agent评测|[Langfuse evaluation](https://github.com/langfuse/langfuse-docs/blob/main/content/docs/evaluation/overview.mdx)|Trace与评分联动|数据集实验、轨迹、评分及回归门槛|
|模型评测|[OpenAI evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)|评测对比与回归看板|任务定义、评测集、指标及持续评测|
|专业图表|[Mermaid](https://github.com/mermaid-js/mermaid)|图形编辑与导出|以文本定义渲染图，按许可证审核后采用|

## 开发准入
每项工具需完成原始范例阅读、真实操作链路复现、输入输出数据模型、独立演示、异常测试、移动端测试、许可证核查。星数只是发现信号，不代表成熟度。未完成验证的功能不得标为可用。
