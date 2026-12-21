# KeJian.Core.Api

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

科健企业官网的新版后端，基于 ASP.NET Core 3.1。提供新闻、工程案例、团队、招聘和文件上传等接口，使用 EF Core 管理 MySQL 表结构，使用 JWT 做身份认证。

[前端 Shkjem](https://github.com/ifzc/Shkjem) · [接口控制器](./src/KeJian.Core.Api/Controllers) · [数据库迁移](./src/KeJian.Core.EntityFramework/Migrations)

## 在本地运行

准备 .NET Core 3.1 SDK、MySQL 和同一代的 `dotnet-ef`。项目依赖的 .NET Core 3.1 已停止支持，建议在隔离的开发环境中运行。以下命令从仓库根目录执行。

### 1. 配置独立的开发库

在 MySQL 中创建空库 `kejian_dev`，给开发账号授予该库的建表和读写权限。在 `src/KeJian.Core.Api/appsettings.demo.json` 写入以下配置，替换账号、密码和签名密钥。密钥使用独立生成的随机值，建议至少 32 字节。

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=kejian_dev;User ID=YOUR_USER;Password=YOUR_PASSWORD;CharSet=utf8mb4"
  },
  "JwtSecurityOption": {
    "SigningKey": "REPLACE_WITH_A_RANDOM_LOCAL_SECRET"
  }
}
```

[启动配置](./src/KeJian.Core.Api/Properties/launchSettings.json) 使用小写 `demo`，区分大小写的文件系统上请保持一致。该文件已被 Git 忽略，请勿提交真实配置。

### 2. 应用已有迁移

```powershell
dotnet restore KeJian.Core.Api.sln
# 仅在未安装 dotnet-ef 时执行下一行
dotnet tool install --global dotnet-ef --version 3.1.5
$env:ASPNETCORE_ENVIRONMENT = "demo"
dotnet ef database update --project src/KeJian.Core.EntityFramework --startup-project src/KeJian.Core.Api
```

仓库已有初始迁移。使用上述命令建表即可，无需再生成 `Initial` 或重复导入 [TableSql.sql](./TableSql.sql)。如需先审阅 SQL，可把命令中的 `database update` 换成 `migrations script`。

### 3. 验证接口

```sh
dotnet run --project src/KeJian.Core.Api --launch-profile demo
```

打开 [Swagger](http://localhost:5001/swagger)，执行 [GET /api/News](http://localhost:5001/api/News)。空库可能返回空列表。若文档能打开但列表请求失败，先核对连接串、数据库权限和迁移记录。

## 从新闻接口读懂项目

从 [NewsController](./src/KeJian.Core.Api/Controllers/NewsController.cs) 的 `GetAsync` 进入 [应用层](./src/KeJian.Core.Application)，在 [领域层](./src/KeJian.Core.Domain) 查看模型，最后对照 [数据访问层](./src/KeJian.Core.EntityFramework) 的映射。Swagger 等公共扩展在 [Library](./src/KeJian.Core.Library)。

与 Shkjem 联调时请逐项比对路由。Shkjem 部分组件保留的旧上传地址为 `api/UpLoad/UploadImage`，当前 [FileController](./src/KeJian.Core.Api/Controllers/FileController.cs) 提供 `api/File/UploadingFormFile` 和 `api/File/UploadingStream`，还需核对表单字段与返回格式。

## 参与开发

提交接口变更时请附可复现的请求、预期响应和验证结果。修改实体时请一并检查迁移脚本，避免在 Issue 中粘贴连接串、令牌或真实用户数据。

## 开源协议

本项目代码采用 [MIT 许可证](./LICENSE)。
