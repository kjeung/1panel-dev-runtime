# 环境还原清单（配置层）

> 本文件**不含任何密钥**，只记录"有哪些配置、值从哪来"。实际密钥值在
> `RESTORE.local.md`（同目录，已被 `.gitignore` 忽略，绝不入库）。
> 重建前先读本文件；照着敲时再去 `RESTORE.local.md` 抄值。

- 采集时间：2026-11-08
- 采集时的仓库提交：`0834ee3`（plain-http）
- **重要**：自 ADR 0003 起镜像不再覆盖 `DSH_HOME`。数据根是
  `/data/dsh/home/.dsh`，**不是** `/data/dsh`。旧版部署的卷不会自动迁移。

---

## 1. 镜像与构建参数

| 项 | 值 | 来源 |
|---|---|---|
| 镜像名（本地构建） | `deepseek-harness:plain` | `docker-compose.yml` 的 `image:` 默认 |
| 镜像名（CI 发布） | `kjeung/deepseek-harness-plain` | `.github/workflows/deepseek-harness-release.yml` |
| `DSH_VERSION` | `0.2.2-rc.1` | Dockerfile `ARG` / compose / workflow 三处一致 |
| `DSH_MARKET_VERSION` | `1.73.9` | 同上 |
| 运行时实际 DSH 版本 | `0.2.2-rc.1` | `dsh -V` |

> 版本随上游 `upstream/dev` 走到 `0.2.2-rc.1`（合并于 2026-11-08）。dshmarket 的 peer 范围
> 写的是 `^0.2.1-rc.1`，DSH 的兼容性检查以 `includePrerelease: true` 求值，因此 `0.2.2-rc.1`
> 仍判为兼容；再往上跨 minor 时要重新复核（`SYNC-UPSTREAM.md` §5）。

## 2. 部署入口配置（`deploy/.env`）

`deploy/.env` 不在版本库里，重建时必须重建。最小内容：

```dotenv
DSH_ACCESS_HOST=dsh.dh.ci
```

| 变量 | 本环境的值 | 说明 |
|---|---|---|
| `DSH_ACCESS_HOST` | `dsh.dh.ci` | **必填**。必须与外部反代的 Host 规则完全一致，否则 `/api` 403 白屏 |
| `DSH_HTTP_PORT` | 默认 `8080` | 只绑宿主机回环 |
| `DSH_DATA_DIR` | 默认 `./data/dsh` | 宿主机上的持久卷目录 |
| `WORKSPACE_DIR` | 默认 `./workspace` | Agent 工作区 |
| `DSH_DESKTOP_ENABLED` | 默认 `1` | Chromium 桌面 + Browser Use |
| `DSH_MARKET_ENABLED` | 默认 `1` | 插件市场入口 |
| `CHROME_USER_DATA_DIR` | 默认 `/data/dsh/chrome-profile` | 浏览器登录态 |

外部反代（Traefik file provider）模板见 `deploy/traefik/dynamic.yml`，其中
`Host(...)` 要改成上面 `DSH_ACCESS_HOST` 的值。

## 3. 登录账号

| 账号 | 用途 | 凭据存放位置 | 恢复方式 |
|---|---|---|---|
| DeepSeek 账号（device 登录） | DSH 自身登录 | `$DSH_HOME/.credentials.yaml` → `records.deepseek-account-platform/default` | Web UI 重新登录（issuer `https://platform.deepseek.com`） |
| GitHub `kjeung` | `gh` / git 推送 | `$HOME/.config/gh/hosts.yml` | `gh auth login`，再 `gh auth setup-git` |
| 微信 / 钉钉 / Telegram | IM 渠道（本次不在范围内） | `.credentials.yaml` 的 `im_connect_*` 键 | 见 `dsh-im-connect` 插件设置页 |

`gh` 的具体命令（`HOME` 必须带上，否则会写进容器可写层）：

```bash
docker compose exec -u node -e HOME=/data/dsh/home deepseek-harness gh auth login
docker compose exec -u node -e HOME=/data/dsh/home deepseek-harness gh auth setup-git
```

## 4. 已配置的模型接口

全部走 `@deepseek-ai/dsh-llm-pi-ai`（openai-completions 协议），配置在
**`$DSH_HOME/profiles/web/cordis.patch.yml`**。重建时把这份文件原样复制回去即可。

| provider | baseURL | API Key 环境变量名 | Key 前缀（仅用于核对） | 模型 id |
|---|---|---|---|---|
| `anytokens-cc` | `https://anytokens.cc/v1` | `ANYTOKENS_CC_API_KEY` | `sk-6e9f6…` | `gpt-6-sol`、`gpt-image-2` |
| `monk-party` | `https://monk.party/v1` | `MONK_PARTY_API_KEY` | `sk-monk-…` | `monk`、`monk-fast`、`monk-coding`、`monk-free` |
| `agnes` | `https://apihub.agnes-ai.com/v1` | `AGNES_API_KEY` | `sk-QmFH1…` | `agnes-video-2.5-flash`、`agnes-3.0-flash`、`agnes-image-2.1-flash`、`agnes-image-2.0-flash`、`agnes-2.5-flash`、`agnes-image-2.5-flash` |

