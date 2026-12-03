# 变更说明（Change Log）

> 本文档记录 Spring-Kapcb 学习仓库在 2026-12-01 至 2026-12-03 期间进行的一次系统性工程治理，共 **13 个提交**。
>
> 治理主线：**根 POM 化 → 全量编译修复 → 死代码清理 → 面向「公开教学」的门面优化 → 收尾**。

---

## 一、概述

本次治理从「构建结构」切入，逐步延伸到「代码质量」与「仓库门面」，最终达成以下目标：

| 维度 | 治理前 | 治理后 |
|---|---|---|
| 构建结构 | 88 个模块各自独立 `pom.xml`，无统一版本管理，依赖版本漂移 | 根聚合父 POM + `dependencyManagement` 集中托管 73 个依赖 |
| 编译状态 | 7 个模块编译失败 | 88 个模块全量编译通过（`BUILD SUCCESS`） |
| 代码卫生 | 大量未使用 import（含 JDK 内部类死引用） | 清理 75 个死 import |
| 模块编号 | 18 个编号重复（无关主题撞号）+ 大量跳号 | 编号唯一 |
| 命名规范 | 目录名/包名多处拼写错误 | 拼写错误清零 |
| 文档 | README 用虚构旧名、仅覆盖 1/4 模块 | 88 模块完整真实索引 |

---

## 二、提交总览

| # | 提交 | 类型 | 说明 |
|---|---|---|---|
| 1 | `e5465c6` | feature | 引入根聚合父 POM，统一依赖版本管理 |
| 2 | `30e3258` | feature | 新增工程技能每仓库配置（AGENTS.md + docs/agents） |
| 3 | `f97f6d0` | fix | 095-Spring-Empty-Demo2 补充 lombok 依赖 |
| 4 | `6b91a7f` | fix | 删除 097-Spring-Empty-Demo 无法编译的 canal 遗留代码 |
| 5 | `20ab098` | fix | 修复 029/030/055 三个模块编译失败 |
| 6 | `dd63b13` | fix | 修复 023/041 模块引用 JDK 内部包导致的编译失败 |
| 7 | `74d34e5` | feature | 清理 41 个文件中的 75 个未使用 import |
| 8 | `371a388` | feature | gitignore 忽略本地工具脚本 find-unused-imports.py |
| 9 | `36a29be` | feature | 修正目录名与包名拼写错误 |
| 10 | `a4f40c9` | feature | 消除 18 个重复模块编号 |
| 11 | `32f20bf` | feature | 为默认凭据文件添加注释标注 |
| 12 | `fb8031b` | feature | 重写 README 模块索引 |
| 13 | `6ec139a` | feature | 清理 098/099 模块重复依赖声明 |

---

## 三、分主题说明

### 1. 构建结构（提交 1）

- 新建根 `pom.xml`（`com.kapcb.ccc:kapcb-parent:1.0-SNAPSHOT`），聚合全部 88 个模块。
- `dependencyManagement` 集中托管 73 个依赖版本，`junit` 修正为 `test` scope。
- `pluginManagement` 统一 `maven-compiler-plugin 3.8.1`（source/target 8、UTF-8）。
- 88 个子模块：加 `<parent>`、剥离依赖 `<version>`、移除重复的 `<properties>`/`<build>`。
- **版本漂移统一**：Spring 5.2.6→5.2.10、Shiro 1.5.0→1.7.0、mybatis-spring→2.0.5、aspectj→1.9.6、mysql→8.0.22 等。
- **关键阻塞**：Maven 3.9.16 严格校验 artifactId，88 个模块的 `[001]` 方括号 artifactId 不合法，统一规范为 `001-` 形式（目录名不变）。

### 2. 编译修复（提交 3–6）

根 POM 化后暴露的 7 个编译失败模块全部修复：

| 模块 | 根因 | 修法 |
|---|---|---|
| 095 | `@Slf4j` 但 pom 缺 lombok | 补 lombok 依赖 |
| 097 | 4 个残缺 canal 孤儿文件（无 package、引用已删类、未声明依赖） | 删除残缺文件，回归空演示状态 |
| 029 / 030 | junit 测试类误放 `src/main` | 移到 `src/test` |
| 055 | `LettuceConnectionFactory` 未 import | 补 import |
| 023 / 041 | 引用 JDK 内部包 `com.sun.istack.internal` / `com.sun.deploy.net`（JDK9+ 移除） | 删除死引用 |

### 3. 代码卫生（提交 7–8）

- 用自研零依赖脚本 `find-unused-imports.py`（状态机剥离注释与字符串）检测并清理 **41 个文件中的 75 个未使用 import**，含多处 JDK 内部类死引用（`StringHeadTail`、`IfNode` 等）。
- 脚本作为本地工具保留，经 `.gitignore` 忽略不入库。

### 4. 门面优化（提交 9–12）

面向「公开教学」定位的低风险高收益优化：

- **拼写修正**：包名 `domian`→`domain`（001/007/059）；目录 `ExternalConfidurationFile`/`Anntation`/`Annotaion-Value`/`HelloWord2` 修正。`Resultful` 保留（可能是有意命名）。
- **消除 18 个重复编号**：保留主线、专题模块挪到跳号空位（如 030→005 Log4j、055→078 Redis），编号唯一。
- **凭据标注**：15 个含明文密码的 properties 文件顶部加注释「默认凭据仅本地演示」。
- **重写 README**：虚构旧名 → 88 模块完整真实索引 + 默认凭据说明。

### 5. 收尾（提交 13）

清理根 POM 化遗留的重复依赖声明 WARNING：

- 098-Spring-Web-Thymeleaf：删除重复的 `commons-lang3`。
- 099-Spring-Utils：删除重复的 `spring-web`、`spring-webmvc`。

---

## 四、验证结论

| 验证项 | 结果 |
|---|---|
| `mvn validate` | ✅ 89 个 POM 全部合法 |
| `mvn -DskipTests compile --fail-at-end` | ✅ 88 模块全量 `BUILD SUCCESS` |

---

## 五、过程中调整的决策（说明）

治理过程中有两处基于**代码事实核查**主动调整了原方案：

1. **「抽 kapcb-common」→ 暂缓**。核查发现 `JsonUtil`×12、`Result`/`ResultInfo` 等「同名类」没有任何两个字节级相同（md5 全不同），且存在 3+ 套 Result 字段结构、4 种类名、10+ 种包名——不是「样板复制」而是「各自演化」。强行抽取会变成横跨 88 模块的大重构，收益低风险高。

2. **「凭据占位符」→ 注释标注**。15 个文件里 5 个 MyBatis 模块用 MyBatis 原生 `<properties>` 而非 Spring property-placeholder，`${DB_PASSWORD:123456}` 嵌套占位符解析有不确定性；且密码全是本地演示默认值 `123456`，占位符化收益极低。

---

## 六、遗留事项

- 编号仍有跳号（082-087、090-094 等空位）与 `[89]` 无前导零，属「消撞号」方案的固有结果。
- 两个同名 `Spring-MVC-Params`（049 与 073）仍存在，是历史命名重复。
- 依赖漏洞 138 个（来自 Spring 5.2.10 等老版本），按「教学素材不升级」的决策保留，dependabot 告警可忽略。
