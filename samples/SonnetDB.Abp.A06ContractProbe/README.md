# A06 非 JSON 合同探测

使用根目录固定的公开 NuGet 依赖，通过独立小模型验证 A06 的关系数据库合同。历史结果和 SonnetDB issue 对应关系见 [缺口分析](../../docs/issues/A06-sonnetdb-gap-analysis.md)。完整 ABP 模块、应用 HTTP 和真实 Server 按各自入口验证。

```powershell
dotnet restore SonnetDB.Abp.slnx
dotnet build samples/SonnetDB.Abp.A06ContractProbe -c Release --no-restore
./eng/Test-A06Contracts.ps1 -Cases @('crud') -TimeoutSeconds 90
./eng/Test-A06Contracts.ps1 -Cases @('contains-percent','binary-key','named-foreign-key','idempotent-script') -TimeoutSeconds 300
```

只用 PowerShell 7。先运行两个 CRUD 的小型检查再扩展；脚本最多两个 Provider、18 个场景，总墙钟最长 900 秒，每个命令 40 秒、程序 25 秒取消预算。每次使用新 label，原失败回执不覆盖。每个场景创建 GUID 标记目录，DbContext 释放后核验归属并回收；进程身份与清理由 Invoke-CheckedCommand 记录。

直接运行时接受 `Sqlite|SonnetDB` 和一个场景。退出 0 表示合同通过，1 表示失败，2 表示参数错误。`history` 验证迁移历史表操作。`idempotent-script` 验证两种幂等脚本生成选项都明确被拒绝，并在两个独立库分别执行普通迁移脚本和两次连续 `MigrateAsync`，核对迁移历史。`requires-new` 验证两个连接的独立事务。SQLite 对照曾记录独立写事务和跨偏移时间比较的限制。

日志、数据库、bin/obj 均为忽略的本地验证产物，不提交。样例不声明 Native AOT 支持。
