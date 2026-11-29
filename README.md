# SonnetDB.Abp

SonnetDB 的独立 ABP 集成仓库。首期提供 EF Core 适配模块，应用继续使用 ABP 的 DbContext、默认仓储、工作单元与数据过滤。

首期本地接线已实现。八项真实数据库集成测试通过，控制台样例可以使用 ABP 标准仓储写入和读取。测试结果与支持范围见 [兼容性记录](docs/compatibility.md)。本仓库适配层采用 [MIT 许可证](LICENSE)，导入的官方示例附有各自的上游许可证。

当前主线为官方完整应用与九模型适配。A06 已接入 ABP 11 和 NuGet.org 的 SonnetDB 5.2.0。BookStore 使用标准 EF 迁移、账户 HTTP 和真实 Passkey 存储验证本地关系型接入，并保留 PostgreSQL 基线与 SQLite 局部对照。当前验收范围见 [BookStore Demo](samples/BookStore/DEMO.md) 和 [ROADMAP](ROADMAP.md)。

第一批 [13 个官方示例](samples/README.md) 已全部纳入仓库，先导入、后逐个迁移；新增的 12 项保留完整原始源码与许可证，尚未构建/运行或纳入根解决方案。路线图分别记录源码导入与 SonnetDB 迁移状态，完整迁移验收目前为 0/13。

## 固定版本

| 组件 | 版本 |
| --- | --- |
| .NET | 11，SDK 11.0.100 起 |
| ABP | 11.0.0 |
| EF Core | 11.0.0 |
| SonnetDB.EntityFrameworkCore | 5.2.0，NuGet.org 稳定版 |
| BookStore LeptonX Lite | 6.0.0，NuGet 与 npm |

本仓库不依赖旁边 SonnetDB 的源码或未提交改动。通用引擎和 Provider 修复回 [SonnetDB](https://github.com/IoTSharp/SonnetDB) 单独处理。

## 接入

```sh
dotnet add package SonnetDB.Abp.EntityFrameworkCore --version 0.1.0
```

[NuGet.org 包页面](https://www.nuget.org/packages/SonnetDB.Abp.EntityFrameworkCore/0.1.0)

在应用的 EF Core 模块添加依赖：

```csharp
[DependsOn(typeof(SonnetDbAbpEntityFrameworkCoreModule))]
public class MyEntityFrameworkCoreModule : AbpModule
{
    public override void ConfigureServices(ServiceConfigurationContext context)
    {
        context.Services.AddAbpDbContext<MyDbContext>(options =>
            options.AddDefaultRepositories());
        Configure<AbpDbContextOptions>(options => options.UseSonnetDB());
    }
}
```

`UseSonnetDB` 位于 `Volo.Abp.EntityFrameworkCore` 命名空间，模块位于 `SonnetDB.Abp.EntityFrameworkCore`。也可使用 `options.UseSonnetDB<MyDbContext>()` 只配置指定上下文。

连接字符串沿用 ABP 的 `ConnectionStrings:Default`，例如 `Data Source=./app-data`。适配层使用 ABP 已解析的连接串，并优先复用工作单元传入的 `ExistingConnection`；不自行解析租户或选择数据库。

## 构建与样例

```sh
dotnet restore SonnetDB.Abp.slnx
dotnet build SonnetDB.Abp.slnx -c Release --no-restore
dotnet test SonnetDB.Abp.slnx -c Release --no-build --no-restore
dotnet run --project samples/SonnetDB.Abp.Sample -c Release -- ./demo-data
```

样例是真实本地数据库和 ABP `IRepository` 的控制台旅程：建立新库、事务写入、重新读取。它使用 `EnsureCreated`，不是 migrations 示范；每次运行添加一个设备。Windows 可通过 `eng/Invoke-CheckedCommand.ps1` 进行带超时和进程身份记录的验证，日志保存在忽略的 `artifacts/checks/`。

样例和测试使用 ABP 标准 Autofac 集成，以支持 DbContext 的属性注入和仓储拦截；适配包本身不强制替换应用的 DI 容器。

## 边界

- 首期以本地嵌入式关系存储为验收对象。远程 Server、独立租户数据库、全部 ABP 内置模块及故障恢复各有独立验收项。
- ABP Identity、Permission/Setting Management、OpenIddict 的支持需真实模块测试，不从 ASP.NET Core Identity 或仓储测试推导。
- 不将关系工作单元扩展为跨库、跨模型的原子事务；时序、向量、文档等能力后续单独集成。
- ABP/EF Core 集成使用运行时模型，不声明 Native AOT 兼容。
- GitHub Actions 根据匹配项目版本的 Git tag 进入发布作业，需要 NuGet Trusted Publishing 授权。0.1.0 由 NuGet Gallery 接收了主分支 CI 生成的包。

项目布局与下一步见 [ROADMAP](ROADMAP.md)、[架构决策](docs/architecture.md) 和 [HANDOFF](HANDOFF.md)。
