# SonnetDB.Abp.EntityFrameworkCore

SonnetDB 的 ABP EF Core 适配层，目标框架为 `net11.0`，基线为 ABP 11.0.0、EF Core 11.0.0 和 NuGet.org 的 SonnetDB.EntityFrameworkCore 5.2.0。

在应用的 EntityFrameworkCore 模块声明对 SonnetDbAbpEntityFrameworkCoreModule 的依赖，通过 Configure<AbpDbContextOptions>(options => options.UseSonnetDB()) 选择 Provider。连接字符串仍由 ABP 的连接解析器负责；工作单元已有连接优先复用。

首个发布候选覆盖嵌入式关系存储。完整支持范围见项目仓库的兼容性记录。ABP 和 EF Core 的运行时模型依赖常规 .NET 执行环境。
