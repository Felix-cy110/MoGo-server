# MoGo Server 开发规范

本规范适用于 `MoGo-server` 仓库的全部代码、配置、测试和文档。每次开始任务时，先阅读本文件，检查目标目录是否有更具体的规范，再查看现有实现、调用方、测试和工作区变更。

## 项目边界

- 首期只规划一个业务模块，即力扣面试辅助（`leetcode-interview`）。个人财务、投资管理、用户资料等功能继续在客户端运行，新业务确认后再创建独立模块。
- 本仓库独立构建、测试和部署 MoGo 服务端。MoGo 客户端保留离线能力，本机 C++ 核心、SQLite 和个人资料 JSON 仍由客户端仓库维护。
- 对接已有功能时，先核对 MoGo 的接口文档、实际请求与响应、错误码和测试样例。优先复用协议和行为用例，避免把客户端本地存储细节暴露为远程接口。
- 未明确要求时，不改变客户端离线行为，不自动上传本地资料、备份或密钥。服务端独立校验输入、身份和数据访问权限。

## 技术基线

| 用途 | 选型 | 约定 |
| --- | --- | --- |
| 开发语言与运行时 | Kotlin/JVM、JDK 21 | Kotlin 版本跟随 Spring Boot 管理，启用 Kotlin Spring 编译插件 |
| Web 服务 | Spring Boot 4.1.x、Spring MVC | 使用 Jackson Kotlin 模块处理 JSON，使用 Jakarta Validation 校验请求 |
| 构建与依赖 | Maven 3.9+ 多模块工程 | 根 `pom.xml` 统一管理版本，子模块显式声明所需依赖 |
| 数据访问 | PostgreSQL 17、MyBatis Spring Boot Starter 4.1.x | 使用 PostgreSQL JDBC 驱动，SQL 和结果映射归 Mapper 管理 |
| 数据库迁移 | Flyway | 使用 PostgreSQL 支持模块，迁移脚本与所属业务模块一起交付 |
| 自动化测试 | JUnit Jupiter、Spring Boot Test | 数据访问和迁移测试使用隔离的 PostgreSQL 实例 |

