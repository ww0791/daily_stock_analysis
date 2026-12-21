# GitHub Actions 使用与维护说明

本仓库（fork）的每日股票分析由 `.github/workflows/00-daily-analysis.yml`（工作流名称：**每日股票分析**）执行。

## 当前配置

| 项目 | 位置 | 值 |
|------|------|----|
| 自选股 | Repository secret `STOCK_LIST` | `002050,000831,600760`（三花智控、中国稀土、中航沈飞） |
| AI 模型 | Repository variable `LITELLM_MODEL` | `deepseek/deepseek-chat` |
| DeepSeek Key | Repository secret `DEEPSEEK_API_KEY` | 已配置 |
| 推送 | Feishu App Bot | secrets：`FEISHU_APP_ID`、`FEISHU_APP_SECRET`；variables：`FEISHU_CHAT_ID`、`FEISHU_RECEIVE_ID_TYPE=chat_id` |
| 通知路由 | Repository variable `NOTIFICATION_REPORT_CHANNELS` | `feishu` |

## 运行方式

- 定时：每个工作日北京时间 18:00（UTC 10:00）自动运行；非交易日自动跳过。
- 手动：`Actions` → `每日股票分析` → `Run workflow`。
  - `mode`：`full`（个股 + 大盘复盘）、`stocks-only`、`market-only`
  - `force_run`：勾选后跳过交易日检查，周末也能测试
- 报告：运行完成后可在该次 run 的 Artifacts 中下载 `analysis-reports-*`（含 `report_YYYYMMDD.md`、`market_review_YYYYMMDD.md` 和日志）。

## 维护注意

1. **避免重复运行**：`Free Daily Stock Analysis` 是早期自定义的旧工作流，已停用，请不要再启用；使用官方 `每日股票分析` 即可。
2. **60 天自动停用**：GitHub 规定「公开仓库 60 天无仓库活动时，自动禁用所有 scheduled workflow」（Actions 中会显示 `disabled_inactivity`）。定时运行本身不算仓库活动。处理方式：
   - 在 Actions 里重新点击启用（`gh workflow enable "每日股票分析"`），**并推一个提交**重置计时；
   - 或定期点一次 `Sync fork`（会产生提交）；
   - 长期方案：加一个定时提交时间戳的 keepalive workflow（需要 workflow 写权限）。
3. 免费行情源（东财等）在 GitHub 运行器 IP 上经常限流/断开，程序会自动回退到腾讯、新浪等来源，属于正常现象；跑完看报告是否生成、飞书是否收到即可。
