# @ljwei-stak/agh-model-router

模型路由器工作台（上游 0.87.2，MIT）的 AGH 社区插件移植：把工作台里与宿主无关的确定性规划内核以工具面提供。

## 包含什么

| 工具 | 作用 |
| --- | --- |
| `model_route_solve` | 在任务 DAG 与每个任务的候选路由池上做确定性指派。小空间精确枚举；大空间用「同一未来依赖边界」的状态支配剪枝加有界前瞻前沿保留。结果附带 `search` 诊断（`method`、`searchSpace`、剪枝计数、`optimalityScope`、`boundCertified`），并显式说明最优性只在保留的输入候选笛卡尔空间内成立。 |
| `route_version_compare` | 比较两个 `x.y.z[-pre]` 版本号，返回 `order` 与 `versionStillOlder`（已安装副本是否严格更旧）。 |

两者都是纯本地计算：不调用模型、不访问网络、不写文件，`meta` 为只读、非破坏、并发安全、非开放世界。

## 不包含什么（宿主外壳）

上游包同时是一个宿主侧 Web 工作台：清单的 `client` 段注入 api-remotes、client-ui-layout、client-ui-sidebar、client-ui-settings、client-ui-plugin-manager 等浏览器端包，以 bundle patch 文件挂载，并在宿主进程内使用 `commands`、`llm`、`typert`、`sandboxPolicy`、`sandbox` 服务来完成「预览执行计划 → 确认执行 → 记账 → 执行记录」的完整流程。

这些属于宿主外壳能力（浏览器 slot 渲染、宿主 LLM 与会话服务、沙箱策略），AGH 社区插件面只提供 `tools`、`skills`、`hooks`、`projections`、`services`、`slots`、`resources`、`eventLog`、`providers`、`profileRuntime`、`self`，无法声明或渲染界面。因此本包**不包含**：侧栏「Model Router」入口、任务与执行页面、模型配置页、官方工具（CLI）探测与交互终端、预算与安全页、执行历史页，以及基于宿主 LLM 的执行与账单对账。需要这些界面时请在该宿主的工作台中完成。

## 安装

```sh
agh plugins add ./agh-model-router-0.87.2.tgz
```

安装后在插件管理里启用，`agh tools --json` 可见 `model_route_solve` 与 `route_version_compare`。

## 许可

MIT，见 [LICENSE](LICENSE)。上游版权归 ljwei-stak 所有。
