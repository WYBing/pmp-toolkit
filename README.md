# PMP Toolkit
移动端项目管理模板与计算工作台 V1.1。

## 使用
通过 GitHub Pages 发布根目录 index.html：Settings → Pages → Deploy from a branch → main → / (root) → Save。
预期地址：https://wybing.github.io/pmp-toolkit/

## 功能
44 个生命周期模板（立项9、规划9、执行6、监控11、收尾4、科研5），搜索、编辑、多记录、浏览器本地保存、CSV 和 JSON 导出、EVM 与 PERT 计算。
[立项模板库](templates/initiation/README.md)：13 类模板及科研 Agent 示例。
图表目前仅有基础柱状预览；甘特图、CPM、控制图控制限、帕累托累计线、燃尽折线等仍待开发。
本项目是参考经典 PMBOK 方法的原创实践工具，不是 PMI 官方教材。
## 安全
公开仓库只保存通用代码与空白模板。实际填写数据仅在浏览器本地保存，不会自动上传或同步。JSON 目前仅支持导出，不支持恢复。不要录入敏感企业信息。

## V2.1 Demo
首页点击进入演示模式，44个模板均有虚构科研 Agent 示例。演示编辑仅当前页面会话有效，不覆盖个人模板。Studio 点击载入独立演示项目，生成含关键路径、逾期、阻塞、RAID、待决策及阶段评审的独立本地项目。日期相对载入当天。收尾模板为假设最终结果。图表仍按现有实现范围展示，未实现的专业图表不视为已上线。

## V3.0 Research Operations Lab — first batch
[Research Lab](research-lab.html): interactive fictional experiment comparison (thresholds and CSV), sequential data pipeline diagnostics (node details and JSON), training readiness simulation (evidence and Markdown). Inspired by MLflow, Airflow/DataTrove, Megatron-LM and Google SRE; original static frontend, no backend or real integrations. Demo modifications are session-only. Existing personal records remain unchanged. Source-level presence checks completed; browser tests and Pages publication not verified.
