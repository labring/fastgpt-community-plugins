---
name: develop-fastgpt-plugin
description: 新手友好的 FastGPT 插件开发向导。Use when the user wants help installing Node/pnpm (and optional Git/GitHub CLI), clarifying plugin requirements and delivery target (self-use/private upload, community registry PR, or official repo), choosing FastGPT plugin type (tool, tool-suite, or moderation), scaffolding and implementing a plugin with @fastgpt-plugin/sdk-factory, testing/debugging with @fastgpt-plugin/cli, packaging .pkg, or submitting a pull request to fastgpt-community-plugins.
---

# Develop FastGPT Plugin

使用本 skill，把用户的插件想法一步步变成可运行、可测试、可打包 `.pkg` 的 FastGPT 插件，并在需要时完成社区仓库 PR 提交。

## 新手沟通规则

- 默认使用中文沟通，命令、代码标识符和文件名保持英文。
- 每次只给用户一个小步骤，并附上可复制命令和成功标志。
- 需求缺失时最多问三个聚焦问题；默认值明显时直接推进并说明假设。
- 第一次出现术语时顺手解释：`tool` 是一个可调用能力，`tool-suite` 是一组相关能力，`moderation` 是内容审核插件。
- 不让用户在聊天里粘贴密钥。使用 `.env`、本地 secret 文件或 CLI 的 `--secrets-file`，并确认这些文件不会进入 Git。
- 安装、联网拉取、发布、推送、创建 PR 前说明影响；当前环境需要授权时再请求授权。

## 命令前缀约定

- **独立目录 / 自用 / 外部插件仓库**（未安装 `fastgpt-plugin` script）：使用 `npx @fastgpt-plugin/cli <command>` 或 `pnpx @fastgpt-plugin/cli <command>`。
- **插件 monorepo / 社区索引仓库**（根 `package.json` 已安装 `@fastgpt-plugin/cli`）：使用 `pnpm fastgpt-plugin <command>`。

下文示例统一以 `npx @fastgpt-plugin/cli` 书写；在已配置脚本的仓库内可直接替换为 `pnpm fastgpt-plugin`。

## 总流程

1. 理解需求、确认目标去向与插件类型。
2. 准备环境（仅在需要提 PR / 托管源码时要求 Git 与 `gh`）。
3. 读取 CLI 与 SDK 规范，创建骨架并开发插件。
4. 本地测试、调试与打包（`.pkg`）。
5. 按目标去向交付（本地上传 / 社区仓库 PR / 官方仓库 PR）。

## 1. 判断需求、目标去向与插件类型

先收集刚好够用的信息：

- 插件一句话要做什么？
- **打算如何使用 / 交付？**（决定后续环境要求、目录和第 5 步）
  - **自用 / 私有插件**：打包 `.pkg` 后直接上传到 FastGPT 管理后台或团队插件（无需 GitHub 仓库、submodule 或 PR）。
  - **社区贡献**：开源发布并提交 PR 到 `labring/fastgpt-community-plugins`（目前仅支持 `tool` / `tool-suite`，`pluginId` 需为小驼峰 lower camelCase）。
  - **官方维护**：FastGPT 内部成员开发官方插件，提交到 `labring/fastgpt-official-plugins`（具体流程以该仓库 `.agents/skills/develop-fastgpt-plugin/SKILL.md` 为准）。
- 需要哪些输入？FastGPT 最终要得到什么输出？
- 是否调用外部 API？这个 API 是否需要 key 或 token？
- 插件形态属于哪一种？
- 给出 1-3 个例子，最好包含一个失败或边界情况。

选择插件类型：

- `tool`：一个独立动作，例如查天气、文本转换、调用一个 API endpoint、计算结果。
- `tool-suite`：多个相关动作，共用领域、凭证或客户端，例如 Notion 的搜索/新增/更新，CRM 的客户/订单/工单。
- `moderation`：内容审核插件，将外部审核服务或规则映射为 FastGPT 标准的四档 `verdict`（`pass` / `block` / `suspected` / `error`）与 `hits`。

面向新手时优先推荐 `tool`；用户明确需要多个相关能力时再选 `tool-suite`；涉及内容合规审核时选 `moderation`。

