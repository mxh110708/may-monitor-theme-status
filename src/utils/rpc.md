# May Status 数据读取与 RPC2

主题通过 [monitorData.ts](monitorData.ts) 读取 May Monitor 数据。[rpc.ts](rpc.ts) 封装 JSON-RPC 2.0 传输和方法，[init.ts](init.ts) 管理页面可见性、轮询、连接和重连。默认使用 HTTP POST，可选择 WebSocket。传输回退仍使用 RPC2。

## 页面接入

优先使用已经校验响应结构的函数。下例展示单个节点的负载与探测数据读取，传入已核对的节点 UUID。

```ts
import { getMonitorLoadRecords, getMonitorPingLossMetrics, getMonitorPingRecords } from '@/utils/monitorData'

async function readHistory(uuid: string) {
  const hours = 6
  const [load, ping, loss] = await Promise.all([
    getMonitorLoadRecords(uuid, hours),
    getMonitorPingRecords(uuid, hours),
    getMonitorPingLossMetrics(uuid, hours, Date.now()),
  ])
  return { load, ping, loss }
}
```

| 任务         | 入口与结果                                                                                                                                     |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| 检查站点响应 | `checkMonitorHealth()` 请求 `/ping`，校验响应内容为 `pong`。仍需分别检查节点和历史。                                                           |
| 节点与状态   | `getMonitorNodesSnapshot()` 并发读取 `common:getNodes` 与 `common:getNodesLatestStatus`。按 UUID 对齐 `clients` 和 `statuses`。                |
| 负载         | `getMonitorLoadRecords(uuid, hours)` 接受数组或按 UUID 分组的记录，过滤无效时间和 CPU 值。                                                     |
| 探测历史     | `getMonitorPingRecords(uuid, hours)` 使用 `common:getRecords`，同时检查 `records` 与 `tasks`。                                                 |
| 探测失败率   | `getMonitorPingLossMetrics(uuid, hours, until)` 通过 `public:queryMetrics` 查询 `ping.loss`，`until` 为毫秒时间戳。失败后 60 秒内返回 `null`。 |

`ping.loss` 为 0 到 1 的比例。跨时间桶按探测次数加权。区分没有数据、请求失败和全部失败。详见[图表口径](../../docs/NETWORK-DATA.zh-CN.md)。不能从延迟值估算缺失的失败率。

## 底层调用

`getSharedRpc()` 返回共享的 `MayMonitorRpc`。在没有设置 `VITE_API_BASE` 或显式 `baseUrl` 时使用 `/api/rpc2`，默认超时 30000 毫秒。页面组件复用现有连接，连接生命周期由初始化层管理。

- `getNodes()`、`getNodesLatestStatus()` 均无参数，返回按 UUID 索引的数据。只查某个节点近期状态时可用 `getNodeRecentStatus(uuid, limit?)`。
- `getLoadRecords(uuid?, hours?, loadType?, maxCount?)` 的 `records` 有两种形状，参见 `LoadRecordCollection`。`getPingRecords(taskId?, hours?, maxCount?)` 的首参是数字任务 ID。按节点筛选请使用上表的适配函数。
- `getVersion()` 返回 `VersionInfo`。`getMethods()` 与 `getHelp()` 无参数。底层方法能否调用由 Server 的能力和授权决定。
- 独立测试可创建 `new MayMonitorRpc({ useWebSocket: false })`，结束时调用该实例的 `close()`。`resetSharedRpc()` 会关闭共享实例，不能用来清理单个卡片。

排错时分别记录 HTTP 状态、`RpcError.code`、方法名、采样时间与数据形状。去除身份信息、令牌和原始私有响应。上游协议见 [JSON-RPC 2.0](https://www.jsonrpc.org/specification)。
