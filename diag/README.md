# 诊断日志目录

车机端 `DiagnosticsUploader` 会把诊断包写到：`diag/diag-<设备哈希>.zip`。

写入需要车机端配置 fine-grained token（本仓库 `Contents: Read and write`），token 不会提交到仓库，也不会硬编码进 APK。

诊断包只含版本、权限、U 盘卷、采音通路、缓存/内存和两份有界日志；不含音频、歌词正文、歌单、文件名或用户文件。
