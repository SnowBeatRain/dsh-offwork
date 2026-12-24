# 1.2.7：放宽 Harness 版本要求

- Harness 版本要求由 `>=0.2.1-rc.5 <0.3.0-0 || 0.3.0-rc.1` 改为 `>=0.2.1-rc.5`。1.2.6 在 0.3.0-rc.2 及以后的 Harness 中会被插件管理器判定为不兼容；1.2.7 起后续版本无需等待插件更新。
- 0.3.0-rc.5 中插件用到的宿主包（`dsh-host-webserver`、`dsh-client-connection`、`dsh-client-ui-conversation`）代码与 0.3.0-rc.1 一致。
- 功能、设置和数据格式不变。设置读写仍限已授权的所有者；若未来 Harness 改动连接接口，设置接口返回 503，不影响宿主。

升级后请刷新所有已打开的 Harness 标签页。无需重新配置。
