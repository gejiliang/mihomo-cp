# Mihomo Control Plane (mihomo-cp)

[mihomo](https://github.com/MetaCubeX/mihomo) 代理的 Web 管理面板。通过结构化 UI 或原始 YAML 编辑器修改配置，使用 mihomo 二进制校验，一键发布变更。

[English](./README.md)

## 功能特性

- **代理节点管理** — 创建、编辑、删除、复制、排序代理节点（ss、vmess、vless、trojan、hysteria2、tuic 等），自动检测出口国家，支持单个和批量延迟测试。同一页面同时列出所有原生 `proxy-providers` 订阅节点（只读），按来源打标/筛选，协议筛选包含 AnyTLS，仅展示安全运行态元信息（不含 URL、服务地址或凭据），支持单节点与批量延迟测试。订阅节点不提供编辑/复制/删除/拖动排序，也不会复制进静态表；provider 加载失败或未知时明确显示「未知」（不伪装 0），静态节点仍可正常使用
- **策略组管理** — Selector、URLTest、Fallback、LoadBalance、Relay 类型策略组，支持拖拽排序成员
- **规则与规则集** — 完整的规则 CRUD（类型/匹配值/目标），规则集提供者管理
- **系统配置** — 通用设置、TUN、DNS、外部控制器等结构化配置界面
- **配置编辑器** — 直接编辑原始 YAML，与发布流程无缝集成
- **发布中心** — 差异预览、校验（结构化检查 + mihomo 二进制验证）、发布、取消更改、回滚、带日期前缀的版本历史（如 `20260324-1`）
- **总览仪表盘** — 活跃连接列表（支持关闭/快捷添加规则，自动刷新），代理节点延迟并发批量测试
- **运行状态监控** — 实时连接查看/搜索/关闭，策略组延迟测试与切换，运行中的规则/规则集，支持从连接快捷添加规则
- **流量统计与配额告警** — 按供应商跟踪每月流量配额：本地按节点统计（轮询 `/connections` 将增量归属到实际出口节点）、可选读取订阅 `subscription-userinfo` 头的供应商侧真实用量、计费周期支持刷新日 + 时分 + IANA 时区（如每月 10 日 12:00 Asia/Shanghai）、每日流量图表、阈值告警（每周期每阈值只发一次，支持 Bark / ntfy / webhook）
- **订阅管理** — 原生 `proxy-providers` 订阅的增删改与刷新：供应商上报用量、到期时间与配额人工补充、精确重置时刻（日/时/分 + IANA 时区）、剩余流量按 0 截断、未知不伪装成 0、仅写 draft 并沿既有 Publish Center 流程生效、订阅 URL 全程掩码不出服务端。另有**静态来源**类型：直接跟踪既有流量 provider（静态/存量节点集），不创建原生 provider、不改配置草稿（一切操作仅元数据，`draft_changed` 恒为 false），订阅链接仍由流量 provider 持有（不重复存储），节点数为按其 node_patterns 匹配到的静态节点，聚合型厂商计数器（如 Just My Socks JSON 的 `monthly_bw_limit_b`/`bw_counter_b`）会被解析，且不虚构方向流量、到期时间或厂商时区
- **节点出口 IP 评分** — 通过一次性隔离 mihomo 实例做真实完整出口测试（仅绑 loopback、无 TUN/DNS 劫持、运营者配置物理 underlay 接口与显式 DNS），调用 [Net.Coffee](https://ip.net.coffee) 公开接口：Claude 信任分（0–100，越高越可信；第三方公开评分，非 Anthropic 官方风险分）与综合 IP 情报（ASN、国家、住宅/机房、VPN/代理/Tor/滥用标记）。两个数据源独立校验响应 IP（精确 / 同网段 / 不匹配），按实际出口 IP 去重评分，7 天自动刷新、队列持久化可重启恢复、退避与 Retry-After 处理，支持手动单个/批量刷新
- **中英文切换** — 右上角下拉菜单一键切换语言
- **认证与权限** — JWT 登录，admin/readonly 角色，用户管理，修改密码
- **单文件部署** — 前端通过 `embed.FS` 嵌入，无需单独的 Web 服务器

## 技术栈

| 层级   | 技术                                                |
|--------|-----------------------------------------------------|
| 后端   | Go 1.22+，`net/http` 标准库路由，SQLite (modernc.org/sqlite) |
| 前端   | React 19，TypeScript，Vite，Tailwind CSS，shadcn/ui |
| 状态管理 | Zustand（认证、草稿、国际化）                        |
| HTTP   | ky（前端），标准库（后端）                            |
| 认证   | JWT（access + refresh token），bcrypt 密码加密       |

## 快速开始

### 前置依赖

- Go 1.22+
- Node.js 20+ 和 npm（或 pnpm）
- mihomo 二进制文件（用于配置校验）

### 构建

```bash
# 一键构建前后端
make build

# 或分步构建：
cd web && npm install && npm run build
cd .. && go build -o mihomo-cp ./cmd/mihomo-cp
```

### 交叉编译（Linux）

```bash
cd web && npm run build && cd ..
GOOS=linux GOARCH=amd64 go build -o mihomo-cp ./cmd/mihomo-cp
```

### 运行

```bash
./mihomo-cp -host 0.0.0.0 -port 8080 -db ./data/mihomo-cp.db
```

首次启动时通过 UI 创建管理员账户。

### 配置

登录后前往 **设置** 页面配置以下参数：

| 配置项           | 说明                        | 示例                       |
|------------------|-----------------------------|----------------------------|
| 配置文件路径     | mihomo 的 config.yaml 路径  | `/etc/mihomo/config.yaml`  |
| 工作目录         | mihomo 工作目录             | `/etc/mihomo`              |
| 二进制文件路径   | mihomo 可执行文件路径       | `/usr/local/bin/mihomo`    |
| 控制器地址       | mihomo 外部控制器端点       | `http://127.0.0.1:9090`   |
| 控制器密钥       | mihomo 控制器 API 密钥      | `your-secret`              |

### 配置文件权限

发布、自动恢复、回滚和丢弃操作统一以同目录临时文件原子替换 YAML，权限固定为 `0600`，保留已有 Unix owner/group；验证过程的临时配置也使用 `0600`。旧文件的宽权限会在下一次成功写入时收紧。写入失败不替换原文件；首次发布失败会删除新建文件，恢复失败会记录在发布历史中。

配置路径必须是普通文件（拒绝符号链接），控制面需要父目录的写入/执行权限，以及保留原 owner/group 的权限。mihomo 必须以配置所有者身份或具备读取权限的特权身份运行；另一个无特权账户无法读取 `0600` 文件。上线前核对两个服务身份及目录访问权限；发布、丢弃或回滚后，用 `stat -c '%a %U %G' /path/to/config.yaml` 检查 `600` 和预期 owner/group，并按实际 mihomo 服务身份验证 reload。本地假控制器测试不能证明部署环境中的身份访问能力。

### Docker

```bash
docker build -t mihomo-cp .
docker run -d -p 8080:8080 -v ./data:/app/data mihomo-cp
```

## 项目结构

```
cmd/mihomo-cp/          # 程序入口
internal/
  handler/              # HTTP 处理器（认证、代理、策略组、规则、发布、运行时、设置）
  middleware/           # JWT 认证、管理员权限、请求日志
  model/               # 数据模型（User、Proxy、ProxyGroup、Rule、RuleProvider 等）
  server/              # HTTP 服务器启动与路由注册
  service/             # 业务逻辑（认证、配置渲染、校验、发布、mihomo 客户端、GeoIP 检测）
  store/               # SQLite 数据访问层，自动迁移
web/
  src/
    api/               # API 客户端（基于 ky，类型化接口）
    components/        # React 组件（布局、代理、规则、发布、运行时、公共）
    i18n/              # 国际化（en.ts、zh.ts）
    pages/             # 路由页面（概览、代理、规则、设置、发布、运行时）
    stores/            # Zustand 状态管理（认证、草稿）
```

## 工作流程

1. **编辑** — 通过 UI 修改代理节点、策略组、规则、系统配置，或直接编辑 YAML
2. **预览** — 前往发布中心查看草稿与当前运行配置的差异
3. **校验** — 结构化校验（悬空引用、循环依赖检测）+ mihomo 二进制验证
4. **发布** — 写入配置文件并重载 mihomo；失败时自动回滚
5. **监控** — 查看实时连接、代理延迟、运行中的规则

## API 参考

所有接口以 `/api/` 为前缀，除特殊说明外均需认证。

| 方法   | 路径                              | 说明                      |
|--------|-----------------------------------|---------------------------|
| POST   | `/auth/login`                     | 登录（公开）              |
| POST   | `/auth/refresh`                   | 刷新令牌（公开）          |
| GET    | `/auth/me`                        | 当前用户信息              |
| PUT    | `/auth/change-password`           | 修改密码                  |
| GET    | `/proxies`                        | 代理节点列表              |
| POST   | `/proxies`                        | 创建代理节点              |
| GET    | `/proxy-groups`                   | 策略组列表                |
| POST   | `/proxy-groups`                   | 创建策略组                |
| GET    | `/rules`                          | 规则列表                  |
| POST   | `/rules`                          | 创建规则                  |
| GET    | `/rule-providers`                 | 规则集列表                |
| GET    | `/system-config`                  | 获取系统配置              |
| PUT    | `/system-config`                  | 更新系统配置              |
| GET    | `/publish/status`                 | 草稿变更状态              |
| GET    | `/publish/preview`                | 预览草稿 YAML 及差异      |
| POST   | `/publish/validate`               | 校验草稿                  |
| POST   | `/publish`                        | 发布草稿                  |
| POST   | `/publish/discard`                | 取消草稿更改              |
| POST   | `/publish/rollback`               | 回滚到上次成功版本        |
| GET    | `/publish/history`                | 发布历史记录              |
| GET    | `/runtime/connections`            | 实时连接列表              |
| GET    | `/runtime/proxies`                | 运行中的代理状态          |
| GET    | `/runtime/rules`                  | 运行中的规则              |
| GET    | `/runtime/providers`              | 运行中的规则集            |
| GET    | `/runtime/proxy-providers`        | 原生 proxy-providers 订阅节点安全只读清单 |
| GET    | `/runtime/proxy-providers/{provider}/{node}/healthcheck` | 订阅节点按 provider 定位的延迟测试（仅返回 delay） |
| GET    | `/settings`                       | 应用设置                  |
| PUT    | `/settings`                       | 更新应用设置              |
| GET    | `/settings/config-yaml`           | 获取配置 YAML（草稿或文件）|
| PUT    | `/settings/config-yaml`           | 保存配置 YAML 草稿        |
| DELETE | `/settings/config-yaml`           | 清除配置 YAML 草稿        |
| GET    | `/settings/users`                 | 用户列表（仅管理员）      |
| POST   | `/settings/users`                 | 创建用户（仅管理员）      |
| GET    | `/subscriptions`                  | 订阅列表（含状态） |
| POST   | `/subscriptions`                  | 创建订阅（写 draft；仅管理员） |
| GET    | `/subscriptions/providers`        | 可关联的原生 provider 列表 |
| GET    | `/subscriptions/{id}`             | 订阅详情 |
| PUT    | `/subscriptions/{id}`             | 更新订阅（写 draft；仅管理员） |
| DELETE | `/subscriptions/{id}`             | 删除订阅（组引用时 409 并返回引用；仅管理员） |
| POST   | `/subscriptions/{id}/refresh`     | 刷新订阅用量与节点（仅管理员） |
| GET    | `/node-scores`                    | 节点出口 IP 评分与队列状态 |
| GET    | `/node-scores/{id}`               | 单节点评分（id 需 URL 编码） |
| POST   | `/node-scores/{id}/refresh`       | 重新评分单个节点（仅管理员） |
| POST   | `/node-scores/refresh`            | 批量重新评分 `{ids}` 或 `{all}`（仅管理员） |

订阅与评分的完整接口契约见 [docs/subscription-score-api.md](docs/subscription-score-api.md)，含出口隔离设置（`isolation_interface`、`isolation_dns`）说明。
## 许可证

[MITNC-1.0](LICENSE)（`LicenseRef-MITNC-1.0`，MIT + NO CLAUDE License）。
