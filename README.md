# NMPA-Search

通过 [Tencent BrowserSkill](https://github.com/Tencent/BrowserSkill) 调用真实 Chrome 浏览器，查询 [国家药品监督管理局](https://www.nmpa.gov.cn/datasearch/home-index.html#category=ylqx) 数据查询系统的 14 个分类。

支持：
- 医疗器械注册/备案（境内 + 进口）
- 医疗器械企业许可/备案（生产 + 经营）
- 一次性使用医疗器械产品
- 医疗器械网络交易服务第三方平台

---

## 仓库内容

| 文件 | 作用 |
|---|---|
| `SKILL.md` | Mavis / Claude Code / Codex / Cursor 等 agent harness 的 skill 源文件 —— 14 分类的通用执行路径 + 6 套 schema 矩阵 |
| `README.md` | 本文件：项目说明 + 用法 + 数据源 + 已知限制 |
| `LICENSE` | MIT |
| `.gitignore` | 排除 macOS / 编辑器 / Python 临时文件 |

**直接消费者**：任何支持 SKILL.md frontmatter 的 agent harness（[Mavis](https://MiniMax Code)、Claude Code、Codex、Cursor、OpenClaw、CodeBuddy、WorkBuddy、Pi、Hermes Agent 等）。把 `SKILL.md` 放到对应 harness 的 skills 目录（`browser-skill/SKILL.md`）即可触发。

---

## 14 分类全矩阵

| # | 分类 | 类型 | 输入字段 | 详情 schema | 实测样例 |
|---|---|---|---|---|---|
| 1 | 境内医疗器械（注册） | product | 注册证编号 / 注册人名称 / 产品名称 / 结构及组成 / 适用范围 / 备注 | A: 19 字段 | 粤械注准20252060547 |
| 2 | 境内医疗器械（注册历史数据） | product | 同 #1 | A: 19 字段（推测同 #1）| 未实测 |
| 3 | 境内医疗器械（备案） | product | 备案号 / 备案人名称 / 产品名称 / 产品分类名称 | B: 15 字段 | 粤中械备20250040 |
| 4 | 境内医疗器械（备案历史数据） | product | 同 #3 | B: 15 字段（推测同 #3）| 未实测 |
| 5 | 进口医疗器械（注册） | product | 注册证编号 / 注册人名称 / **代理人名称** / 产品名称 / 结构及组成 / 适用范围 / 备注 | A: 19 + 代理人 | 国械注进20163130718 |
| 6 | 进口医疗器械（注册历史数据） | product | 同 #5 | A: 19 + 代理人（推测同 #5）| 未实测 |
| 7 | 进口医疗器械（备案） | product | 备案号 / 备案人名称 / **代理人** / 产品名称 / 产品分类名称 | B: 16 + 代理人 | 国械备20170618号（迈菲牙科器械）|
| 8 | 进口医疗器械（备案历史数据） | product | 同 #7 | B: 16 + 代理人（推测同 #7）| 未实测 |
| 9 | 医疗器械生产企业（许可） | enterprise | 许可证编号 / 企业名称 | C: 13 字段 | 嘉思特 / 津药监械生产许20100058号 |
| 10 | 医疗器械经营企业（许可） | enterprise | 许可证编号 / 企业名称 | C: 13 字段 | 国药控股黄石 / 鄂黄食药监械经营许20200026号 |
| 11 | 医疗器械生产企业（备案） | enterprise | 备案凭证编号 / 企业名称 | D: 11 字段 | 未实测 |
| 12 | 医疗器械经营企业（备案） | enterprise | 编号 / 企业名称 | D: 11 字段 | 京海药监械经营备20240118号 |
| 13 | 一次性使用医疗器械产品 | product | 注册证编号/备案号 / 注册人/备案人名称 / 产品名称 | E: 22 字段（合并）| 国械注准20183141667 |
| 14 | 医疗器械网络交易服务第三方平台 | platform | 企业名称 / 网站名称 | F: 11 字段（含网站字段）| 北京京东叁佰陆拾度电子商务 |

**实测状态**：9/14 分类 + 完整查询 + 详情 schema 验证通过；4 个"历史数据"分类（#2 #4 #6 #8）需要历史证号（已过期/已注销）才能实测，schema 推测跟对应"现行"分类相同（NMPA 政策：历史数据只是把已注销/过期的证号迁移到历史分类，字段不变）。

---

## 6 套详情 schema 矩阵

### A. 产品注册类（#1 #2 #5 #6）— 19 字段（+代理人=21）

```
注册证编号
注册人名称
注册人住所
生产地址
产品名称
管理类别              ← "第二类" / "第三类"
型号规格
结构及组成/主要组成成分
适用范围/预期用途
产品储存条件及有效期
附件
其他内容
备注
审批部门             ← 国家药品监督管理局 / XX 省药品监督管理局
批准日期
生效日期
有效期至
变更情况
```

**进口类差异**（#5 #6）：在"生产地址"之后、"产品名称"之前多 `代理人名称` + `代理人住所` 两个字段。

### B. 产品备案类（#3 #4 #7 #8）— 15 字段（+代理人=16）

```
备案号
备案人名称
备案人注册地址
生产地址
产品名称/产品分类名称
型号规格/包装规格
产品描述/主要组成成分
预期用途
产品存储及有效期
产品技术要求
其他内容
备注
备案单位             ← 地市局 / 国家局
备案日期
变更情况
```

**进口备案**（#7 #8）独有字段（在"生产地址"之后、"产品名称"之前）：
```
代理人
代理人注册地址
```

实测样例（#7 进口备案）：国械备20170618号（迈菲牙科器械，瑞士 → 登士柏西诺德代理）

### C. 企业许可类（#9 #10）— 13 字段

```
许可证编号
企业名称
法定代表人
企业负责人
住所
经营场所 / 生产地址    ← 经营企业=经营场所，生产企业=生产地址
经营方式               ← 零售/批发/批零兼营
经营范围               ← 2002版 + 2017版 双套清单
库房地址
发证部门               ← XX 市/省市场监督管理局
发证日期
有效期限               ← 5 年
```

**生产企业 vs 经营企业**：
- #9 生产企业：字段值是`生产地址`、`生产范围`（如 `III类:13无源植入器械;II类:04骨科手术器械***`）
- #10 经营企业：字段值是`经营场所`、`经营范围`

### D. 企业备案类（#11 #12）— 11 字段

```
编号                    ← 字段名"编号"（不叫"许可证编号"）
企业名称
法定代表人
企业负责人
住所
经营场所 / 生产地址
经营方式
经营范围                ← 2002版 + 2017版
库房地址
备案部门                ← XX 区/市市场监督管理局
备案日期
```

**#11 生产企业备案 vs #12 经营企业备案**：仅"生产/经营"前缀差异。

### E. 一次性使用医疗器械产品（#13）— 22 字段（**合并字段**）

```
注册证编号/备案号               ← 合并显示
注册人/备案人名称                ← 合并显示
注册人住所/备案人注册地址        ← 合并显示
生产地址
代理人名称
代理人注册地址
产品名称
管理类别
型号规格
结构及组成/产品描述              ← 合并显示
适用范围/预期用途
产品储存条件及有效期
附件
产品技术要求
其他内容
备注
审批部门/备案单位               ← 合并显示
批准/备案日期                    ← 合并显示
有效期至
变更情况
```

**关键特点**：因为"一次性使用"分类合并了"注册 + 备案"两个类目，**字段名都带"/"分隔两种值**。

### F. 网络交易第三方平台（#14）— 11 字段

```
企业名称
法定代表人
主要负责人                    ← 注意：不是"企业负责人"
网站名称
网络客户端应用程序名
网站域名
网站IP地址
医疗器械网络交易服务第三方平台备案凭证编号
电信业务经营许可证或者非经营性互联网信息服务备案编号
注
```

实测样例：北京京东叁佰陆拾度电子商务有限公司 / 京东商城 / jd.com / （京）网械平台备字（2018）第00003号

---

## 用法

### 前提条件

1. macOS（或 Linux/Windows x64）
2. 安装了 [Tencent BrowserSkill](https://github.com/Tencent/BrowserSkill)：
   ```bash
   curl -fsSL https://raw.githubusercontent.com/Tencent/BrowserSkill/main/install.sh | sh
   ```
3. 在 Chrome 装好 BrowserSkill 扩展，扩展 popup 变绿色（连上 daemon）
4. 验证：
   ```bash
   bsk --version           # ≥ 0.1.11
   bsk doctor              # 全 ok
   ```

### 直接消费 SKILL.md

把 `SKILL.md` 放到你的 agent harness 期望的 skills 路径，例如：

| Harness | 路径 |
|---|---|
| [Mavis](https://MiniMax Code) | `~/.minimax/skills/browser-skill/SKILL.md` |
| Claude Code | `~/.claude/skills/browser-skill/SKILL.md` |
| Codex | `~/.codex/skills/browser-skill/SKILL.md` |
| Cursor | `~/.cursor/skills/browser-skill/SKILL.md` |
| OpenClaw | `~/.openclaw/skills/browser-skill/SKILL.md` |

或者直接用 [Tencent BrowserSkill](https://github.com/Tencent/BrowserSkill) 提供的 `bsk install-skill` 命令（会自动检测已安装的 harness 并写入对应路径）。

### 命令行直接调（不经过 agent）

```bash
# 1. 起 session
SID=$(bsk session start | tail -1)

# 2. 导航
bsk navigate --session "$SID" \
  "https://www.nmpa.gov.cn/datasearch/home-index.html#category=ylqx"
bsk wait-for-navigation --session "$SID" --wait-until load --timeout 15s
bsk wait-ms 3000

# 3. 切分类（如果不是默认的"境内医疗器械（注册）"）
bsk click --session "$SID" --selector 'a[title="<分类名>"]'
bsk wait-ms 3000   # 必须等分类切换

# 4. 填值
bsk fill --session "$SID" \
  --selector 'input[data-intro="输入需要查询的关键词"]' \
  --value "粤械注准20252060547"

# 5. 查询
bsk click --session "$SID" \
  --selector 'button[data-intro="点击查看查询结果"]'

# 6. 等结果列表（必须 5s，否则 ref 拿不到）
bsk wait-for-navigation --session "$SID" --wait-until load --timeout 15s
bsk wait-ms 5000

# 7. 抓结果
bsk snapshot --session "$SID" > /tmp/snap.txt
REF=$(grep 'button "详情"' /tmp/snap.txt | grep -oE '@e[0-9]+' | head -1 | tr -d '@')

# 8. 抓详情
bsk click --session "$SID" --ref "$REF"
bsk wait-for-navigation --session "$SID" --wait-until load --timeout 10s
bsk wait-ms 2000
bsk snapshot --session "$SID" | grep -E 'cell "'
```

**完整链路实测 ~12 秒**。

---

## 时序硬规则（不要重新探索）

1. **首屏渲染**：navigate 后 `wait-for-navigation --wait-until load` + `wait-ms 3000`（**不要用 `networkidle`，NMPA 有后台长轮询会超时**）
2. **切分类后等**：`click` 切分类后 `wait-ms 3000`（**等 DOM 重渲染，否则 fill 填到上一个分类**）
3. **查询后等 5s**：`click` 查询按钮后 `wait-for-navigation --wait-until load` + `wait-ms 5000`（**3s 不够，详情 ref 拿不到**）
4. **详情页等 2s**：`click` 详情后 `wait-for-navigation --wait-until load` + `wait-ms 2000`（等 table 渲染）

5. **selector 通用**：14 分类的输入框 (`input[data-intro="输入需要查询的关键词"]`) 和搜索按钮 (`button[data-intro="点击查看查询结果"]`) **完全不变**；切分类用 `a[title="<分类名>"]`

---

## 已知限制

| 限制 | 原因 | 解决 |
|---|---|---|
| 4 个"历史数据"分类（#2 #4 #6 #8）未实测 | 需要"已过期/已注销"的真实证号 | 搜"已注销注册证 公告" 或访问 NMPA 历史数据子页面 |
| 生产企业（备案）#11 未实测 | 缺"京药监械生产备"格式的真实号 | 找"京药监械生产备" + 4 位区代码 + 8 位数字 |
| 偶尔需要重新连接 Chrome 扩展 | daemon 长时间无活动 | 跑 `bsk doctor` 体检，按提示重连 |
| 不支持批量查 | NMPA 数据查询一次只能一个查词 | 用并行 session 切多 tab 模拟批量 |
| NMPA 偶尔改版 | 政府网站维护 | 重新跑一遍发现 selector 变化，更新 SKILL.md |

---

## 数据源声明

- **数据来源**：[国家药品监督管理局数据查询系统](https://www.nmpa.gov.cn/datasearch/home-index.html)
- **调用方式**：通过用户本机 Chrome 浏览器（共享登录态）经 Tencent BrowserSkill 桥接
- **不缓存数据**：每次查询都实时从 NMPA 拉取，结果不落库
- **不修改数据**：纯只读查询，不写任何 POST/PUT/DELETE 请求
- **公开数据**：NMPA 数据查询系统本身是政务公开服务

---

## 项目结构

```
NMPA-Search/
├── README.md            ← 本文件
├── SKILL.md             ← Mavis/Claude Code/Codex 等 harness 的 skill 源文件
├── LICENSE              ← MIT
└── .gitignore           ← 排除临时文件
```

---

## 关联项目

- [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) — 浏览器桥接层（CLI + Chrome 扩展 + 守护进程）
- [MiniMax Code](https://MiniMax Code) — 本 skill 设计的首选目标 agent harness

---

## License

MIT
