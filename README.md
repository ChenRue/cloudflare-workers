# Cloudflare Workers 工程集（cloudflare-workers）

> 收录跑在 Cloudflare Workers 上的各类小工程，每个子目录是一个可独立部署的项目

目录本身不参与部署，只作为工程索引。子目录可以是指向别处源码的软链（源码跟随其原仓库维护），也可以直接放工程本体；每个工程自带 `wrangler.toml`、`src/` 与 README，互不依赖。软链只在本地生效，不入库。

---

## 功能特性

- 一个工程一个 Worker，各自绑定、各自部署，提交历史互不纠缠
- 子目录既可放工程本体，也可软链到别处源码，索引层不放任何公共代码
- 凭证统一走 `wrangler secret put`，`.dev.vars` 与 `.wrangler/` 不入库
- `kv-manager` 提供跨平台远程 KV：EdgeOne 等拿不到 KV 的项目通过 HTTP 读写同一份 Cloudflare KV

---

## 环境要求

| 依赖 | 说明 |
| --- | --- |
| Cloudflare 账号 | Workers + KV，免费额度即可 |
| `wrangler` | 在各子工程目录内用 `npx wrangler` 调用，本地无需安装 |
| Node.js 18+ | 仅调用 wrangler 需要 |

---

## 项目结构

```text
cloudflare-workers/
├── kv-manager/                  # 独立仓库：远程 KV 管理器，HTTP 读写 Cloudflare KV
│   ├── wrangler.toml            # Worker 配置：入口、KV 命名空间绑定
│   ├── src/                     # Worker 源码，index.js 为入口
│   ├── client/                  # 给其他项目复用的远程 KV 客户端
│   └── README.md
├── sodamusic-share-resolver     # 软链：指向 ../sodamusic-share-resolver/cloudflare-workers（不入库）
└── README.md                    # 本索引
```

---

## 核心实现逻辑

```text
cloudflare-workers/
└── <工程名>/                   # 独立仓库，全小写 kebab-case，仓库名与目录名一致
    ├── wrangler.toml           # Worker 配置：入口、绑定、静态资源
    ├── src/                    # Worker 源码，index.js 为入口
    │   └── index.js
    ├── .dev.vars.example       # 本地凭证模板
    └── README.md               # 该工程自己的说明
```

本目录只做导航：子工程各自成一个 GitHub 仓库，源码与提交历史都在自己的仓库里，索引仓库只提交本 README。Cloudflare 以单个 Worker 目录为部署单位，`wrangler.toml` 决定入口与绑定，命令必须在对应的子目录里执行；软链目录由 `wrangler` 解析到真实路径后照常工作，只有 `[assets] directory` 这类相对路径要按真实目录计算。

---

## 模块与接口说明

| 工程 | 说明 | 技术栈 |
| --- | --- | --- |
| [kv-manager](https://github.com/ChenRue/kv-manager) | 远程 KV 管理器：把 Cloudflare KV 包成带鉴权的 HTTP 接口，按 `<app>:` 前缀隔离，供 EdgeOne Pages 等项目跨平台读写 | Cloudflare Workers + KV |
| [sodamusic-share-resolver](https://github.com/ChenRue/sodamusic-share-resolver/tree/main/cloudflare-workers) | 汽水音乐分享链接解析：代抓分享页、代理音频、`track_v2` 换完整版，前端同域托管（软链到 `MyProject/sodamusic-share-resolver/cloudflare-workers`，源码在该仓库） | Cloudflare Workers + Assets |

各工程的接口、配置与部署细节见其仓库内的 README，索引只负责导航，不放公共代码。

---

## 如何启动

**新增工程**

1. 在本目录下新建 `<工程名>/`，全小写 kebab-case，仓库名与目录名一致；若源码在别的项目里维护，则建同名软链指过去
2. 内部放 `wrangler.toml`、`src/` 与 README，源码放 `src/`，凭证只走 secret
3. 在该工程目录内初始化 git 并推送独立仓库，然后部署：

```bash
cd <工程名>
git init -b main
git add -A && git commit -m "初始化<工程定位>"
git remote add origin git@github.com:ChenRue/<工程名>.git
git push -u origin main
npx wrangler deploy
```

4. 回到本 README 的「模块与接口说明」补一行，链接指向该工程的仓库地址

**本地开发**

```bash
cd <工程名>
cp .dev.vars.example .dev.vars    # 填写该工程需要的凭证
npx wrangler dev                  # 默认 http://localhost:8787
```

---

## 如何关闭

- 单个工程下线：`npx wrangler delete`，或在 Cloudflare 控制台删除对应 Worker
- 只停接口：清空该工程的 secret，相关能力立刻失效，其余路由不受影响
- 本地停服：`Ctrl+C` 结束 `wrangler dev`

---

## 常见问题

**Q：能否在本目录直接部署**

- 不能，Cloudflare 以单个 Worker 目录为部署单位；进入对应子目录执行 `wrangler` 命令

**Q：软链目录会不会影响 wrangler**

- 不会。`wrangler` 按 `wrangler.toml` 定位入口，软链解析到真实路径后正常工作；注意 `[assets] directory` 是相对真实目录的路径

**Q：为什么软链没有提交到仓库**

- 软链指向仓库外的源码目录，推上去会是坏链接。本目录的 `.gitignore` 已排除它，源码由各自仓库维护

**Q：子目录里多个工程能共用一个 Worker**

- 技术上可以合并路由，但部署归属与版本会纠缠；默认一个工程一个 Worker

---

## 声明

本目录为个人 Cloudflare Workers 试验工程集合，各子工程的使用与授权见其自身 README。
