# MoGo Server 开发规范

本规范适用于 `MoGo-server` 仓库的全部代码、配置、测试和文档。每次开始任务时，先阅读本文件，检查目标目录是否有更具体的规范，再查看现有实现、调用方、测试和工作区变更。

## 项目边界

- 本仓库独立构建、测试和部署 MoGo 服务端。MoGo 客户端保留离线能力，本机 C++ 核心、SQLite 和个人资料 JSON 仍由客户端仓库维护。
- 对接已有功能时，先核对 MoGo 的接口文档、实际请求与响应、错误码和测试样例。优先复用协议和行为用例，避免把客户端本地存储细节暴露为远程接口。
- 未明确要求时，不改变客户端离线行为，不自动上传本地资料、备份或密钥。服务端独立校验输入、身份和数据访问权限。

## 技术基线

| 用途 | 选型 | 约定 |
| --- | --- | --- |
| 开发语言与运行时 | Kotlin/JVM、JDK 21 | Kotlin 版本跟随 Spring Boot 管理，启用 Kotlin Spring 编译插件 |
| Web 服务 | Spring Boot 4.1.x、Spring MVC | 使用 Jackson Kotlin 模块处理 JSON，使用 Jakarta Validation 校验请求 |
| 构建与依赖 | Maven 3.9+ | 在根 `pom.xml` 集中管理版本，优先使用 Spring Boot Parent 或 BOM |
| 数据访问 | PostgreSQL 17、MyBatis Spring Boot Starter 4.1.x | 使用 PostgreSQL JDBC 驱动，SQL 和结果映射归 Mapper 管理 |
| 数据库迁移 | Flyway | 使用 PostgreSQL 支持模块，迁移脚本放入 `src/main/resources/db/migration` |
| 自动化测试 | JUnit Jupiter、Spring Boot Test | 数据访问和迁移测试使用隔离的 PostgreSQL 实例 |

