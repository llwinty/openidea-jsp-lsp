# v0.4.1 — OpenIDEA JSP Language Server

本版本为 v0.4.0 的修复版本，主要修正 **Maven 本地仓库解析优先级**：确保 OpenIDEA 里配置的 Maven 仓库（项目或全局设置）不被外部环境变量覆盖，没配置时走 OpenIDEA 的默认仓库。

## 更新内容

- **修正 Maven 本地仓库解析优先级**：当外部设置了环境变量 `MAVEN_REPO` / `M2_REPO`（例如 CI runner 预设的目录）时，之前会覆盖 OpenIDEA 项目设置（`<project>/.openidea/settings.toml` 的 `[languages.java.maven]`）里配置的仓库，导致找不到项目依赖的类。修正后的优先级：
  1. `--maven-repo` / `initializationOptions.mavenRepo`
  2. 项目 `<root>/.openidea/settings.toml` 的 `[languages.java.maven]`（`localRepository` / `userSettings` settings.xml `<localRepository>` / `home/conf/settings.xml`）
  3. 项目 `<root>/.mvn/maven.config`（`-Dmaven.repo.local=` 或 `-s`）
  4. 全局 OpenIDEA 设置
  5. 环境变量 `MAVEN_REPO` / `M2_REPO`（仅在 OpenIDEA 未配置且目录存在时生效）
  6. `~/.m2/settings.xml` 的 `<localRepository>`
  7. 默认 `~/.m2/repository`

  未配置 OpenIDEA Maven 且未设置 `MAVEN_REPO` / `M2_REPO` 时，解析结果与 OpenIDEA 自身的默认（`~/.m2/settings.xml` → `~/.m2/repository`）一致。
- **CI 增强**：GitHub Actions 工作流支持 `workflow_dispatch` 手动触发；新增 Maven 仓库优先级回归测试（含环境变量覆盖场景与跨平台 CI 矩阵验证）。

## 使用方式

安装与配置方式与 v0.4.0 相同（命令行参数与 `languages/jsp.toml` 完全兼容）：

- OpenIDEA **Settings › Languages & Frameworks › Language Servers → Add Language Server…**：command 填 `node`（或绝对路径），arguments 填 `<解压目录>/server.js --stdio`，languages 填 `jsp`，root markers 填 `pom.xml`, `.git`。
- 或运行 `install/install.ps1`（Windows）/ `install/install.sh`（macOS/Linux）。
- 安装包见本仓库 Release：`openidea-jsp-lsp-0.4.1.zip` / `openidea-jsp-lsp-0.4.1.tgz`。

## 兼容性

- Node.js 20+，无第三方 npm 依赖。
- 完全兼容 v0.4.0；升级后重启 OpenIDEA（或在 Settings › Language Servers 里重新应用配置）即可。

## 验证

- `npm test`（语法检查、解析器单元测试、LSP 端到端测试、classpath 测试）在 GitHub Actions 的 Ubuntu / Windows × Node 20 / 22 矩阵全部通过。

## 链接

- 源码与文档：https://github.com/llwinty/openidea-jsp-lsp
- 上一个版本说明：[docs/RELEASE-NOTES-0.4.0.md](RELEASE-NOTES-0.4.0.md)

**Full Changelog**: https://github.com/llwinty/openidea-jsp-lsp/compare/v0.4.0...v0.4.1
