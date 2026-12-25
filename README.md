# lingshu-hotupdate

灵枢车机 Git 热更新源（公开只读）。

## 当前使用的清单（读取地址不变）

| 清单 | 地址 | 读取方 |
| --- | --- | --- |
| player-update.json | `https://raw.githubusercontent.com/2825838678/lingshu-hotupdate/refs/heads/main/player-update.json` | 宿主 `HotUpdateManager`（player / vehicle / reshub / clustertheme 四车道） |
| resource-update.json | `https://raw.githubusercontent.com/2825838678/lingshu-hotupdate/refs/heads/main/resource-update.json` | reshub `ResourceEngine`（仪表主题资源包） |
| resource-update_delta_demo.json | `https://raw.githubusercontent.com/2825838678/lingshu-hotupdate/refs/heads/main/resource-update_delta_demo.json` | 手动填地址，用于差异热更演示 |

## 二进制长期托管

GitHub Release `hotupdate-20261225`：下载前缀
`https://github.com/2825838678/lingshu-hotupdate/releases/download/hotupdate-20261225/`

清单里的 `apkUrl` / `packUrl` 全部指向该 Release，已不再使用 aka.doubaocdn.com 短期签名链接；文件大小与 sha256 与清单一致，下载后按清单 sha256 校验。

## 变更记录

- 2026-12-25：6 条 aka 短链迁至 Release `hotupdate-20261225`（player 5.1.100 / vehicle 1.0.0-r3 / reshub 1.0.2 / clustertheme 1.0.3 / 主题资源包 1.2.1 / 差异演示包 1.3.0-delta-demo）。
- 2026-12-25：清理已失效的旧版 `update.json`（Folia 3.4.38 旧清单，其 aka 链接已 404，当前宿主不再读取该文件）。

## 说明

- 诊断日志写入 `diag/diag-<hash>.zip` 需要车机端配置 fine-grained token（本仓库 Contents: Read and write）；不要把 token 提交进仓库。
