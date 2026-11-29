# FirstSun 协作交接说明

- 日期：2026-11-29（Asia/Singapore，UTC+8）
- 当前 `origin/main` 基线：`c35422d524af2747611b63be56ec2e61af6fd0e5`（2026-11-18 14:04 +0800，「按顾客和员工动线调整 README 截图」；在已合入的 [#31](https://github.com/HaiMingQAQ/FirstSun-thesis/pull/31) 之后）
- 上一份已合入 HANDOFF：[#17](https://github.com/HaiMingQAQ/FirstSun-thesis/pull/17)，日期 2026-11-06，当时基线为 `713248a5` / [#14](https://github.com/HaiMingQAQ/FirstSun-thesis/pull/14)。本文按当前 main 与仓外证据改写过时口径，不把后续未合入草稿写成既有成果。
- 本文是文档交接，不是验收报告全文。密码、密钥和私有 JSON 证据不写入仓库，只引用仓外路径。

## 仓库与协作入口

- GitHub：https://github.com/HaiMingQAQ/FirstSun-thesis
- 本地演示安装（当前 main 文档入口）：`docs/local-demo-install.md`
- 演示与隔离约定：写库只限隔离租户 `901` / 门店 `9101`；支付为模拟支付；语料与商品目录是演示数据，不能写成官方说明书、医学准确表述或生产数据。
- 本轮只更新本文件。不合并 main，不直接变基或合入现有草稿 PR。

## 从哪个版本开始

请从当前 `origin/main` 的 `c35422d5` 继续，不要把下列仍打开的草稿当成当前基线或已合入结果：

- [#20](https://github.com/HaiMingQAQ/FirstSun-thesis/pull/20) 仍为 **OPEN draft**：`fix: use exported Playwright CLI for OTC setup`，基于旧 main `de571ab9`，尚未合入。
- [#21](https://github.com/HaiMingQAQ/FirstSun-thesis/pull/21) 仍为 **OPEN draft**：`docs: 更新 HANDOFF OTC UI 证据与验收边界`，同样基于旧 main `de571ab9`，尚未合入。不要直接变基或合入 #21 来代替本次更新。

上一份 HANDOFF 里写「#15 / #16 仍为草稿」已经过时：二者均已于 2026-11-06 合入 main。[#13](https://github.com/HaiMingQAQ/FirstSun-thesis/pull/13) 已关闭且未合入。

当前 main 在 `#14` 之后已合入的 PR（合并时间均为 GitHub 记录的 UTC）：

| PR | 合并 commit | 合并时间（UTC） | 说明 |
| --- | --- | --- | --- |
| [#15](https://github.com/HaiMingQAQ/FirstSun-thesis/pull/15) | `c6962ca0ecad` | 2026-11-06 10:41 | 修复顾客端 `npm ci` 的 `package-lock.json` |
| [#16](https://github.com/HaiMingQAQ/FirstSun-thesis/pull/16) | `04b3659d4c00` | 2026-11-06 10:41 | 区分快照恢复与仓库 SQL 初始化，说明 108/109 张表口径 |
| [#17](https://github.com/HaiMingQAQ/FirstSun-thesis/pull/17) | `fec432efa01a` | 2026-11-06 10:38 | 更新当时的 HANDOFF（#6–#14 与 scoped OTC 账务） |
| [#18](https://github.com/HaiMingQAQ/FirstSun-thesis/pull/18) | `e16d9b31791d` | 2026-11-06 11:04 | OTC Playwright 一键测试方案（仅方案） |
| [#19](https://github.com/HaiMingQAQ/FirstSun-thesis/pull/19) | `de571ab95c86` | 2026-11-06 11:49 | 合入 fail-closed OTC Playwright 测试架 |
| [#22](https://github.com/HaiMingQAQ/FirstSun-thesis/pull/22) | `d520c540753f` | 2026-11-10 22:02 | 按当时 main 更新 README 并补充本地演示截图 |
| [#23](https://github.com/HaiMingQAQ/FirstSun-thesis/pull/23) | `5a7f68a8313b` | 2026-11-10 22:16 | README 补充 uni-app 顾客端（H5）手机截图 |
| [#24](https://github.com/HaiMingQAQ/FirstSun-thesis/pull/24) | `c6f5332e0e08` | 2026-11-11 12:53 | 同步订单拣货数量 |
| [#25](https://github.com/HaiMingQAQ/FirstSun-thesis/pull/25) | `7f3c42315927` | 2026-11-11 14:57 | 支持空库初始化与本机演示安装 |
| [#26](https://github.com/HaiMingQAQ/FirstSun-thesis/pull/26) | `fcf7d2d4a0df` | 2026-11-11 16:52 | 修复 Linux 初始化和 H5 本机验收配置 |
| [#27](https://github.com/HaiMingQAQ/FirstSun-thesis/pull/27) | `449b3937fcf4` | 2026-11-12 13:06 | 同机部署隔离与店长首页权限 |
| [#28](https://github.com/HaiMingQAQ/FirstSun-thesis/pull/28) | `4bb6fa3b1857` | 2026-11-12 13:39 | 交付完整演示商品目录、账号和历史样例 |
| [#29](https://github.com/HaiMingQAQ/FirstSun-thesis/pull/29) | `a6d232e1a188` | 2026-11-12 14:13 | 修正复测报告剩余四项 |
| [#30](https://github.com/HaiMingQAQ/FirstSun-thesis/pull/30) | `c41c70b9e5ba` | 2026-11-15 10:45 | 发布 14 个 OTC 商品与可引用的说明书查询（演示语料） |
| [#31](https://github.com/HaiMingQAQ/FirstSun-thesis/pull/31) | `1e2651d94f9a` | 2026-11-18 05:59 | 发布三端更新、演示商品与部署文档 |

`#31` 合入之后，main 上还有提交 `c35422d5`（2026-11-18 14:04 +0800）：按顾客和员工动线调整 README 截图。这是当前 `origin/main` 的 HEAD，不是另一次 PR 合入。

同一时期内，main 上还合入了顾客端展示与交互、模拟支付收银台、药品搜索、管理端隐藏未接入官方 AI 菜单，以及药品说明书 RAG / Qdrant 相关代码（含启动脚本纳入 qdrant/embedding）。这些是代码已在当前 main 的事实；能否对外写成「已验收」，以下文验证结果为准，不要照抄 README 里更满的功能表述。

## 已完成的主要能力（#6–#14 历史范围，仍是当前 main 的前身）

电脑顾客端已能浏览、搜索、加购、下单、看订单和处方申请列表。会员可登录、改密码。咨询室可建会话、拉取消息。处方申请可创建、查询。

管理端可按角色登录。药师可看咨询会话、回消息、审处方并填写意见。采购员可看供应商、创建采购单。收银可确认支付并入账。库管可看库存和商品资料。店长可看本店数据。店长创建门店、查看员工列表等能力，以当时 #14 及后续合入代码为准；后文 11-18 / 11-19 从零复测覆盖了四类角色登录等 HTTP/API 项，但不等于把 README 全部功能写成已验收。

管理端已去掉一些无关 AI 入口；后续提交又隐藏了未接入的官方 AI 知识库 / 工作流 / 聊天管理等菜单。不要把它理解成「管理端 AI 助手已正式验收」。

会员积分查询、药品资料和库存查询已有代码。积分商城、完整采购入库、完整盘点，以及真实支付 / 微信真机 / 公网，仍不能写成已完成。

## 已有验证结果

### 2026-10-26 历史记录

以下仍是 **2026-10-26、源码 `f836342209a9a7a699cc53aa083dc10245f1ef73`（短 SHA `f8363422`）** 的历史执行结果，不是对当前 `c35422d5` 的复测。后续交接更新都没有重跑。不要把这些分项重新归并成「后端 / 管理端 / 电脑顾客端」。

| 范围 | 结果 |
| --- | --- |
| 电脑端 Node 测试 | 207 通过 |
| 药店后端普通测试（73 类，H2/mock 等隔离测试） | 593 通过 |
| 药店 AI 离线测试（11 类） | 123 通过 |
| 管理端纯 Node 测试 | 22 通过 |
| 小程序 H5 纯 Node 测试 | 44 通过 |
| 演示服务只读 GET 冒烟 | 7 项通过 |

合计 989 条自动化测试记录和 7 项只读检查。未将真实 MySQL IT、页面实操、真实支付或供应商调用算入这些通过数。

后续 PR 核验（摘要，细节以当时记录为准）：

| PR | 核验摘要 |
| --- | --- |
| #6 | 顾客端咨询与处方申请主链路可用 |
| #7 | 管理端咨询接待与处方审核主链路可用 |
| #8 | 管理端商品资料与库存页面可展示 |
| #9 | 采购提交与收银入账主链路可用 |
| #10 | 会员状态与积分查询可用 |
| #11 | 无关 AI 入口已停用，弹窗已收窄 |
| #12 | 管理端咨询与审方页面会清理私有状态 |

当时仍记下的问题（部分可能已被后续 PR 处理，但本文不把「未再复测」写成「已修复」）：药店业务菜单可能受字典或权限数据影响；管理端个别菜单路径或组件缺失；收银确认支付后订单状态可能仍显示待付款，需现场再核。

### 2026-11-05：隔离库 OTC 账务 `RECONCILED_PASS`

在隔离租户 `901` / 门店 `9101` 上做了 OTC 模拟支付账务核对，结论是 `RECONCILED_PASS`。

- 订单：`163685` / `WX-9101-20261105-0001`，金额 9 元
- 范围：本地 API、模拟支付、SQL 账务；没有浏览器，也没有真实支付
- 日期：验收当天是 **2026-11-05**。2026-11-06 只是上一份已合入 HANDOFF 摘录该证据的日期，不要把账务通过写成 11-06 才做完。
- 证据在仓库外，例如 `/workspace/FirstSun-plans/otc-evidence-20261105/`（含 `otc-acceptance-closeout.json` 等）。私有 JSON 不要提交进仓库。

### 2026-11-07：Playwright OTC UI `PASS_OTC_UI`

不要再写「Playwright 未完成」或「补 Playwright UI E2E 才有结果」。

2026-11-07 已有仓外证据：`PASS_OTC_UI`。

- 会话：`1843`
- 成功 runId：`otc-timestamp-20261107T104745Z-883c5fed`
- 订单：`WX-9101-20261107-0004`（记录中的订单 4），金额 12.34 元
- 范围：仅租户 `901` / 门店 `9101`，模拟支付；不是真实支付，也不是三端完整演示
- 说明：首次一键未过，随后做了时间戳相关修复再通过。当时使用的适配器在仓外；main 已合入 `#19` 测试架，但 `#20`（导出 Playwright CLI）仍是基于旧 main 的草稿，尚未合入。不要把 `#20` 写成已合入，也不要把这次 UI 通过夸成「全仓库 Playwright 已绿」。
- 证据在仓库外：`/workspace/FirstSun-plans/otc-playwright-prep-20261106/evidence/timestamp-contract-20261107-1843/`（如 `COMPLETION-SUMMARY.txt`）。不要把密码、密钥或私有 JSON 交进仓库。

### 2026-11-18：Codex 从零安装（基线 `c35422d5`）

在共享电脑按当时 main `c35422d5` 从零搭过隔离环境。指定的 HTTP/API 项最终通过，但 **不是首次全绿**：`umask 077` 导致顾客端 nginx 出现 403，处理后才通过。

证据在仓库外：`/workspace/FirstSun-plans/scratch-install-20261118-main-gpt62/REPORT.md`。

### 2026-11-19：Cursor 从零复测（同一 SHA）`PARTIAL`

再次按 `c35422d5` 从零隔离复测，结论是 **PARTIAL**。核心 HTTP/API 通过，同时有告警。

当时记录的通过范围包括：49 次迁移、7 个服务健康、四类角色可登录、23 个商品及配图、OTC 模拟支付 / 拣货 / 核销、咨询、处方私有读取 / 审方 / 通知。浏览器、真机、说明书向量检索、真实支付、完整业务未在该次复测中验收。

- 新产生的模拟订单：`WX-9101-20261119-0001`（记录中另有订单号 `1900028`，龙珠软膏 ×1，16.90 元）
- 权限方面的经验：对外文件用 `0755`/`0644`，私有文件用 `0700`/`0600`，避免再踩 `umask 077`
- 告警与未测项以仓外报告为准，不要把 PARTIAL 写成全绿
- 证据在仓库外：`/workspace/FirstSun-plans/scratch-install-20261119-cursor/REPORT.md`

### 2026-11-19：三端浏览器手测未跑完

**不可写「三端浏览器完整演示已完成」。**

同日做过顾客端 PC、mall-uniapp H5、管理端的真实浏览器手测，结论是未完成 / PARTIAL：有效操作窗口很短，只留下 2 张真实截图；H5 视口未调通，管理端未测，登录后、支付、处方、咨询、AI 均未测到。桌面点击控制多次无进展，不能把机器自检通过写成点击已恢复。

证据在仓库外：`/workspace/FirstSun-plans/browser-ux-20261119-cursor/`（`REPORT.md`、`FINAL-STATUS.md` 及打包材料）。登录后补截图不在那次完成范围内。

### 2026-11-29：隔离环境 AI 对话 + 说明书向量检索 `PARTIAL`

在共享电脑按 `docs/local-demo-install.md`、源码 `c35422d5` 新建隔离栈（外层容器无宿主持载、无端口发布；内层独立 dockerd）。未导入 `firstsun-901-20261110.sql.gz`，未借用其它项目或 DeepCoding 密钥，未为刷绿改产品代码或 SQL。`PHARMACY_AI_API_KEY` 按计划留空。

- **说明书向量检索：有隔离环境接口证据，但不是正式医学验收，也不能写成官方说明书。** 管理端 reindex 成功（租户 901，29 个药品、149 个切片，`vectorStore=true`）。3 条演示问题的 search 接口均返回 4 条命中；其中「龙珠软膏孕妇能用吗」「多潘立酮有哪些注意事项」第一条即对应药品，「板蓝根颗粒有什么禁忌？」虽有返回但前几条是其它药品，相关度一般。语料是演示数据。
- **顾客端与管理端 AI 对话：仍未正式验收。** 顾客端 consult 的 HTTP/业务码为成功包装，但响应 `status=FAILED`，文案为「AI 查询暂时不可用……」。管理端 send-stream 返回 event-stream，随后是 `model_configuration` 错误（「本次未执行业务写入」）。这与未配置聊天模型密钥相符。
- 本轮没有做三端真实浏览器完整演示，也没有登录后补截图。不要把这次 API 证据写成三端演示已通过。
- 证据在仓库外：`/workspace/FirstSun-plans/ai-rag-acceptance-20261129-cursor/REPORT.md` 与 `evidence/RESULT.json`。不要把密码、密钥或私有 JSON 交进仓库。

### 尚未正式验收的能力

- **顾客端与管理端 AI 对话**：相关代码已合入当前 main，2026-11-29 隔离验收因未配置 `PHARMACY_AI_API_KEY` **仍未正式验收**。不要把「代码在仓库里」或「接口返回了 HTTP 200」写成「已经验收通过」，也不要照抄 README 里更满的功能表述。
- **说明书向量检索**：2026-11-29 已有隔离环境 reindex / search 接口证据（见上一节），但仍是演示语料，不能写成官方说明书、医学准确或生产数据；也不等于三端页面演示已通过。
- 真实支付、微信真机、公网部署：未做。
- 模拟数据、演示账号、演示订单都不是生产数据。

## 当前状态（相对当前 main `c35422d5`）

- 11-05 隔离库 OTC 账务：已有 `RECONCILED_PASS`（订单 `163685` / `WX-9101-20261105-0001`）。
- 11-07 Playwright OTC UI：已有仓外 `PASS_OTC_UI`（订单 `WX-9101-20261107-0004`，12.34 元）。不要再写 Playwright 未完成。
- 11-18 / 11-19 对当前 SHA 的从零安装：指定 HTTP/API 可通过；11-18 非首次全绿，11-19 为 PARTIAL 且有告警。
- 说明书向量检索：2026-11-29 隔离环境有 reindex / search 接口证据（PARTIAL 中的检索部分）；演示语料，非正式医学验收。
- 顾客端与管理端 AI 对话：代码已合入，因未配置聊天模型密钥，仍未正式验收。
- 三端浏览器完整演示：未完成（11-19 未跑完；11-29 本轮 API 验收也未覆盖浏览器）。
- 真实支付 / 真机 / 公网：未做。
- `#20`、`#21`：仍是基于旧 main `de571ab9` 的打开草稿，未合入。

## 后续待办

1. 说明书向量检索的隔离接口证据已写入 2026-11-29 一节。顾客端与管理端 AI 对话仍缺模型密钥，未正式验收；若要做成正式对话验收，需在隔离环境配置真实可用的 `PHARMACY_AI_API_KEY` 后再测，不要为刷绿改产品代码或 SQL，也不要借用其它项目密钥。
2. 三端浏览器完整演示、登录后补截图：仍未完成，不把 11-19 未完成手测或本次 API 证据写成已过。可在 11-29 同一隔离栈上补测，不要另开一套从零部署。
3. 真实支付、微信真机、公网：未做，不要提前写入成果。
4. 如需吸收 `#20` / `#21` 中仍有价值的内容，应基于当前 main 另开，不要直接变基或合入这两份旧草稿。
5. 历史记下的菜单 / 字典 / 收银展示问题，若还要引用，需在当前 main 上再核，不要只凭 10 月记录下结论。

## 下一位助手注意

- 只从当前 `origin/main`（`c35422d5`）继续；不要把 `#20` / `#21` 当成已合入或当前基线。
- 写库只限隔离租户 `901` / 门店 `9101`；不要把演示数据当成生产数据。
- 不要把密码、密钥、私有 JSON 证据提交进仓库；需要引用时只写仓外路径。
- 无证据不写成既有成果。README 的功能表述可以作入口提示，不能代替验收结论。
