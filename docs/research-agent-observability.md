# 科研 Agent 后端监控与埋点规范 V1.0
## 设计原则
业务事件用于质量与成本核算，OpenTelemetry traces/metrics/logs 用于执行链路诊断；不可用采样后的 trace 数量计算业务有效率。业务事件可靠落库，幂等去重，版本化；禁止记录密钥、原始敏感科研内容。
## 事件字典
|事件|触发时机|关键字段|指标|
|---|---|---|---|
|task.validated|任务验收完成|task_id, task_version, verdict, reason|任务准入率|
|environment.build.finished|每次构建结束|env_version, attempt_id, attempt_no, status, duration_ms, error_code|首次构建成功率、耗时|
|rollout.started|轨迹开始|rollout_id, task_id, model_version, env_version, batch_id|启动量|
|tool.call.finished|工具调用结束|rollout_id, step_id, tool_type, status, duration_ms, error_code|工具故障率、延迟|
|rollout.finished|轨迹终结|rollout_id, status, terminal_reason, input_tokens, output_tokens, cpu_seconds, gpu_seconds|终结量、执行成功率、成本|
|trajectory.audit.finished|完整性及用途审核结束|rollout_id, audit_version, integrity, eligible_rl, eligible_sft, reason|有效率、完整率|
|verifier.scored|评分结束|rollout_id, verifier_version, score, verdict, duration_ms, evaluation_id|奖励分布、延迟|
|verifier.test.finished|金标或对抗测试结束|test_id, suite_version, verifier_version, expected, actual, risk, test_type|FPR/FNR、回归、作弊率|
|expert.review.finished|独立专家审核结束|sample_id, reviewer_pseudonym, rubric_version, verdict, gold_label|专家准确率、一致性|
|quality.case.changed|缺陷状态变化|case_id, root_layer, severity, status, owner_role, affected_batch, regression_id|发生率、修复周期、复发率|
|cost.recorded|资源费用确认|cost_id, scope_id, category, quantity, unit, unit_price, currency, amount|成本归因|
|experiment.evaluated|对照实验评测结束|experiment_id, baseline_id, benchmark_version, seed, score, cost_scope_id|单位能力提升成本|
## 公共字段
event_id（幂等键）、event_name、schema_version、occurred_at UTC、ingested_at、trace_id、project_id、batch_id（适用时）、producer。attempt_id 区分重试；逻辑轨迹以 rollout_id 去重。事件可迟到，按事件时间重算窗口；终结状态和审核结果分开，待审核不算通过。
## 指标与聚合
RL有效率=通过指定RL门禁的唯一轨迹/全部终结轨迹；SFT同理，待审核单列。环境首次成功率=首次构建成功环境版本/首次尝试版本。FPR=金标错误被接受/金标错误；FNR=金标正确被拒绝/金标正确。分层发生率=受该层影响唯一轨迹/适用轨迹；多标签不相加。单位有效轨迹成本=归属该批次的生产费用/指定用途有效轨迹；费用去重、币种统一，返工不重复计费。零分母为N/A。按批次、任务域、模型/环境/验证器版本切片。
## 架构
业务服务 → 事务 outbox/可靠事件队列 → 校验去重 → 明细仓库 → 聚合指标 → 看板；执行服务 → OTel SDK/Collector → Prometheus 与 trace/log 后端 → 告警与诊断。技术选型为建议，不要求已有系统迁移。高基数字段如 rollout_id 仅放事件和 trace，不作为 Prometheus 标签。业务明细不采样，诊断 trace 可采样。
## 告警与门禁
示例：关键金标回归失败立即阻断对应版本；环境故障率持续超基线且样本量充足触发 Infra 排查；有效率下降按任务域及版本定位；成本异常按工具、重试和资源类别归因。阈值、窗口、最小样本数和责任人需团队确认。区分告警与训练放行，未完成审核不默认放行。
## 验收
验证重复事件、迟到事件、重试、超时、服务崩溃、版本切换、零分母、费用补录、敏感字段脱敏；对照人工核算样本，确保看板与明细一致。先接入一个任务域试点，再扩大范围。