**默认模型**：`provider: trae` / `model: deepseek-v4.1-flash` / `reasoningEffort: high`。

> `trae` 不是上面三个之一——它是 `dsh-our-free-model` 插件（内置 channel-pack）注册的
> provider，靠 `.credentials.yaml` 里的 `TRAE_ACCOUNT_*` 授权。所以默认模型能否工作，
> 取决于免费模型插件与它那份账号凭据，**不是** `cordis.patch.yml` 里写了就够。

另有账号型 provider（`our-free-model` 的免费额度通道），凭据同样在 `.credentials.yaml`：

```
QODER_ACCOUNT_F60CBA8D   TRAE_ACCOUNT_939C4AC5   CLINE_ACCOUNT_C820FDE0
LOOMY_ACCOUNT_D0451164   RACCOON_ACCOUNT_9A00D74F  MINIMAX_ACCOUNT_F3199E92
ZCODE_ACCOUNT_892C9E4D   GEMINI_ACCOUNT_7D579A96
```

免费模型插件自身设置（`$DSH_HOME/our-free-model/settings.json`）的关键项：
`hideFreeModels: true`、`probeIntervalMinutes: 15`、`aggregate.enabled: true`、
`tokenSaver.enabled: true`、推荐组合 `combo:recommended-free`
（`deepseek-v4.1-flash-free` → `glm-5.3-flash-free` → `space-bunny-free`，strategy `fallback`）。

## 5. 完整插件列表

### 5.1 Profile 依赖（装在数据卷，`$DSH_HOME/profiles/web/package.json`）

| 包 | 版本 | 说明 |
|---|---|---|
| `@1panel/dsh-ctrl-enter-send` | `0.1.0` | **本仓自带**，`link:` 指向 `deepseek-harness/plugins/dsh-ctrl-enter-send`；Ctrl/Cmd+Enter 发送 |
| `@michengai/dsh-archive-manager` | `1.2.4` | 归档管理 |
| `@michengai/dsh-im-connect` | `1.0.25` | IM 渠道接入（微信/钉钉/Telegram） |
| `dsh-better-sidebar` | `0.28.2` | 侧边栏增强 |
| `dsh-cost-meter` | `1.9.57` | 用量/成本统计 |
| `dsh-mattpocock-skills-deck` | `1.9.0-beta.33` | 技能套件管理（ADR 0003 的起因） |
| `dsh-our-free-model` | `2.8.0` | 免费模型聚合，注册 `trae` 等 provider（`github:Ebony-Vinyl/dsh-our-free-model`） |
| `dsh-plugin` | `2.3.3` | 插件管理器本体 |
| `dshmarket` | `1.73.10` | 社区插件市场（profile 副本优先于镜像副本） |

重建时一次性装回：

```bash
docker compose exec -u node -e HOME=/data/dsh/home deepseek-harness \
  dsh plugin --profile web add \
    dshmarket dsh-plugin dsh-better-sidebar dsh-cost-meter \
    dsh-mattpocock-skills-deck dsh-our-free-model \
    @michengai/dsh-archive-manager @michengai/dsh-im-connect
docker compose exec -u node -e HOME=/data/dsh/home deepseek-harness \
  dsh plugin --profile web add /opt/deepseek-harness/plugins/dsh-ctrl-enter-send
```

> **注意**：`@1panel/dsh-ctrl-enter-send` 在当前卷里是用 `link:` 指到
> `/data/dsh/home/deployment/dsh/1panel-dev-runtime/deepseek-harness/plugins/...` 的
> **开发期路径**。重建后这个 checkout 路径通常不存在，应改用镜像内副本
> `/opt/deepseek-harness/plugins/dsh-ctrl-enter-send`（见该插件 README 的 Install 段）。

### 5.2 镜像内置（不占数据卷，overlay 以绝对路径挂载）

| 包 | 挂载方式 |
|---|---|
| `dshmarket` | `web-market.cordis.patch.yml`，`/usr/local/lib/node_modules/@deepseek-ai/dsh/node_modules/dshmarket/lib/index.js` |
| `@1panel/dsh-browser-desktop` | `web-desktop.cordis.patch.yml`，`/opt/deepseek-harness/plugins/dsh-browser-desktop/index.js` |
| `@deepseek-ai/dsh-browser-use` | 同上，attach 到 `127.0.0.1:9222` |
| `@deepseek-ai/dsh-experimental-browser-use-playwright-mcp` | 同上 |

