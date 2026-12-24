# MoGo Server

[MoGo](https://github.com/Felix-cy110/MoGo) 个人手机百宝箱的服务端。本仓库独立构建、测试和部署服务端能力；客户端保留离线能力，本机 C++ 核心、SQLite 和个人资料 JSON 仍由客户端仓库维护。

## 项目边界

- 服务端独立校验输入、身份和数据访问权限，不信任客户端传入的归属信息。
- 未明确要求时不改变客户端离线行为，不自动上传本地资料、备份或密钥。
- 对接已有功能时先核对 MoGo 的接口文档、实际请求与响应、错误码和测试样例，优先复用协议和行为用例，不把客户端本地存储细节暴露为远程接口。

## 技术基线

| 用途 | 选型 |
| --- | --- |
| 开发语言与运行时 | Kotlin/JVM、JDK 21 |
| Web 服务 | Spring Boot 4.1.x、Spring MVC、Jackson Kotlin 模块、Jakarta Validation |
| 构建与依赖 | Maven 3.9+，根 `pom.xml` 集中管理版本 |
| 数据访问 | PostgreSQL 17、MyBatis Spring Boot Starter 4.1.x |
| 数据库迁移 | Flyway，脚本位于 `src/main/resources/db/migration` |
| 自动化测试 | JUnit Jupiter、Spring Boot Test，使用隔离的 PostgreSQL 实例 |

表中版本表示兼容系列，构建文件锁定具体正式版。初期采用模块化单体架构，根包为 `com.mogo.server`，按业务模块划分并在模块内分层；出现独立部署或故障隔离需求时再沿业务模块向分布式演进。

## 目录结构

```text
src/main/kotlin/com/mogo/server/
├── MoGoServerApplication.kt
├── config/          # 全局配置与 Bean 装配
├── common/          # 确实跨模块复用且无业务归属的能力
└── <业务模块>/       # 例如 finance
    ├── controller/  # 解析请求、触发校验、调用 Service、映射响应
    ├── dto/         # 请求、响应与跨模块契约
    ├── service/     # 业务用例接口与 impl 实现
    ├── mapper/      # MyBatis 数据访问接口
    ├── entity/      # 模块内部数据库记录映射
    ├── enums/       # 枚举、稳定编码与常量
    ├── task/        # 调度与执行记录
    ├── config/
    └── utils/
```

调用方向为 `Controller / Task → Service 接口 → ServiceImpl → Mapper`。跨模块调用只使用对方公开的 Service 接口和契约 DTO。完整分层、命名、常量、数据与接口约定见 [AGENTS.md](AGENTS.md)。

## 开发

Maven 工程尚未建立。工程建立后按以下约定开发与验证：

- 环境：JDK 21、Maven 3.9+、本地或容器化的 PostgreSQL 17。
- 结构变更使用 `V<版本>__<说明>.sql` 递增迁移，已应用的脚本保持不变，修正通过新增脚本完成。
- 验证优先使用 `./mvnw verify`，未提供 Wrapper 时使用 `mvn verify`；测试只使用隔离的数据和数据库。
- 部署地址、超时、密钥等通过 `@ConfigurationProperties` 或环境注入，不硬编码、不入库。

## 参与贡献

欢迎提交 Issue 和 Pull Request。开始前请阅读 [贡献指南](CONTRIBUTING.md) 与 [开发规范](AGENTS.md)：提交与 PR 标题遵循 Conventional Commits，每个任务使用独立分支和独立 PR，修复类 PR 需写明原始问题、根本原因、修复内容和验证结果。安全问题请按 [SECURITY.md](SECURITY.md) 私密报告。

## 许可证

本项目采用 [MIT 许可证](LICENSE)。
