# v0.4.0 — OpenIDEA JSP Language Server

本版本聚焦 **JSP 里没有源码的 Java 类（classpath 字节码）**：自动发现并索引 Web 根、构建/IDE 元数据与 JDK 中的 `.class`，让类名、方法名可以悬停和 Ctrl+单击跳转；同时修复 `<%! ... %>` 声明块内代码无法分析的问题，并让 Maven 本地仓库跟随 OpenIDEA 当前项目的 Maven 配置动态解析。

> 维护说明：本项目最初 fork 自 [Johnny5826/openidea-jsp-lsp](https://github.com/Johnny5826/openidea-jsp-lsp)（作者 Johnny5826），感谢上游的初始实现与设计。上游自 v0.3.0（2026-12）之后没有新提交，社区提交的 [PR #1](https://github.com/Johnny5826/openidea-jsp-lsp/pull/1) 长期未获回复；自 v0.4.0 起由 [llwinty/openidea-jsp-lsp](https://github.com/llwinty/openidea-jsp-lsp) 作为独立项目继续维护，不再跟随上游。

## 更新内容

- **classpath 字节码类（无源码）**：索引 `WEB-INF/classes` 的 `.class`、`WEB-INF/lib/*.jar` 与 JDK `jmods`（9+）/ `rt.jar`（8），解析泛型签名、继承/实现、构造器、`throws`；悬停显示签名，跳转打开 `Name.class` 只读签名视图（`jspclass:` 虚拟文档，经 `workspace/textDocumentContent` 提供），jar 旁有同名 `*-sources.jar` 时优先打开真实源码。
- **通用 classpath 发现**（同 FQN 先到先得）：显式 `--classpath` / `JSPLSP_CLASSPATH` / `initializationOptions.classpath` → Web 根 `WEB-INF/classes`、`WEB-INF/lib` → 构建/IDE 元数据（`pom.xml` 直接依赖与传递依赖、Eclipse `.classpath`、IntelliJ `.iml` + `.idea/libraries`、Ant `build.xml` 的 `fileset`/`pathelement`/`javac destdir`）→ 工作区 `*.jar` 兜底扫描（上限保护，`--no-classpath-scan` 可关）→ JDK。
- **Maven 本地仓库动态解析**：跟随 OpenIDEA 当前项目的 Maven 配置：`--maven-repo` / `initializationOptions.mavenRepo` → `<project>/.openidea/settings.toml` 的 `[languages.java.maven]`（`localRepository` / `userSettings` settings.xml `<localRepository>` / `home/conf/settings.xml`）→ 项目 `.mvn/maven.config`（`-Dmaven.repo.local=` 或 `-s`）→ 全局 OpenIDEA 设置 → 环境变量 `MAVEN_REPO` / `M2_REPO` → `~/.m2/settings.xml` → `~/.m2/repository`。`*-sources.jar` 查找使用同一仓库。
- **`<%! ... %>` 声明块**：声明块内 Java 代码纳入 token 化与分析，`new Date()`、方法调用、类型等可悬停 / 跳转（此前块内无任何响应）。
- **JDK 与嵌套类**：自动探测 `/usr/lib/jvm/*/lib/src.zip` 等 JDK 源码；通配符导入的嵌套类（如 `Map.Entry`）可解析。
- **新增参数**：`--classpath`、环境变量 `JSPLSP_CLASSPATH`、`--jdk-home`、`--no-classpath-scan`；`--status` 输出 classpath 分来源统计与解析出的 Maven 仓库。
- **测试**：新增 `tests/classpath-test.js` 及夹具，覆盖每种发现来源（Web 根、工作区 jar 扫描、Eclipse/IntelliJ/Ant 元数据、Maven 直接与传递依赖）、Maven 仓库解析优先级（项目 `.openidea/settings.toml` → settings.xml、全局设置、`.mvn/maven.config`、显式参数）与 workspace 扫描开关。

## 使用方式

安装与配置方式与 v0.3.0 相同：

- OpenIDEA **Settings › Languages & Frameworks › Language Servers → Add Language Server…**：command 填 `node`（或绝对路径），arguments 填 `<解压目录>/server.js --stdio`，languages 填 `jsp`，root markers 填 `pom.xml`, `.git`。
- 或运行 `install/install.ps1`（Windows）/ `install/install.sh`（macOS/Linux）。
- 安装包见本仓库 Release：`openidea-jsp-lsp-0.4.0.zip` / `openidea-jsp-lsp-0.4.0.tgz`。
- 详细说明见 [README.md](../README.md) 与 [docs/DISTRIBUTION.md](DISTRIBUTION.md)。

## 兼容性

- Node.js 20+，无第三方 npm 依赖。
- 命令行参数、`languages/jsp.toml` 配置与 v0.3.0 兼容；升级后重启 OpenIDEA 即可。
- 现有配置中指向旧上游仓库的 `install-hint` 等链接可改为本仓库地址。

## 验证

- `npm test`：语法检查、解析器单元测试、LSP 端到端测试、classpath 测试全部通过。
- 真实 Ant 工程（109 个 `WEB-INF/lib` jar、36 个 `.class`、1.1 万 JSP）：classpath 索引约 150ms（48,739 个类，含 26,551 个 JDK 类）；`RedisUtil`、`java.util.Date`、`StringBuilder`、`request.getParameter`（经 `ServletRequest`）等悬停/跳转正常；`<%! ... %>` 块内代码可跳转；`--index-check` 全量无报错。
- 真实 Maven 工程（项目 `.openidea/settings.toml` → settings.xml `<localRepository>`）：解析出 `mavenRepoSource=openidea`，70 个依赖 jar 入索引（43 个有 `-sources.jar`），137 个类从真实源码加载。

## 已知限制

- 启发式 Java/JS 分析，不是编译器；重载、复杂泛型、lambda、匿名类可能推断不出。
- Gradle 依赖 jar 不自动解析（可用 `--classpath` 指定）；`pom.xml` 中版本由 `dependencyManagement`/BOM 管理且无法解析的依赖会跳过。
- 不提供格式化、重命名、引用查找、代码操作。
- 不访问网络；只读本地项目、Maven 本地仓库（二进制 jar 与源码）和 JDK。

## 链接

- 源码与文档：https://github.com/llwinty/openidea-jsp-lsp
- 上游（初始实现，已停滞）：https://github.com/Johnny5826/openidea-jsp-lsp
- 分发方式：[docs/DISTRIBUTION.md](DISTRIBUTION.md)

**Full Changelog**: https://github.com/llwinty/openidea-jsp-lsp/compare/v0.3.0...v0.4.0
