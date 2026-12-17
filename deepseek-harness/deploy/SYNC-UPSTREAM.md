# 与上游同步（1Panel-dev/runtime）

本仓库 `kjeung/runtime` 是上游 `1Panel-dev/runtime` 的 fork，默认分支 **`main`**：

```
1Panel-dev/runtime : dev ──(merge/rebase)──▶ kjeung/runtime : main
                                             ├── deepseek-harness/   改造后的镜像源码
                                             ├── deepseek-harness/deploy/   部署编排与文档
                                             ├── .github/workflows/  构建 + 每日同步 workflow
                                             └── （上游其它镜像源码原样保留）
```

只有**一个**仓库：部署文件在 `deepseek-harness/deploy/`，镜像源码在 `deepseek-harness/`，compose 的构建上下文是仓库根。

## 1. remotes 约定

```bash
git remote -v
# origin   = https://github.com/kjeung/runtime.git      （本仓库）
# upstream = https://github.com/1Panel-dev/runtime.git  （上游）
```

没有 `upstream` 时：

```bash
git remote add upstream https://github.com/1Panel-dev/runtime.git
```

## 2. 自动化（已启用）

`.github/workflows/sync-upstream.yml`：

- 每天 **03:17 UTC** + 手动 `workflow_dispatch`；
- `fetch upstream dev`；`main` 已包含就结束；
- 否则把 `upstream/dev` **merge** 到 `sync/upstream-<sha>`，跑自检后 push，并向 `main` 开 **PR**
  （PR 列出上游新提交、dsh 版本漂移警告、合并后要做的事）；
- merge 冲突时中止并开 **issue**「upstream dev@<sha> needs a manual merge」；
- 已有 open PR/issue 时不重复开。

为什么用 merge：rebase 后的分支与 `main` 没有祖先关系，PR 合并会产生重复提交；merge 可 fast-forward。
想要线性历史时本地跑 `deepseek-harness/deepseek-harness/deploy/scripts/sync-upstream.sh`（rebase），之后的 rebase 会自动丢掉 merge 提交，两种方式可共存。

> 定时工作流只在**默认分支**运行，所以本仓库默认分支是 `main`（不是上游的 `dev`）。
> 副作用：网页 **Sync fork** 等价于「merge upstream/dev 进 main」，与工作流同一模型。

**合并 PR 之后**：不需要再同步任何「部署仓库」——`deepseek-harness/deploy/` 就在同一分支里。
直接重新构建即可：

```bash
git pull
cd deepseek-harness/deploy && docker compose build && docker compose up -d
```

## 3. 手动同步（一行命令）

```bash
deepseek-harness/deploy/scripts/sync-upstream.sh            # fetch + rebase + 自检/测试 + 重新导出 patches
deepseek-harness/deploy/scripts/sync-upstream.sh --push     # 再 force-with-lease 推 main
deepseek-harness/deploy/scripts/sync-upstream.sh --skip-tests
```

脚本做的事：

1. `git fetch upstream dev`；
2. 若上游前进：把 `main` **rebase** 到 `upstream/dev`（冲突时停下并给出指引）；
3. 自检 + 14 个代理测试（本机无 dsh 包时跳过；镜像构建期还会跑）；
4. 重新导出 `deepseek-harness/deploy/patches/image-source.diff`、`main.bundle`，更新 `deepseek-harness/deploy/patches/BASE`；
5. `--push` 时 `git push --force-with-lease origin main`。

脚本不会自动解决冲突，也**不会**自动改 `DSH_VERSION`。
脚本需要**完整历史**（浅克隆 `git fetch --unshallow` 后再用）；纯部署用浅克隆没问题。

## 4. 冲突处理（可预期，集中在这几个文件）

