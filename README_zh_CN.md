<div align="center">
<a href="https://tryfastgpt.ai/"><img src="https://github.com/labring/FastGPT/raw/main/.github/imgs/logo.svg" width="120" height="120" alt="fastgpt logo"></a>

# FastGPT Community Plugins

<p align="center">
  <a href="./README_zh_CN.md">简体中文</a> |
  <a href="./README.md">English</a>
</p>

[FastGPT](https://github.com/labring/FastGPT) 社区插件索引与发布自动化仓库。

本仓库用于索引社区贡献的 FastGPT 插件，执行确定性校验，通过 PR comment 保留 Agent 辅助审核证据，记录 publish/revoke 生命周期事件，并为通过审核的社区插件提供发布到 FastGPT Marketplace 的 workflow 入口。
</div>

## 仓库定位

- 通过 `plugins.json` 维护轻量级社区插件索引。
- 每个插件源码位于独立仓库，本仓库只在 `packages/tools/<pluginId>` 下保存固定 commit 的 git submodule。
- `pluginId` 使用 lower camelCase，例如 `googleSheets`。
- 发布前执行 schema、submodule、源码结构和策略规则校验。
- 使用 AI skills 完成插件候选审核和每日 publish/revoke 摘要。
- 通过 GitHub Actions 发布审核通过的 `.pkg` 产物。
- 记录 publish 和 revoke 的仓库侧生命周期状态。

社区插件会经过可发布性和可追踪性审核。审核范围聚焦发布准入和链路留痕；插件源码、维护、持续可用性和后续功能扩展默认由贡献者负责，除非另有说明。

## 目录结构

```text
.
├── .agents/skills/
│   ├── develop-fastgpt-plugin/     # 新手友好的 FastGPT 插件开发向导
│   ├── plugin-discovery/           # 候选插件 intake 辅助
│   ├── plugin-review/              # AI 可发布性审核 skill
│   └── daily-summary/              # AI 每日生命周期摘要 skill
├── .github/workflows/
│   ├── validate.yml                # PR 和手动 registry 校验
│   ├── publish.yml                 # 自动发布与重新发布 workflow
│   └── revoke.yml                  # 手动仓库侧 revoke workflow
├── events/<yyyy-mm-dd>/            # 已提交的 publish/revoke 生命周期事件
├── packages/tools/<pluginId>/      # 社区插件 submodule
├── schemas/                        # registry、review verdict、lifecycle event 契约
├── scripts/                        # 校验、发布、revoke、策略规则脚本
├── tests/                          # 确定性规则的 Vitest 测试
├── plugins.json                    # 机器可读的社区插件索引
├── package.json                    # 根工程脚本和工具链版本
├── pnpm-workspace.yaml             # 根仓库工具链 catalog；插件 submodule 不加入 workspace
└── turbo.json                      # 任务编排
```

## Registry 契约

`plugins.json` 是已索引社区插件的事实来源：

```json
{
  "version": 1,
  "plugins": [
    {
      "pluginId": "weatherTool",
      "version": "0.1.0",
      "type": "tool",
      "source": "https://github.com/example/weatherTool",
      "commit": "abcdef1234567890",
      "submodule": "packages/tools/weatherTool",
      "path": ".",
      "status": "pending",
      "support": "community"
    }
  ]
}
```

字段规则在 [`schemas/registry.ts`](./schemas/registry.ts) 中定义。脚本和 skills 应依赖这个 schema，避免重复实现校验逻辑。

## 插件依赖边界

插件 submodule 是独立仓库，刻意不加入根仓库 pnpm workspace。

每个插件仓库应提供：

- 自己的 `package.json`，依赖使用明确版本；
- 自己的 `packageManager` 字段；
- 自己的 `pnpm-lock.yaml`；
- 依赖需要 lifecycle scripts 时，在插件仓内声明自己的 pnpm build-script approvals，例如 `onlyBuiltDependencies`；
- 不使用 `catalog:` 或 `workspace:` 依赖协议。

根目录 `pnpm-workspace.yaml` 的 catalog 只服务本 registry 仓库的脚本、schemas 和测试。校验和发布命令会在插件目录中用 `pnpm install --frozen-lockfile --ignore-workspace` 按独立仓安装 submodule。

## 环境要求

- Node.js `>=22`
- pnpm `>=10`
- 推荐使用仓库固定版本 `pnpm@10.28.2`

```bash
corepack enable
corepack prepare pnpm@10.28.2 --activate
pnpm install
```

## Sparse Checkout

本仓库后续会在 `packages/tools/*` 下挂很多插件 submodule。默认不要拉取和初始化所有工具。

推荐克隆方式：

```bash
git clone --filter=blob:none --sparse <community-registry-url> fastgpt-community-plugins
cd fastgpt-community-plugins
git sparse-checkout set --no-cone '/*' '!/packages/tools/*'
pnpm install
```

需要处理某个插件时，只拉取对应 submodule：

```bash
git sparse-checkout add packages/tools/googleSheets
git submodule update --init --recursive packages/tools/googleSheets
pnpm run plugin -- check googleSheets
```

避免直接运行不带路径的 `git submodule update --init --recursive`，那会把所有社区插件都拉下来。
在 sparse checkout 下，使用 `pnpm run plugin -- check <pluginId>` 或 `pnpm run plugin -- check --base <base> --head <head>` 做目标校验。完整 `pnpm run validate` 需要相关 submodule 已经存在。

## 常用命令

```bash
# 类型检查仓库脚本和 schemas
pnpm run type-check

# 运行确定性测试
pnpm test

# 校验 registry、submodule 和策略规则
pnpm run validate

# 统一的人类/Agent 插件生命周期 CLI
pnpm run plugin -- add --from packages/tools/googleSheets --json
pnpm run plugin -- check googleSheets

# 新增或更新 registry 条目
pnpm run registry -- upsert --plugin googleSheets --version 0.1.0 --source <plugin-repo-url> --commit <commit-sha>

# 从本地 submodule package 推断 registry 元信息
pnpm run registry -- upsert --from packages/tools/googleSheets --source <plugin-repo-url> --commit <commit-sha>

# 预演 pending 发布和 stale active 插件重发，不修改 registry 状态
pnpm run plugin -- publish-pending --all-pending --reconcile-active --dry-run

# 在仓库侧 revoke 插件并写入 revoke event
pnpm run revoke -- --plugin <pluginId> --reason broken --details "Fails current package check"
```

## 新增社区插件

社区插件源码应放在独立仓库中。本仓库只保存固定引用。

1. 先确认插件仓库可以独立构建，依赖使用明确版本，并已提交自己的 `pnpm-lock.yaml`。

2. 将插件仓库添加为 submodule：

   ```bash
   git submodule add <plugin-repo-url> packages/tools/<pluginId>
   git -C packages/tools/<pluginId> checkout <commit-sha>
   ```

3. 在 `plugins.json` 中新增或更新对应条目：

   ```bash
   pnpm run plugin -- add --from packages/tools/<pluginId>
   ```

4. 运行确定性校验。`plugin check` 会按独立仓安装插件：

   ```bash
   pnpm run plugin -- check <pluginId>
   pnpm test
   ```

5. 提交 PR，包含 registry 条目和 submodule 指针。

6. 使用 `plugin-review` skill 检查固定 commit 的插件，并将问题或可发布性 verdict 作为 GitHub PR comment 发出。不要把 review verdict JSON 提交进本仓库。

## 版本更新规范

FastGPT Marketplace 原生支持同 `pluginId + version` 原地覆盖更新（自动更新资源并失效缓存）。为避免历史小版本过多：

- **纯修复/维护类更新**（修 bug、更换图标/Logo、修改文档、升级依赖等），且**没有新增功能**、原版本没有保留必要时：**不要递增版本号**。在 `plugins.json` 中保持原 `version` 不变，只更新 `commit`（及 submodule 指针）并将 `status` 设为 `"pending"`，由 Marketplace 原地覆盖同版本包。
- **新功能或破坏性更新**（新增模型、新增工具/能力、新增参数，或旧版本仍有必要保留的场景）：按 SemVer 正常发布新版本号。

## AI Skills

本仓库刻意把带判断性的审核和摘要工作放在 Codex skills 中：

- `develop-fastgpt-plugin`：帮助贡献者创建、测试、打包和提交 FastGPT 插件。
- `plugin-discovery`：准备候选 registry 条目、submodule 命令和 intake notes。
- `plugin-review`：审核固定 commit 的插件候选，并在 PR comment 中输出结构化 `pass`、`warn` 或 `fail` verdict。
- `daily-summary`：读取已提交的 lifecycle events 和当前 registry 状态，生成可读的每日摘要。

确定性脚本负责 schema 校验、策略规则、package 检查、publish event 写入和 revoke event 写入。

## Marketplace 发布

插件 PR 合并到 `main` 后会自动发布：

1. `validate.yml` 在合并前校验 registry schema、submodule 一致性、源码结构和策略规则。
2. `plugin-review` 将结构化 AI verdict 和 findings 评论到 PR。
3. `publish.yml` 在 `main` 收到 `push` 后使用 `--all-pending --reconcile-active`：发布 `pending` 条目，并重新发布 version 或固定 source revision 与最新 publish event 不一致的 `active` 条目。
4. `publish.yml` 按独立仓构建插件，将 `.pkg` 上传到 Marketplace，写入 publish event，将 registry 条目标记为 `active`，并把生命周期状态提交回仓库。
5. publish receipt 会作为 GitHub Actions artifact 上传到 `dist/receipts`。

第 4 步提交的 lifecycle commit 也可能再次触发 `publish.yml`，但此时 active registry revision 已与最新 publish event 一致，第二次运行会直接跳过，避免重复发布。

GitHub Actions 需要配置以下 secrets：

- `MARKETPLACE_BASE_URL`
- `MARKETPLACE_AUTH`
- 私有包安装需要时可配置 `NPM_TOKEN`。

## Revoke 流程

`revoke.yml` 当前是仓库侧 action。它会：

- 将 registry 条目标记为 `revoked`；
- 在 `events/<yyyy-mm-dd>/` 下写入已提交的 revoke event；
- 记录可选的 `marketplace_release_id`，为未来 marketplace 侧 revoke 集成预留扩展点。

Marketplace 侧 revoke 或隐藏接口目前刻意保留为扩展点。接口存在后，可以在 `scripts/revoke.ts` 中先调用 marketplace，再写入最终事件。

## 相关仓库

- [FastGPT](https://github.com/labring/FastGPT)：FastGPT 主仓库。
- [fastgpt-plugin](https://github.com/labring/fastgpt-plugin)：FastGPT 插件系统、CLI 和 SDK 基础设施。
- [fastgpt-official-plugins](https://github.com/labring/fastgpt-official-plugins)：FastGPT 官方维护插件仓库。

## License

[Apache-2.0](./LICENSE)