表中版本表示兼容系列。构建文件锁定具体正式版，避免动态版本。升级时核对 [MyBatis 兼容表](https://mybatis.org/spring-boot-starter/mybatis-spring-boot-autoconfigure/)，同步更新构建、测试和本规范。Spring Cloud 的接入时机与版本选择见下文。

## Maven 多模块架构

首期采用模块化单体。每个模块拥有独立的 `pom.xml`、源码、资源和测试，最终由一个 Spring Boot 进程运行。根 POM 使用 `packaging=pom`，通过 `modules` 聚合子模块，通过 `dependencyManagement` 和 `pluginManagement` 统一依赖与构建插件版本。目录名与 Maven `artifactId` 保持一致。

| 子模块 | 职责 | 允许依赖的仓库内模块 |
| --- | --- | --- |
| ServerCore（`server-core`） | 公共异常与错误响应、请求标识、通用校验、基础配置和无业务含义的工具 | 无 |
| LeetCodeInterview（`leetcode-interview`） | 力扣面试辅助的接口、业务规则、数据访问、任务、配置和测试 | `server-core` |
| ServerApp（`server-app`） | 提供 `MoGoServerApplication.kt`，负责启动、环境配置和装配启用的模块 | `server-core` 和启用的业务模块 |

- 首期仅 `server-app` 启用 Spring Boot 的 `repackage`，其他子模块产出普通 JAR。启动类放在 `com.mogo.server.app`，通过 `@Import` 引入各模块的配置入口，避免全仓扫描。业务模块与 ServerCore 均不得反向依赖启动模块。
- ServerCore 的根包为 `com.mogo.server.core`。只有脱离具体业务仍有明确用途的公共逻辑才放入其中。面试相关的 DTO、错误码、规则、Mapper、表和迁移均归 `leetcode-interview`，即使其他业务需要调用面试能力也保持原有归属。
- 新业务在仓库根目录新增同级 Maven 子模块，在根 POM 注册，由 `server-app` 显式引入并装配。移除该依赖及其装配后，其他模块应能独立构建和测试。禁止模块循环依赖。

## 模块内部分层

各业务模块独立采用下列分层。ServerCore 的公共能力也按相同职责归包，按需创建实际用到的层。禁止在仓库根目录集中放置所有业务的 Controller、Service 或 Mapper。下图以首期业务为例。

```text
leetcode-interview/
├── pom.xml
└── src/
    ├── main/kotlin/com/mogo/server/leetcode/interview/
    │   ├── controller/
    │   ├── dto/
    │   ├── service/
    │   │   └── impl/
    │   ├── mapper/
    │   ├── entity/
    │   ├── enums/
    │   ├── task/
    │   ├── config/
    │   └── utils/
    ├── main/resources/
    │   ├── mapper/leetcode-interview/
    │   └── db/migration/leetcode-interview/
    └── test/kotlin/com/mogo/server/leetcode/interview/
```

| 包 | 职责与约束 |
| --- | --- |
| `controller` | 解析 HTTP 请求、触发参数校验、调用 Service、映射响应。禁止直接调用 Mapper 或编写业务规则 |
| `dto` | 分离请求、响应和跨模块契约。对外接口不得直接收发数据库 Entity |
| `service` | 声明以业务用例命名的接口，例如 `InterviewService`，明确输入、结果和失败语义 |
| `service.impl` | 存放 `InterviewServiceImpl` 等实现，负责业务编排、业务校验和事务边界。调用方通过构造器注入接口 |
| `mapper` | 定义 MyBatis 数据访问接口，例如 `InterviewMapper`。复杂 SQL 放入本模块 `src/main/resources/mapper/<artifactId>/` 下的同名 XML |
| `entity` | 表达本模块的数据库记录和字段映射，例如 `InterviewEntity`，仅限模块内部使用 |
| `enums` | 按业务和用途分类管理枚举、稳定编码和常量，具体规则见下节 |
| `task` | 负责调度、分批和执行记录，调用同一套 Service 用例。设计多实例重复触发时的幂等或互斥机制 |
| `config` | 管理本模块的类型安全配置、Bean 装配和基础设施集成。通用配置归 ServerCore，环境参数由启动模块注入 |
| `utils` | 存放职责单一、无状态的工具方法和扩展函数。依赖数据库、网络或业务状态的逻辑留在相应服务中 |

模块内的调用方向为 `Controller / Task → Service 接口 → ServiceImpl → Mapper`。模块配置只扫描自身的组件和 Mapper，资源路径使用模块名隔离。业务模块之间通过公开契约协作，禁止直接引入彼此的实现模块。

## 编码、命名与常量

- 修改前搜索已有方法、校验器、查询、映射和测试。相同规则只维护一个实现，优先组合已有方法，避免复制逻辑或为单个调用引入通用框架。
- 保持高内聚、低耦合。一个类围绕一项明确职责组织，复杂规则可提取为能独立测试的业务对象。设计模式应解决具体问题，例如用策略模式封装可替换的算法，用适配器模式隔离外部服务。避免为尚不存在的变化增加抽象。
- Kotlin 优先使用 `val`、不可变集合和明确的可空类型，避免 `!!` 和无意义的可空默认值。使用构造器注入，避免在单例 Bean 中保存请求状态。
- 包名使用小写英文。类型和文件使用 `PascalCase`，函数和变量使用 `lowerCamelCase`，布尔值使用 `is`、`has`、`can` 等前缀。枚举项与编译期常量使用 `UPPER_SNAKE_CASE`，表和列使用 `lower_snake_case`。
- 用业务含义命名，例如 `InterviewController`、`InterviewResponse`。实现类统一采用 `XxxServiceImpl`，包路径写作 `service.impl`。避免 `Manager1`、`doIt`、`CommonUtils` 等难以判断职责的名称。
- **代码常量统一归入所属模块的 `enums` 包，按用途分别建文件。** 有限取值使用 `enum class`，例如 `InterviewStatus`、`InterviewErrorCode`。与某个枚举紧密相关的常量放入其 `companion object`，独立的编译期常量按用途在同包的 Kotlin `object` 中用 `const val` 声明，例如 `InterviewLimits.MAX_ANSWER_LENGTH`。无业务归属的通用常量放在 ServerCore 的 `com.mogo.server.core.enums`，避免大而全的 `Constants` 或 `CommonEnum`。
- 持久化和接口使用显式、稳定的 `code`，禁止依赖枚举序号、展示文案或可随重构变化的类名。对未知编码显式处理。部署地址、超时、密钥等可变配置通过 `@ConfigurationProperties` 或环境注入，禁止硬编码。
- 在公共契约、复杂业务规则、幂等判定、事务及并发边界、精度转换和不可逆迁移等关键处写简洁中文注释。说明原因、约束和例外，公共接口优先用 KDoc。行为变化时同步修正注释。

## 数据与接口

- 首期可共用 PostgreSQL 实例。每个需要持久化的业务模块独占一个 schema，例如 `leetcode_interview`。模块只操作自己的表，禁止跨模块直接读写、联表、建立外键或共享 Entity。需要其他模块的数据时使用其公开契约。
- 按模块配置 Flyway 的迁移位置 `classpath:db/migration/<artifactId>` 和默认 schema，各自在所属 schema 中维护迁移历史表，独立编号。禁止将所有模块的脚本交给同一次全局扫描。Mapper SQL 明确使用所属 schema，避免依赖共享连接上的可变搜索路径。
- PostgreSQL 结构变更使用 `V<版本>__<说明>.sql` 递增迁移。已应用的版本脚本保持不变，修正通过新增脚本完成。涉及已有数据时说明兼容方式、回填及失败恢复方案。
- SQL 参数使用 MyBatis 占位符绑定，例如 `#{interviewId}`。动态列名和排序字段使用受控映射，禁止直接拼接外部输入。使用数据库约束保证数据完整性，结合查询方式设计索引，避免逐条循环查询。
- 在 Service 实现的业务入口使用 `@Transactional` 管理写入事务，明确回滚条件，避免在数据库事务中等待远程调用。并发写入使用唯一约束、条件更新或合适的锁，避免仅凭先查后写保证唯一性。
- 区分业务日期和时间点，跨端传输明确时区。需要小数精度的业务使用 `BigDecimal` 和 `NUMERIC`，明确精度与舍入规则。若将来对接已有 `amountCents` 字段，沿用整数分，Kotlin 使用 `Long`，PostgreSQL 使用 `BIGINT`。
- HTTP 状态码表达请求结果，稳定的错误 `code` 供客户端国际化。通过统一异常处理映射错误，避免泄露 SQL、堆栈或敏感内容。接口变更同步维护契约文档、调用方和兼容性测试。
- 日志记录必要的请求标识、错误码和上下文。禁止提交真实凭据或在日志中输出令牌、密钥、完整个人资料、财务明细和备份内容。

## 跨模块协作与 Spring Cloud 演进

1. 首期只有力扣面试辅助一个业务模块，保持单进程部署。暂不创建额外的契约模块，也不引入 Spring Cloud、注册中心、网关或消息中间件。
2. 首次出现跨业务调用时，由提供方提取独立的 `<业务模块>-api` 普通 JAR，仅包含公开接口、契约 DTO 和稳定编码。例如其他业务需要面试能力时，双方依赖 `leetcode-interview-api`，由 `server-app` 装配本地实现。契约不得依赖实现模块、持久化框架或 Web 类型，也不放进 ServerCore。
3. 业务需要独立部署、扩缩容或故障隔离时，为该模块提供独立启动入口，随模块迁移其配置、任务、数据和迁移历史。原应用移除对应实现及任务，改由远程适配器实现同一契约，用契约测试验证本地与远程调用行为一致。
4. 接入时按 [Spring Cloud 官方兼容表](https://spring.io/projects/spring-cloud) 核对当前 Boot 版本，在父 POM 导入匹配的 `spring-cloud-dependencies` BOM。例如 Boot 4.1.x 可配合 Cloud 2025.1.x（从 2025.1.2 起）。按实际需求选择组件。

服务实例保持无状态。远程调用明确超时、错误映射、链路追踪和降级行为。仅对幂等操作进行有上限的自动重试。对可能重放的写请求，明确幂等键作用域、重复结果和同键不同载荷的冲突行为，任务与请求去重不得仅依赖 JVM 内存锁。

本地事务仅覆盖本模块的数据。跨模块流程明确一致性要求和失败恢复方式，按需采用事务发件箱、幂等消费或补偿机制。

## 验证与交付

- 按改动范围补充测试。业务规则覆盖正常、边界和失败路径，接口覆盖参数及错误码，数据库变更验证空库初始化和已有数据升级，幂等与并发逻辑验证重复请求或多实例竞争。
- Maven 工程建立后，优先使用 `./mvnw`，未提供 Wrapper 时使用 `mvn`。在根目录运行 `mvn -pl leetcode-interview -am verify` 可验证首期业务及其依赖。修改 ServerCore、父 POM、装配或模块间契约时运行全量 `mvn verify`，并通过启动测试检查模块装配。
- 纯文档变更检查路径、示例和约定一致性。交付时说明执行过的检查、结果和未验证项。
- 仅使用隔离的测试数据和数据库。调试结束后停止本次启动的服务、数据库和容器，释放占用的端口。保留用户已有进程和工作区改动。

## 任务分支与 Pull Request

- **每个有仓库变更的任务完成后，必须主动创建一个独立的 PR，包括纯文档和配置变更。** 同一任务的后续修订推送到原分支，更新已有 PR。
- 开始任务时从最新的远端默认分支创建独立分支，用户指定基准分支时按指定分支执行。验证后检查差异，只提交本次任务的变更，推送任务分支并创建 PR。未经用户要求，不自行合并。
- Git 提交与 PR 标题遵循 Conventional Commits。提交默认采用 `<type>: <中文说明>`，例如 `docs: 明确服务端分层与编码规范`。PR 标题可带 scope，标题说明和正文使用中文。破坏性变更使用 `!` 或 `BREAKING CHANGE:` 标记。
- PR 正文说明任务目标、主要变更和验证结果。修复类 PR 分别写明原始问题、根本原因、修复内容和验证结果，未确认的根因明确标注。
- 创建后核对目标分支和文件范围，在交付回复中附上 PR 链接。若推送或创建 PR 失败，明确说明阻塞原因、已完成步骤和待办事项。