| 文件 | 冲突原因 | 处理原则 |
|---|---|---|
| `deepseek-harness/Dockerfile` | 上游改 Caddy 阶段/版本、包列表；**上游的 `ENV DSH_HOME=/data/dsh`** | **删除**上游新增的 Caddy 相关行；保留本分支的 node-proxy COPY、8080、`/healthz`，以及 `dsh-market` 阶段与 COPY。**删除上游的 `DSH_HOME`/`XDG_*`/`npm_config_store_dir` ENV 行，并保留 `ENV HOME` 之外的现状（ADR 0003）** |
| `deepseek-harness/docker-entrypoint.sh` | 上游改认证/证书逻辑；上游在 `gosu node env` 里注入 `DSH_HOME=/data/dsh` | 保留本分支：无用户名密码、无 CA、启动 node-proxy；保留 uid/gid、就绪等待、`--trusted-host`、`ONEPANEL_DSH_AUTH_PROXY`，以及数据卷属主修复与 dshmarket 链接。**删掉上游注入的 `DSH_HOME=`，只留 `HOME=`（ADR 0003）**。上游 0.3 起生成 `ONEPANEL_DSH_PROXY_TOKEN` 并交给 Caddy；本分支改为入口生成同一随机令牌，同时传给 dsh 后端与 node-proxy（node-proxy 向上游注入 `X-1Panel-Dsh-Token` 并剥离客户端伪造头） |
| `deepseek-harness/dsh` | 上游包装脚本写死 `HOME=/data/dsh/home DSH_HOME=/data/dsh` | 保留 `HOME` 注入，**删掉 `DSH_HOME`**（ADR 0003）；上游若重构该脚本，按同一原则改 |
| `deepseek-harness/test-runtime.mjs` | 上游改 Caddy 测试 | 保留 PDF 用例 + 本分支代理用例 |
| `deepseek-harness/web-market.cordis.patch.yml` | 上游没有这个文件 | fork 新增；保留 overlay 的 `dsh-market` 行与 `allowRestart: false` |
| `deepseek-harness/test-market.mjs` | 上游没有这个文件 | fork 新增；构建期由 Dockerfile 调用 |
| `deepseek-harness/patch-dsh-authenticated-settings.mjs` | 上游/DSH 改补丁字符串 | 见第 5 节；0.2.x 走 `isAuthenticated()` 分支，0.3+ 走 authentication provider + `ONEPANEL_DSH_PROXY_TOKEN` 分支，两分支都需保留 |
| `deepseek-harness/patch-dsh-manifest-sse.mjs` | 上游/DSH 改 Web index 或 HMR SSE | 见第 5 节；manifest link 必改，HMR 旧 SSE close handler 存在时才补心跳，0.3+ 的新 WebSocket stream 直接跳过 |
| `.github/workflows/deepseek-harness-release.yml` | 上游改 tag/输入 | 保留：独立镜像仓库名、`:<dshVersion>` + `:plain` 别名、context |
| `deepseek-harness/deploy/**` | 上游没有这个目录 | 一般不会冲突 |

`deepseek-harness/Caddyfile` 已删除；上游若修改它，保持删除即可。

## 5. dsh 版本升级（最需要注意的一步）

上游 workflow 的 `dshVersion` 默认值变化时，脚本与同步 workflow 都会打印警告。升级前：

1. **补丁可能失效**：`patch-dsh-authenticated-settings.mjs` 用精确字符串匹配修改 0.2.x 的 `isAuthenticated()` 或 0.3+ 的 authentication provider（`connectionCtx.inject(["webServer"]` 钩子）以及 PDF worker，
   `patch-dsh-manifest-sse.mjs` 用精确字符串匹配修改 Web index 的 manifest link 与旧 HMR SSE 的 close handler（0.3+ 已改为 WebSocket stream，仅当旧 handler 不在且新插件标记存在时跳过）；
   DSH 源码形状一变，镜像构建期（`Dockerfile` 里执行这两个脚本）会直接失败——这是 fail-fast。
   需要在 `deepseek-harness/` 里更新对应匹配字符串。
2. **行为可能变化**：DSH 的 WebSocket 路径、`/api` 栅栏、gzip、300 MiB 上限都依赖 DSH 实现。
   0.3 起页面/RPC/WebSocket 升级改由 authentication provider 认证：入口必须把同一 `ONEPANEL_DSH_PROXY_TOKEN` 同时传给 dsh 与 node-proxy，否则除回环 `GET /` 外全部 401；
   升级后必须重跑端到端（见下）再发布。
3. 更新默认版本：`deepseek-harness/deploy/docker-compose.yml` 的 `DSH_VERSION`、`deploy/.env.example`、
   `.github/workflows/deepseek-harness-release.yml` 的 `dshVersion` 默认值，保持三者一致。
3.5 **桌面集成也要复核**（与 dsh 版本绑定）：
   - `deepseek-harness/plugins/dsh-browser-desktop/index.js` 依赖 `ctx.webServer.register({kind:'prefix'})` 与
     `ctx.webServer.registerUpgrade({path})`（`@deepseek-ai/dsh-host-webserver`）。构建期会 import 真实的
     `@deepseek-ai/dsh-host-webserver` 并断言这两个方法存在（不是 mock），同时用临时 `HOME`（**不设 `DSH_HOME`**，ADR 0003）跑一次
     `dsh web --patch … --dump-config` 验证 overlay 仍能合成，并断言 `$HOME/.dsh/profiles` 出现；API 或 patch 语义变化会在构建期失败，
     这时按新 API 改写静态路由与 RFB 桥接的挂载方式。
   - `deepseek-harness/web-desktop.cordis.patch.yml` 依赖 `insert` + `disabled: !!js …` 的 patch 语义，
     且行名是**镜像内绝对路径**（`/opt/…/index.js`、`…/dsh-browser-use/lib/index.js`）：Cordis loader
     必须继续接受路径行，client-modules 必须继续从行所指文件最近的 `package.json` 读取 `dsh.client`
     （构建期 `test-market.mjs` 断言路径存在，部署冒烟检查 roster 里出现 `browser-desktop/client.js`）。
   - Browser Use 两个包必须与 `DSH_VERSION` 同版本安装（Dockerfile 的 `browser-use` 阶段），
     且 Playwright MCP 的 `mode: attach` / `endpoint` 配置键仍受支持。
   - 构建期会跑 `node --test /tmp/test-dsh-desktop.mjs`（路径几何、静态资源越权、帧编解码、真实 WS↔TCP 桥接、
     路由注册），失败即阻断发布。
