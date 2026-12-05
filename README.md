# lingshu-hotupdate

灵枢车机 Git 热更新源（公开只读）。

- 清单：`https://raw.githubusercontent.com/2825838678/lingshu-hotupdate/main/update.json`
- 当前清单：播放器 3.2.65 / versionCode 147，Web 包 v5（`2026.12.05-3.2.65-git1`）
- 车机端 `HotUpdateManager` / `WebPackUpdater` 已默认切到这个 raw 地址；旧的坚果云 WebDAV 配置会自动迁移。
- Web 包先由 CDN 托管；仓库同时支持 `.b64` 文本包（`webBase64=true` 或 URL 以 `.b64` 结尾），便于后续把二进制包直接放进 Git。
- 诊断日志写入 `diag/diag-<hash>.zip` 需要车机端配置 fine-grained token（本仓库 Contents: Read and write）；不要把 token 提交进仓库。
