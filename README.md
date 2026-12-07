# APITokens 算力中转站 — 节点实时状态与一键接入中心

> 本页面由自动化工作流每 30 分钟实时探测一次线路连通性与延迟，数据真实可查。

## 实时节点监控

| 节点名称 | 接口地址 | 当前状态 | 探测延迟 | 最后检测时间（北京时间） |
| :--- | :--- | :--- | :--- | :--- |
| **主线路（全球高速路由）** | `https://v1.apitokens.market/v1` | 🟢 正常在线 (HTTP 401) | **-368ms** | 2026-12-08 04:30:25 CST |

## 客户端一键导入配置

* **LobeChat 一键接入**：[点击直达并自动填充接口配置](https://chat-preview.lobehub.com/?settings=%7B%22keyVaults%22%3A%7B%22openai%22%3A%7B%22baseURL%22%3A%22https%3A%2F%2Fv1.apitokens.market%2Fv1%22%7D%7D%7D)
* **Cherry Studio / Chatbox 配置模板**：直接导入本仓库中的 [`configs/client-preset.json`](./configs/client-preset.json)
* **主文档与接入教程**：[查看完整中文配置指南](https://github.com/giorggios/apitokens-relay)

## 核心特性

* **兼容标准接口**：无缝接入 **Cursor**、**Cline**、**Roo Code**、**Cherry Studio**、**LobeChat**
* **按量计费不过期**：无月租捆绑，用多少扣多少，余额长期有效
* **支持加密支付自助充值**：无需海外银行卡，秒级到账，适合重度开发者与自动化脚本