> **社区仓库边界**：`fastgpt-community-plugins` 的 `schemas/registry.ts` 目前仅接受 `type: 'tool'`（含 `tool-suite` 构建出的工具类型）且位于 `packages/tools/` 下的插件，**暂不接收 `moderation`**。`moderation` 插件目前仅支持打包 `.pkg` 自用上传，或由官方成员提交到 `fastgpt-official-plugins`（`packages/moderations/`）。

编码前先判断集成形态：

- 无外部服务：纯计算、格式化、解析或本地转换。
- 无凭证公开 API：重点处理网络错误、限流和空结果。
- 需要凭证的 API：定义 `secretSchema`，说明 key 获取方式，严禁硬编码。
- 文件类插件：明确上传/下载行为，并用小文件测试。

## 2. 准备环境

先检测用户机器状态：

```bash
node -v
corepack --version
pnpm -v
npx @fastgpt-plugin/cli --help
```

如果是**社区贡献**或**需要把源码推送到 GitHub**，再额外检测 Git 与 GitHub CLI：

```bash
git --version
gh --version
```

缺工具时按操作系统给出安装命令（自用不推 GitHub 时可省略 `gh`）：

```bash
# macOS
brew install git gh node
corepack enable
corepack prepare pnpm@10.28.2 --activate
```