表中版本表示兼容系列。构建文件锁定具体正式版，避免动态版本。升级时核对 [MyBatis 兼容表](https://mybatis.org/spring-boot-starter/mybatis-spring-boot-autoconfigure/) 和 [Spring Cloud 兼容表](https://spring.io/projects/spring-cloud)，同步更新构建、测试和本规范。Spring Boot 4.1.x 对应 Spring Cloud 2026.0.x，实际接入时再按当时的 Boot 版本选用 `spring-cloud-dependencies` BOM。

## 模块与分层

初期采用模块化单体架构，使用单个 Maven 应用，按业务划分模块，模块内部再分层。根包为 `com.mogo.server`。下图以财务模块举例，目录按实际功能创建，避免生成空类和空接口。

```text
src/main/kotlin/com/mogo/server/
├── MoGoServerApplication.kt
├── config/
├── common/
│   ├── enums/
│   ├── exception/
│   └── utils/
└── finance/
    ├── controller/
    ├── dto/
    ├── service/
    │   └── impl/
    ├── mapper/
    ├── entity/
    ├── enums/
    ├── task/
    ├── config/
    └── utils/
```

| 包 | 职责与约束 |
| --- | --- |
| `controller` | 解析 HTTP 请求、触发参数校验、调用 Service、映射响应。禁止直接调用 Mapper 或编写业务规则 |
| `dto` | 分离请求、响应和跨模块契约。对外接口不得直接收发数据库 Entity |
| `service` | 声明以业务用例命名的接口，例如 `ExpenseService`，明确输入、结果和失败语义 |
| `service.impl` | 存放 `ExpenseServiceImpl` 等实现，负责业务编排、业务校验和事务边界。调用方通过构造器注入接口 |
| `mapper` | 定义 MyBatis 数据访问接口，例如 `ExpenseMapper`。复杂 SQL 放入 `src/main/resources/mapper/<业务模块>/` 下的同名 XML |
| `entity` | 表达本模块的数据库记录和字段映射，例如 `ExpenseEntity`，仅限模块内部使用 |
| `enums` | 按业务和用途分类管理枚举、稳定编码和常量，具体规则见下节 |
| `task` | 负责调度、分批和执行记录，调用同一套 Service 用例。设计多实例重复触发时的幂等或互斥机制 |
| `config` | 管理类型安全配置、Bean 装配和基础设施集成。全局配置放根包，专属配置放所属模块 |
| `utils` | 存放职责单一、无状态的工具方法和扩展函数。依赖数据库、网络或业务状态的逻辑留在相应服务中 |

调用方向为 `Controller / Task → Service 接口 → ServiceImpl → Mapper`。每个模块管理自己的表。跨模块调用使用对方公开的 Service 接口和契约 DTO，禁止依赖对方的实现类、Mapper、Entity 或直接跨模块读写表。仅将确实跨模块复用且无业务归属的代码提取到 `common`，保持依赖单向、无环。

## 编码、命名与常量

- 修改前搜索已有方法、校验器、查询、映射和测试。相同规则只维护一个实现，优先组合已有方法，避免复制逻辑或为单个调用引入通用框架。
- 保持高内聚、低耦合。一个类围绕一项明确职责组织，复杂规则可提取为能独立测试的业务对象。设计模式应解决具体问题，例如用策略模式封装可替换的算法，用适配器模式隔离外部服务。避免为尚不存在的变化增加抽象。
- Kotlin 优先使用 `val`、不可变集合和明确的可空类型，避免 `!!` 和无意义的可空默认值。使用构造器注入，避免在单例 Bean 中保存请求状态。
- 包名使用小写英文。类型和文件使用 `PascalCase`，函数和变量使用 `lowerCamelCase`，布尔值使用 `is`、`has`、`can` 等前缀。枚举项与编译期常量使用 `UPPER_SNAKE_CASE`，表和列使用 `lower_snake_case`。
- 用业务含义命名，例如 `CreateExpenseRequest`、`ExpenseResponse`、`createExpense`。实现类统一采用 `XxxServiceImpl`，包路径写作 `service.impl`。避免 `Manager1`、`doIt`、`CommonUtils` 等难以判断职责的名称。
- **代码常量统一归入所属模块的 `enums` 包，按用途分别建文件。** 有限取值使用 `enum class`，例如 `ExpenseStatus`、`FinanceErrorCode`。与某个枚举紧密相关的常量放入其 `companion object`，独立的编译期常量按用途在同包的 Kotlin `object` 中用 `const val` 声明，例如 `ExpenseLimits.MAX_NOTE_LENGTH`。跨模块通用常量放 `common.enums`，避免大而全的 `Constants` 或 `CommonEnum`。
- 持久化和接口使用显式、稳定的 `code`，禁止依赖枚举序号、展示文案或可随重构变化的类名。对未知编码显式处理。部署地址、超时、密钥等可变配置通过 `@ConfigurationProperties` 或环境注入，禁止硬编码。
- 在公共契约、复杂业务规则、幂等判定、事务及并发边界、精度转换和不可逆迁移等关键处写简洁中文注释。说明原因、约束和例外，公共接口优先用 KDoc。行为变化时同步修正注释。

## 数据与接口

- PostgreSQL 结构变更使用 `V<版本>__<说明>.sql` 递增迁移。已应用的版本脚本保持不变，修正通过新增脚本完成。涉及已有数据时说明兼容方式、回填及失败恢复方案。
- SQL 参数使用 MyBatis 占位符绑定，例如 `#{expenseId}`。动态列名和排序字段使用受控映射，禁止直接拼接外部输入。使用数据库约束保证数据完整性，结合查询方式设计索引，避免逐条循环查询。
- 在 Service 实现的业务入口使用 `@Transactional` 管理写入事务，明确回滚条件，避免在数据库事务中等待远程调用。并发写入使用唯一约束、条件更新或合适的锁，避免仅凭先查后写保证唯一性。
- 对接 MoGo 现有消费、预算等 `amountCents` 字段时，以整数分传输和存储，Kotlin 使用 `Long`，PostgreSQL 使用 `BIGINT`。需要小数精度的业务使用 `BigDecimal` 和 `NUMERIC`，明确精度与舍入规则。区分业务日期和时间点，跨端传输明确时区。
- HTTP 状态码表达请求结果，稳定的错误 `code` 供客户端国际化。通过统一异常处理映射错误，避免泄露 SQL、堆栈或敏感内容。接口变更同步维护契约文档、调用方和兼容性测试。
- 日志记录必要的请求标识、错误码和上下文。禁止提交真实凭据或在日志中输出令牌、密钥、完整个人资料、财务明细和备份内容。

## 向分布式演进

- 先保持模块边界清晰和服务实例无状态。出现独立部署、独立扩缩容或故障隔离需求时，沿业务模块拆分。根据实际需求引入 Spring Cloud 组件，避免提前依赖网关、注册中心或消息中间件。
- 拆分时保留调用方依赖的业务接口，通过适配器接入远程调用。明确超时、错误映射、链路追踪和降级行为。自动重试须有次数上限，并确认操作具备幂等性。
- 对可能重放的写请求，明确幂等键的作用域、重复请求结果及相同键不同载荷的冲突行为。例如消费写入可沿用 `clientRequestId`，结合数据归属范围和数据库唯一约束防止重复记账。
- 本地事务只覆盖本服务的数据。跨服务流程明确一致性要求和失败恢复方式，按需采用事务发件箱、幂等消费或补偿机制。任务和请求去重不得仅依赖 JVM 内存锁。

## 验证与交付

- 按改动范围补充测试。业务规则覆盖正常、边界和失败路径，接口覆盖参数及错误码，数据库变更验证空库初始化和已有数据升级，幂等与并发逻辑验证重复请求或多实例竞争。
- Maven 工程建立后，优先使用 `./mvnw verify`，未提供 Wrapper 时使用 `mvn verify`。纯文档变更检查路径、示例和约定一致性。交付时说明执行过的检查、结果和未验证项。
- 仅使用隔离的测试数据和数据库。调试结束后停止本次启动的服务、数据库和容器，释放占用的端口。保留用户已有进程和工作区改动。

## 任务分支与 Pull Request

- **每个有仓库变更的任务完成后，必须主动创建一个独立的 PR，包括纯文档和配置变更。** 同一任务的后续修订推送到原分支，更新已有 PR。
- 开始任务时从最新的远端默认分支创建独立分支，用户指定基准分支时按指定分支执行。验证后检查差异，只提交本次任务的变更，推送任务分支并创建 PR。未经用户要求，不自行合并。
- Git 提交与 PR 标题遵循 Conventional Commits。提交默认采用 `<type>: <中文说明>`，例如 `docs: 明确服务端分层与编码规范`。PR 标题可带 scope，标题说明和正文使用中文。破坏性变更使用 `!` 或 `BREAKING CHANGE:` 标记。
- PR 正文说明任务目标、主要变更和验证结果。修复类 PR 分别写明原始问题、根本原因、修复内容和验证结果，未确认的根因明确标注。
- 创建后核对目标分支和文件范围，在交付回复中附上 PR 链接。若推送或创建 PR 失败，明确说明阻塞原因、已完成步骤和待办事项。
