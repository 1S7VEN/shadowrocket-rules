# Shadowrocket Rules

Shadowrocket 模块规则（公开直连规则，支持 URL 订阅更新）。

## 模块列表

### 飞书直连（Feishu Direct）

- 模块文件：`feishu-direct.sgmodule`
- 订阅更新链接（Raw URL）：
  `https://raw.githubusercontent.com/1S7VEN/shadowrocket-rules/main/feishu-direct.sgmodule`
- 作用：强制飞书与 Lark API、OAuth、长连接及图片资源域名走 `DIRECT` 直连，避免代理导致的 TLS 握手异常。

## Shadowrocket 导入方式

1. 打开 Shadowrocket「配置 → 模块」，点击右上角 `+`。
2. 在「从给定的 URL 下载配置...」填入上方 Raw URL 后点击「下载」。
3. 勾选启用「飞书直连（Feishu Direct）」，后续可通过「更新模块」拉取规则更新。