```powershell
# Windows PowerShell
winget install --id Git.Git -e
winget install --id GitHub.cli -e
winget install --id OpenJS.NodeJS.LTS -e
corepack enable
corepack prepare pnpm@10.28.2 --activate
```

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install -y git curl nodejs npm
npm install -g corepack
corepack enable
corepack prepare pnpm@10.28.2 --activate
```

需要推送 GitHub 或提 PR 时再配置身份：

```bash
gh auth login
gh auth status
git config --global user.name "<your-name>"
git config --global user.email "<your-email>"
```

若需要克隆 `fastgpt-community-plugins` 索引仓库：

```bash
git clone --filter=blob:none --sparse <repo-url>
cd <repo>
git sparse-checkout set --no-cone '/*' '!/packages/tools/*'
pnpm install
```

Node 和 pnpm 版本以当前仓库 `package.json` 的 `engines` 和 `packageManager` 为准（推荐 Node.js `>=22`、pnpm `>=10`）。
在 `fastgpt-community-plugins` 中，不要运行不带路径的 `git submodule update --init --recursive`；需要某个插件时只初始化 `packages/tools/<pluginId>`。

## 3. 开发

### 3.1 读取 CLI 使用说明

如果当前项目已安装 `@fastgpt-plugin/cli`，先读取其内置 Skill：

```bash
sed -n '1,260p' node_modules/@fastgpt-plugin/cli/skills/cli-usage/SKILL.md
```

没有该文件时，直接读取 CLI help：

```bash
npx @fastgpt-plugin/cli create --help
npx @fastgpt-plugin/cli debug --help
npx @fastgpt-plugin/cli dev --help
npx @fastgpt-plugin/cli build --help
npx @fastgpt-plugin/cli check --help
npx @fastgpt-plugin/cli pack --help
```

### 3.2 创建插件骨架

单工具（`tool`）：

```bash
npx @fastgpt-plugin/cli create <plugin-name> --type tool --cwd <target-parent> --description "<description>"
```

工具集（`tool-suite`）：

```bash
npx @fastgpt-plugin/cli create <plugin-name> --type tool-suite --cwd <target-parent> --description "<description>"
```

内容审核（`moderation`）：

```bash
npx @fastgpt-plugin/cli create <plugin-name> --type moderation --cwd <target-parent> --description "<description>"
```

选择目标目录与依赖模式：

- **自用 / 私有插件**：创建到任意清晰命名的本地目录，保持默认 `--dependency-mode semver`。
- **社区贡献**：插件应先在独立源码仓库开发，保持默认 `--dependency-mode semver`（不要使用 `catalog:` 或 `workspace:`）；入库 `fastgpt-community-plugins` 时再作为固定 commit 的 submodule 放到 `packages/tools/<pluginId>`。
- **官方维护**：切到 `labring/fastgpt-official-plugins` 仓库并遵循其 `.agents/skills/develop-fastgpt-plugin/SKILL.md`（工具放 `packages/tools`，审核插件放 `packages/moderations`，使用 `--dependency-mode catalog`）。

### 3.3 安装依赖并读取 SDK 内置 Skills（实现规范单一来源）

创建骨架后进入插件目录并安装依赖（独立项目执行 `pnpm install`；monorepo 在仓库根目录执行 `pnpm install`），然后解析并读取 `@fastgpt-plugin/sdk-factory` 随包发布的开发 Skills：

```bash
cd <plugin-dir>
pnpm install
SDK_FACTORY_ROOT=$(
  node --input-type=module -e '
    import fs from "node:fs";
    import path from "node:path";
    import { fileURLToPath } from "node:url";

    const pkg = "@fastgpt-plugin/sdk-factory";
    let dir = path.dirname(fileURLToPath(await import.meta.resolve(pkg)));
    while (dir !== path.dirname(dir)) {
      const file = path.join(dir, "package.json");
      if (fs.existsSync(file) && JSON.parse(fs.readFileSync(file, "utf8")).name === pkg) {
        console.log(dir);
        process.exit(0);
      }
      dir = path.dirname(dir);
    }
    throw new Error(`Cannot find package root for ${pkg}`);
  '
)
sed -n '1,220p' "$SDK_FACTORY_ROOT/skills/fastgpt-plugin-development/SKILL.md"
sed -n '1,320p' "$SDK_FACTORY_ROOT/skills/fastgpt-system-tool-development/SKILL.md"
sed -n '1,320p' "$SDK_FACTORY_ROOT/skills/fastgpt-moderation-development/SKILL.md"
sed -n '1,320p' "$SDK_FACTORY_ROOT/skills/fastgpt-sdk-factory/SKILL.md"
```

这些 SDK 内置 Skill 是插件实现规范的权威来源（覆盖 `defineTool()`、`defineToolSet()`、`defineModeration()`、`createToolHandler()`、schema helpers、`secretSchema`、`ctx.invoke`、`ctx.streamResponse()`、多语言 README、头像命名、verdict 四档语义等）。若本 Skill 与 SDK 内置 Skill 在实现细节上不一致，以 SDK 内置 Skill 为准；本 Skill 负责流程、依赖模式与交付方式。

> 如果新建项目还无法解析 `@fastgpt-plugin/sdk-factory`，先确认 `pnpm install` 已成功执行再重试。

### 3.4 查看生成文件并实现

```bash
find <plugin-dir> -maxdepth 2 -type f | sort
sed -n '1,220p' <plugin-dir>/package.json
sed -n '1,240p' <plugin-dir>/index.ts
```

按模板结构与 SDK 内置 Skill 实现：

- 保持 `package.json` scripts 和依赖风格与模板一致。
- 独立 / 社区插件必须能独立安装和构建，依赖使用明确版本，保留自己的 `packageManager` 与 `pnpm-lock.yaml`，不要使用 `catalog:` 或 `workspace:`。
- 入口文件只负责 manifest、schemas 和 handler wiring。
- 模板提供 `src/` 时，把可复用运行逻辑放到 `src/`。
- 保持输入/输出 schema 与用户可见配置一致。
- 只有真实凭证或厂商配置才添加 `secretSchema`（`moderation` 策略 ID 也放这里）。
- 提供多语言说明文档（推荐 `README.en.md` 和 `README.zh-CN.md`，或旧版兼容的 `README.md`），包含用途、输入、输出、secrets、示例与本地测试命令。
- 添加依赖前先找相邻插件或模板里已有的工具函数和模式。

## 4. 测试、调试与打包

先在插件目录执行本地脚本：

```bash
pnpm test
pnpm build
```

再执行 CLI 校验与打包（构建产物校验通过后再打包 `.pkg`）：

```bash
npx @fastgpt-plugin/cli check --entry . --output ./dist
npx @fastgpt-plugin/cli pack --entry . --dist ./dist --output .
```

本地模拟调试（`tool` / `tool-suite`）：

```bash
npx @fastgpt-plugin/cli debug . --run --input '{"example":"value"}'
```

工具集子工具调试：

```bash
npx @fastgpt-plugin/cli debug . --run --tool <childId> --input '{"example":"value"}'
```

`moderation` 插件本地调试：

```bash
npx @fastgpt-plugin/cli debug . --run --input '{"content":"hello world"}'
```

需要 secrets 时，使用本地忽略文件（确保已加入 `.gitignore`）：

```bash
printf '{ "apiKey": "replace-me" }\n' > .secrets.local.json
npx @fastgpt-plugin/cli debug . --run --input-file test/input.json --secrets-file .secrets.local.json
```

如需连接支持远程调试的 FastGPT 测试环境（如验证 `model:invoke` 等宿主能力），可使用：

```bash
npx @fastgpt-plugin/cli dev --watch
```

带新手排错时：

- 先读完整错误信息。
- 判断失败属于安装、TypeScript、schema/config、运行时 API、打包哪一类。
- 每次只修一个原因，并重跑最小失败命令。
- 样例输入保持小而稳定。
- 确认生成 `.pkg` 且测试、检查通过后，再进入第 5 步交付。

## 5. 按目标去向交付

### 分支 A：自用 / 私有插件

到这里即可完成交付，**不需要 GitHub 仓库或提 PR**：

- 将生成的 `<plugin-name>.pkg` 直接上传到 FastGPT：
  - 系统管理员（`root`）：**管理员 → 系统工具 → 安装工具 → 从本地安装**（`moderation` 插件在 **内容审核 → 审核策略配置** 中从本地安装）。
  - 商业版团队管理员（需管理员开启**允许团队上传插件**）：**工作台 → 系统工具 → + 安装工具 → 从本地安装**。
- 确认 `.secrets.local.json`、`.env` 等敏感文件未泄露或误提交。

### 分支 B：社区插件（仅 `tool` / `tool-suite`）

> 若用户开发的是 `moderation` 插件，提醒当前 `fastgpt-community-plugins` 暂不接收 `moderation`，可改走分支 A 自用上传，或（若为官方成员）走分支 C。

插件源码仓库中：

```bash
git status
git checkout -b feat/<pluginId>
git add .
git commit -m "feat(<pluginId>): add FastGPT plugin"
git push -u origin feat/<pluginId>
gh pr create --title "feat(<pluginId>): add FastGPT plugin" --body "<summary>"
```

本社区索引仓库中，源码仓库推送完成后：

```bash
git rev-parse HEAD
git submodule add <plugin-repo-url> packages/tools/<pluginId>