3.6 **插件市场版本要单独复核**（`DSH_MARKET_VERSION`，与 `DSH_VERSION` 解耦）：
   - dshmarket 的 peer 范围写成 `^0.2.1-rc.1` 这类预发布区间；DSH 升到 `0.2.2-alpha.x` 时**不一定满足**
     （semver 预发布规则：不同 patch 的预发布版本不会落入 `^0.2.1-rc.1`），要同步升 `DSH_MARKET_VERSION`
     并确认它声明的 dsh 版本下限；
   - 三个默认值保持一致：`deepseek-harness/Dockerfile` 的 `ARG DSH_MARKET_VERSION`、
     `deploy/docker-compose.yml` 的 `DSH_MARKET_VERSION`、`.github/workflows/deepseek-harness-release.yml`
     的 `dshMarketVersion` 输入（`deploy/scripts/sync-upstream.sh` 会检查前两者）；
   - 构建期会跑 `node --test /tmp/test-dsh-market.mjs`（包身份/bundle 声明/Web 客户端/overlay
     绝对路径与镜像文件存在性）和两个 overlay 的 `--dump-config` 组合，并用 DSH 的
     `evaluatePluginCompatibility` 校验 dshmarket 与当前 DSH 的 peer/engines；失败即阻断发布。
4. 构建镜像并 `docker compose up -d`，确认日志出现
   `DeepSeek Harness is available at http://…:8080`。

端到端回归（本机有 dsh 时）：

```bash
# 0) 复制本机 dsh 到临时目录并打上镜像的构建期补丁（不要改全局安装）
export DSH_E2E=/tmp/dsh-e2e
rm -rf "$DSH_E2E" && cp -a /usr/local/lib/node_modules/@deepseek-ai/dsh "$DSH_E2E"
# /tmp/dsh-browser-compat 需先安装 core-js@3.51.0 + esbuild@0.28.2
GODEBUG=asyncpreemptoff=1 node deepseek-harness/patch-dsh-authenticated-settings.mjs "$DSH_E2E" /tmp/dsh-browser-compat
node deepseek-harness/patch-dsh-manifest-sse.mjs "$DSH_E2E"

# 终端 1：真实 dsh（与 entrypoint 一致：后端和代理共用同一个随机令牌）
export ONEPANEL_DSH_PROXY_TOKEN=e2e-token
HOME=$PWD/.e2e/dsh/home ONEPANEL_DSH_AUTH_PROXY=1 ONEPANEL_DSH_PROXY_TOKEN=$ONEPANEL_DSH_PROXY_TOKEN \
  node --expose-internals "$DSH_E2E/lib/bin.js" web --no-open \
  --host 127.0.0.1 --port 4599 --trusted-host 127.0.0.1:4599 example.test
# 终端 2：代理（必须携带同一个令牌，否则上游 401）
PROXY_LISTEN_HOST=127.0.0.1 PROXY_LISTEN_PORT=8096 PROXY_BACKEND_PORT=4599 \
  PROXY_ALLOWED_HOSTS=example.test ONEPANEL_DSH_PROXY_TOKEN=$ONEPANEL_DSH_PROXY_TOKEN \
  node deepseek-harness/node-proxy.mjs
# 终端 3：验证
curl -fsS -H 'Host: example.test' http://127.0.0.1:8096/healthz
curl -fsS -X POST -H 'Content-Type: application/json' -H 'Host: example.test' \
  -H 'Origin: http://example.test' \
  -d '{"type":"client-request","rpcId":"1","method":"settings/describe","payload":{"args":{}}}' \
  http://127.0.0.1:8096/api/settings/describe | head -c 120
node deepseek-harness/deploy/prototype/ws-test.mjs 8096 example.test http://example.test   # 期望 101
```

## 6. 验证同步结果

```bash
# 自动化状态
gh run list --repo kjeung/runtime --workflow sync-upstream.yml --limit 3
gh pr list --repo kjeung/runtime --base main --state open
# 本地源码
git log --oneline -3
git rev-parse upstream/dev main
cat deepseek-harness/deploy/patches/BASE
git status                       # 应为干净
```
