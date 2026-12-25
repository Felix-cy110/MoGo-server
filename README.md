# MoGo Server

[MoGo](https://github.com/Felix-cy110/MoGo) 个人手机百宝箱的服务端。首期只规划**力扣面试辅助**一个业务模块。客户端保留离线能力，本机 C++ 核心、SQLite 和个人资料 JSON 仍由客户端仓库维护。

目前处于架构设计阶段，仓库尚未初始化 Maven 工程。以下是首期的工程结构和开发约定。

## 项目边界

- 服务端独立校验输入、身份和数据访问权限，不信任客户端传入的归属信息。
- 未明确要求时不改变客户端离线行为，不自动上传本地资料、备份或密钥。
- 对接已有功能时先核对 MoGo 的接口文档、实际请求与响应、错误码和测试样例，优先复用协议和行为用例，不把客户端本地存储细节暴露为远程接口。

## 技术基线

| 用途 | 选型 |
| --- | --- |
| 开发语言与运行时 | Kotlin/JVM、JDK 21 |
| Web 服务 | Spring Boot 4.1.x、Spring MVC、Jackson Kotlin 模块、Jakarta Validation |
| 构建与依赖 | Maven 3.9+ 多模块工程，根 `pom.xml` 集中管理版本 |
| 数据访问 | PostgreSQL 17、MyBatis Spring Boot Starter 4.1.x |
| 数据库迁移 | Flyway，各业务模块独立管理 PostgreSQL schema 和迁移历史 |
| 自动化测试 | JUnit Jupiter、Spring Boot Test，使用隔离的 PostgreSQL 实例 |

表中版本表示兼容系列，构建文件锁定具体正式版。

## Maven 多模块架构

首期将三个 Maven 子模块装配为一个 Spring Boot 应用，部署一个进程。每个模块有自己的 `pom.xml`、源码、资源和测试。

```text
MoGo-server/
├── pom.xml               # 父 POM，聚合模块并管理依赖与插件版本
├── server-core/          # ServerCore，公共逻辑与基础配置
├── leetcode-interview/   # 力扣面试辅助，首期唯一的业务模块
└── server-app/           # Spring Boot 启动与装配，生成可执行 JAR
```

依赖方向为 `server-app → leetcode-interview → server-core`，`server-app` 也直接引入 `server-core`。ServerCore 提供统一错误处理、请求标识和通用校验等能力，不依赖业务模块。面试规则、错误码、任务和数据均归力扣面试辅助模块所有。

每个业务模块内部独立设置 `controller`、`dto`、`service`、`service.impl`、`entity`、`mapper`、`enums`、`task`、`config` 和 `utils`。调用方向为 `Controller / Task → Service 接口 → ServiceImpl → Mapper`。完整目录及各层职责见 [开发规范](AGENTS.md#模块内部分层)。

### 新增业务与拆分服务

新业务在根目录增加同级 Maven 子模块，由 `server-app` 装配。业务之间需要协作时，提供方将公开接口和契约 DTO 提取为独立的 `-api` 模块，先在进程内调用。各模块独立管理数据，禁止跨模块直接读写表。

当某个业务需要独立部署或扩缩容时，为该模块增加独立启动入口，迁移其任务和数据。调用方通过远程适配器沿用原有契约，再按需接入 Spring Cloud。首期无需部署额外的分布式基础设施。

## 开发

- 工程建立后，在根目录执行 `mvn -pl leetcode-interview -am verify` 验证力扣面试辅助及其依赖，执行 `mvn verify` 验证全部模块。提供 Maven Wrapper 后优先使用 `./mvnw`。
- 数据库迁移脚本置于所属模块的 `src/main/resources/db/migration/<artifactId>/`，按 `V<版本>__<说明>.sql` 独立递增。测试只使用隔离的数据和数据库。
- 部署地址、超时、密钥等通过 `@ConfigurationProperties` 或环境注入，不硬编码、不入库。

## 参与贡献

欢迎提交 Issue 和 Pull Request。开始前请阅读 [贡献指南](CONTRIBUTING.md) 与 [开发规范](AGENTS.md)。提交与 PR 标题遵循 Conventional Commits，每个任务使用独立分支和独立 PR，修复类 PR 需写明原始问题、根本原因、修复内容和验证结果。安全问题请按 [SECURITY.md](SECURITY.md) 私密报告。

## 许可证

本项目采用 [MIT 许可证](LICENSE)。