pnpm run plugin -- add --from packages/tools/<pluginId>
```

`plugin` CLI 会按 `schemas/registry.ts` 更新 `plugins.json`（注意 `pluginId` 须符合 lower camelCase），并可通过 `git`/`gh` 从 submodule 自动推断 source URL 与 commit。随后运行：

```bash
pnpm run validate
pnpm test
```

准备社区索引 PR 时，使用已有 `plugin-discovery` skill 生成 intake bundle。PR 应包含 registry entry 和 submodule 指针；验证结果与 policy review findings 通过 GitHub PR comment 留痕。

创建 PR 前确认：

- `git status` 只包含本次预期文件。
- 没有提交 secrets、tokens、`.env`、`.secrets.local.json`。
- `README.en.md` / `README.zh-CN.md`（或 `README.md`）能让新手完成配置和测试。
- PR body 包含命令输出或简短验证摘要。
- **版本更新原则**：更新已有插件时，如果只是纯修复/维护类改动（修 bug、换图标、改文档、升级依赖），没有新增功能且旧版本无保留必要，请保持原版本号不变（仅更新 `commit` 并将 `plugins.json` 中 `status` 设为 `"pending"`），由 Marketplace 原地覆盖，不要发新版本；只有新增功能或旧版本需要保留时才递增版本号。

### 分支 C：官方维护（内部成员）

转入 `labring/fastgpt-official-plugins` 仓库并遵循其 `.agents/skills/develop-fastgpt-plugin/SKILL.md` 完成开发、校验与 PR。

## 最终交付说明

最终交付给用户时说明：改了哪些文件、选择的插件类型与交付去向、关键假设、执行过的命令、验证结果、产物 `.pkg` 路径（或 PR URL），以及未验证的外部 API 等剩余风险。
