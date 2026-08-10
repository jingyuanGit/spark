# Apache Spark - 个人学习仓库

这个仓库是从 [apache/spark](https://github.com/apache/spark) fork 出来的，主要用于：

- 学习 Apache Spark 的架构设计和核心实现
- 分析 Spark 源码，理解各个模块的职责和交互
- 阅读和运行测试用例，加深对 Spark 行为的理解

## 项目结构概览

```
spark/
├── core/                  # Spark Core：RDD、调度、存储、网络等
├── sql/
│   ├── api/               # SQL 和 DataFrame 公开 API
│   ├── catalyst/          # Catalyst 优化器（分析器、优化器、计划生成）
│   ├── core/              # SQL 引擎核心（物理执行、WholeStageCodegen 等）
│   ├── hive/              # Hive 支持
│   ├── connect/           # Spark Connect 协议和实现
│   └── api/src/main/antlr4/  # ANTLR 语法定义（SqlBase.g4）
├── streaming/             # Structured Streaming
├── ml/                    # MLlib 机器学习
├── graphx/                # GraphX 图计算
├── resource-managers/     # YARN、Kubernetes 资源管理
├── python/                # PySpark
├── R/                     # SparkR
├── common/                # 公共工具类
├── launcher/              # SparkLauncher
├── repl/                  # Spark REPL
├── examples/              # 示例代码
└── docs/                  # 项目文档（Jekyll 站点）
```

## 源码阅读提示

- **入口点**：`SparkContext`（core）、`SparkSession`（sql/core）、`Dataset`（sql/core）是三个最核心的入口类
- **Catalyst 优化流程**：解析（`SqlBaseParser` / `AstBuilder`）→ 分析（`Analyzer`）→ 优化（`Optimizer`）→ 物理计划（`SparkPlanner`）→ 执行
- **SQL 执行**：`QueryExecution` 串联了整个 SQL 生命周期，是理解 SQL 引擎的好起点
- **物理算子**：`sql/core/src/main/scala/org/apache/spark/sql/execution/` 下的 `SparkPlan` 子类
- **代码生成**：`WholeStageCodegenExec` 和 `CodegenContext` 是 WholeStageCodegen 的核心
- **Spark Connect**：协议定义在 `sql/connect/common/src/main/protobuf/`，服务端入口 `SparkConnectService`

## 构建和测试

### 编译

使用 SBT 编译单个模块（比 Maven 快）：

```bash
# 编译主代码
build/sbt <module>/compile

# 编译测试代码
build/sbt <module>/Test/compile
```

模块名定义在 `project/SparkBuild.scala`，常见的如 `core`、`sql`、`catalyst`、`hive` 等。

### 运行测试

```bash
# 运行整个测试套件
build/sbt '<module>/testOnly *MySuite'

# 运行单个测试用例
build/sbt '<module>/testOnly *MySuite -- -z "test name"'

# 交互式 SBT（更快）
build/sbt
> project <module>
> testOnly *MySuite
```

### PySpark 测试

PySpark 测试需要先构建带 Hive 支持的 Spark：

```bash
build/sbt -Phive package
source .venv/bin/activate
python/run-tests --testnames pyspark.sql.tests.arrow.test_arrow
```

## Scala 测试基类

选择满足需求的最低基类：

| 测试范围 | 基类 | 说明 |
|---------|------|------|
| 纯 JVM/Scala（无 Spark SQL） | `SparkFunSuite` | core 工具类、RDD、网络等 |
| Catalyst 计划测试（无 `SparkSession`） | `PlanTest` | 分析器/优化器/计划规则测试 |
| SQL/DataFrame 测试（需 `SparkSession`） | `QueryTest` + `SharedSparkSession` | SQL 核心测试 |

## Python 测试基类

| 测试范围 | 基类 | 说明 |
|---------|------|------|
| RDD / SparkContext | `ReusedPySparkTestCase` | 共享 SparkContext |
| SQL / DataFrame | `ReusedSQLTestCase` | 共享 SparkSession，经典模式 |
| Spark Connect | `ReusedConnectTestCase` | Connect 模式 |

## 编码规范

- 避免在代码和注释中使用非 ASCII 字符
- 源码行宽不超过 100 字符