profile 若已声明 `dshmarket` 依赖，entrypoint 会**不再**追加镜像的 market overlay
（避免 `dsh-market` 行重复）。本环境 profile 确实声明了，所以生效的是 profile 副本。

### 5.3 profile 启用顺序（`dsh.profile.bundles`）

```
@deepseek-ai/dsh-base
@deepseek-ai/dsh-web-app
@deepseek-ai/dsh-experimental-agent-team-profile
@deepseek-ai/dsh-experimental-auto-review
@deepseek-ai/dsh-experimental-tool-worktree
@deepseek-ai/dsh-experimental-plugin-market-bundle
dshmarket  dsh-plugin  dsh-mattpocock-skills-deck  dsh-better-sidebar
dsh-cost-meter  @michengai/dsh-archive-manager  @michengai/dsh-im-connect
dsh-our-free-model  @1panel/dsh-ctrl-enter-send
```

### 5.4 技能套件（38 个，`$HOME/.agents/skills`）

由 `dsh-mattpocock-skills-deck` 提供的用户级技能目录，重建后需重新安装：

```bash
docker compose exec -u node -e HOME=/data/dsh/home deepseek-harness \
  npx -y skills@latest add mattpocock/skills -a cline -g --copy -y
```

已安装清单：`ask-matt chief-of-staff claude-handoff code-review codebase-design
diagnosing-bugs domain-modeling git-guardrails-claude-code grill-me grill-with-docs
grilling handoff implement implement-spec improve-codebase-architecture loop-me
migrate-to-shoehorn pr prototype research retro scaffold-exercises
setup-matt-pocock-skills setup-pre-commit setup-ts-deep-modules tdd teach
to-questionnaire to-spec to-tickets triage wait-what wayfinder wizard
writing-beats writing-for-agents writing-fragments writing-shape`

---

## 6. 重建步骤（照抄）

```bash
# 1. 取代码（plain-http 分支，含 ADR 0003 的布局还原）
git clone -b plain-http https://github.com/kjeung/1panel-dev-runtime.git
cd 1panel-dev-runtime/deepseek-harness/deploy

# 2. 重建 .env（值见本文件第 2 节）
cp .env.example .env
$EDITOR .env            # 至少填 DSH_ACCESS_HOST=dsh.dh.ci

# 3. 构建并起容器
docker compose up -d --build

# 4. 确认布局是 ADR 0003 之后的样子（应为 $HOME/.dsh/profiles/web）
docker compose exec deepseek-harness ls /data/dsh/home/.dsh/profiles

# 5. 登录 + 装插件 + 装技能
#    见第 3、5 节命令；然后从 RESTORE.local.md 抄 API key 填进 Web UI 或 .credentials.yaml

# 6. 恢复模型接口配置
docker compose cp ./cordis.patch.yml deepseek-harness:/data/dsh/home/.dsh/profiles/web/cordis.patch.yml
docker compose restart deepseek-harness
```

`cordis.patch.yml` 的完整内容备份见 `RESTORE.local.md` 附录（或旧卷
`$DSH_HOME/profiles/web/cordis.patch.yml`）。

## 7. 重建后自检

| 检查 | 期望 |
|---|---|
| `docker compose ps` | `(healthy)` |
| `ls /data/dsh/home/.dsh/profiles` | 有 `web` |
| 界面技能横幅 | **不出现**"核心技能套件缺失" |
| `docker compose exec deepseek-harness dsh --version` | `0.2.2-rc.1` |
| 模型下拉 | 能看到 `gpt-6-sol`、`monk-*`、`agnes-*`、`deepseek-v4.1-flash`（trae） |
| 默认模型 | `trae / deepseek-v4.1-flash / high` |

## 8. 已知的坑（重建时最容易踩）

1. **数据根变了**：ADR 0003 之后是 `/data/dsh/home/.dsh`。旧卷的
   `/data/dsh/profiles` 不会被读取，表现等同全新部署。
2. **不要设 `DSH_HOME`**：一旦设成不等于 `$HOME/.dsh` 的值，技能缺失横幅必然复现。
3. **`dsh` 命令要带 `HOME`**：`docker compose exec` 不会继承 entrypoint 的注入，
   务必写 `-e HOME=/data/dsh/home`。
4. **`@1panel/dsh-ctrl-enter-send` 的 `link:` 路径**：见 §5.1 的注意事项。
5. **API key 优先级**：`.credentials.yaml` > 进程环境 > `$cwd/.env` > `$DSH_HOME/.env`。
   UI 里存过就覆盖环境变量，重建时别两处都填了又疑惑为什么没生效。
6. **pnpm store** 走官方默认 `$HOME/.local/share/pnpm/store`；`/data/dsh/pnpm-store`
   已废弃，不要再建。
