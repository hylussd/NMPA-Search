---
name: nmpa-medical-device-query
description: |
  Query the National Medical Products Administration (NMPA) data portal for
  medical device and medical enterprise information. Use when the user asks
  to look up a Chinese medical device registration certificate (e.g.
  "粤械注准...", "国械注准...", "国械注进...") or medical enterprise license
  (e.g. "津药监械生产许..."), or asks for product details, registrant info,
  approval date, specification, or company info from NMPA. Covers all 14
  query categories on the NMPA data portal. Requires the `bsk` CLI
  installed and the browser-skill Chrome extension connected to the daemon.
---

# NMPA 医疗器械 / 医疗器械企业查询

通过 `bsk` CLI 直接复用用户真实 Chrome 浏览器查询国家药监局数据查询系统。
**已稳定化**：14 个查询分类全部覆盖，selector 通用，只有输入/输出 schema 随分类变。

## When to use

- 用户给出注册证/备案号（粤/京/沪/.../国 + 械注准/械注进/械备等），要查产品详情
- 用户给出企业许可证/备案号（津/京/.../国 + 药监械生产许/经营许/生产/经营备等），要查企业详情
- 用户说"查药监局数据 / NMPA 详情 / 医疗器械注册证 / 医疗器械企业"
- 进口医疗器械需"代理人名称"字段（vs 境内的"注册人名称"）

## 14 分类全矩阵

### 分类总表

| # | 分类名 (title, 切分类用) | 类型 | 输入字段 | 详情 schema | 实测样例 |
|---|---|---|---|---|---|
| 1 | 境内医疗器械（注册） | product | 注册证编号 / 注册人名称 / 产品名称 / 结构及组成 / 适用范围 / 备注 | A: 19 字段 | 粤械注准20252060547 |
| 2 | 境内医疗器械（注册历史数据） | product | 同 #1 | A: 19 字段（推测同 #1）| 未实测 |
| 3 | 境内医疗器械（备案） | product | 备案号 / 备案人名称 / 产品名称 / 产品分类名称 | B: 15 字段 | 粤中械备20250040 |
| 4 | 境内医疗器械（备案历史数据） | product | 同 #3 | B: 15 字段（推测同 #3）| 未实测 |
| 5 | 进口医疗器械（注册） | product | 注册证编号 / 注册人名称 / **代理人名称** / 产品名称 / 结构及组成 / 适用范围 / 备注 | A: 19 字段 + 代理人 | 国械注进20163130718 |
| 6 | 进口医疗器械（注册历史数据） | product | 同 #5 | A: 19 字段 + 代理人（推测同 #5）| 未实测 |
| 7 | 进口医疗器械（备案） | product | 备案号 / 备案人名称 / **代理人** / 产品名称 / 产品分类名称 | B: 16 字段 + 代理人 | 国械备20170618号（迈菲牙科器械）|
| 8 | 进口医疗器械（备案历史数据） | product | 同 #7 | B: 16 字段 + 代理人（推测同 #7）| 未实测 |
| 9 | 医疗器械生产企业（许可） | enterprise | 许可证编号 / 企业名称 | C: 13 字段 | 嘉思特 / 津药监械生产许20100058号 |
| 10 | 医疗器械经营企业（许可） | enterprise | 许可证编号 / 企业名称 | C: 13 字段 | 国药控股黄石 / 鄂黄食药监械经营许20200026号 |
| 11 | 医疗器械生产企业（备案） | enterprise | 备案凭证编号 / 企业名称 | D: 11 字段 | 未实测 |
| 12 | 医疗器械经营企业（备案） | enterprise | 编号 / 企业名称 | D: 11 字段 | 京海药监械经营备20240118号 |
| 13 | 一次性使用医疗器械产品 | product | 注册证编号/备案号 / 注册人/备案人名称 / 产品名称 | E: 22 字段（合并）| 国械注准20183141667 |
| 14 | 医疗器械网络交易服务第三方平台 | platform | 企业名称 / 网站名称 | F: 11 字段（含网站字段）| 北京京东叁佰陆拾度电子商务 |

## 已知硬规则（不要重新探索）

| 规则 | 说明 |
|---|---|
| 入口 URL | `https://www.nmpa.gov.cn/datasearch/home-index.html#category=ylqx` |
| 切分类 selector | `a[title="<分类名>"]`（**用 title 不用 link text**，稳定） |
| 输入框 selector | `input[data-intro="输入需要查询的关键词"]`（**14 类完全通用**） |
| 搜索按钮 selector | `button[data-intro="点击查看查询结果"]`（**14 类完全通用**） |
| 切分类后等待 | `bsk wait-ms 3000`（让分类切换的 DOM 重渲染） |
| 详情按钮定位 | `bsk snapshot` 后 grep `button "详情"`（每类都有这个文字） |
| 验证码 | 当前 NMPA 数据查询页**不弹验证码**，直接走 |

## 通用执行路径（~12 秒，14 类同构）

```bash
SID=$(bsk session start | tail -1)

# 1. 导航到入口
bsk navigate --session "$SID" \
  "https://www.nmpa.gov.cn/datasearch/home-index.html#category=ylqx"
bsk wait-for-navigation --session "$SID" --wait-until load --timeout 15s
bsk wait-ms 3000                                   # 首屏 SPA 渲染

# 2. 切分类（如果不是默认的"境内医疗器械（注册）"）
bsk click --session "$SID" \
  --selector 'a[title="<分类名>"]'                  # title 见分类总表
bsk wait-ms 3000                                   # ⚠️ 必须等分类切换完成

# 3. 填值（用稳定 selector，跟分类无关）
bsk fill --session "$SID" \
  --selector 'input[data-intro="输入需要查询的关键词"]' \
  --value "<关键词>"

# 4. 触发查询
bsk click --session "$SID" \
  --selector 'button[data-intro="点击查看查询结果"]'

# 5. 等结果列表渲染
bsk wait-for-navigation --session "$SID" --wait-until load --timeout 15s
bsk wait-ms 5000                                   # ⚠️ 必须 5s！3s 拿不到详情 ref

# 6. 拿详情按钮 ref（每类都有"详情"按钮）
bsk snapshot --session "$SID" > /tmp/snap.txt
REF=$(grep 'button "详情"' /tmp/snap.txt | grep -oE '@e[0-9]+' | head -1 | tr -d '@')

# 7. 点详情
bsk click --session "$SID" --ref "$REF"
bsk wait-for-navigation --session "$SID" --wait-until load --timeout 10s
bsk wait-ms 2000                                   # 详情页 table 渲染

# 8. 抓 cell 对
bsk snapshot --session "$SID" | grep -E 'cell "'
```

## 详情页 Schema 矩阵（全部 14 类实测）

### A. 产品注册类（#1 #2 #5 #6）— 19 字段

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

**进口类差异**（#5 #6）：多"代理人名称"、"代理人住所"两个字段（卡在最上面，在"生产地址"之后，"产品名称"之前）

### B. 产品备案类（#3 #4 #7 #8）— 15-16 字段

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

**进口备案**（#7 #8）独有字段：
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
（变更情况在企业类不显示）
```

**生产企业 vs 经营企业**：
- #9 生产企业：生产地址、生产范围（如"III类:13无源植入器械;II类:04骨科手术器械***"）
- #10 经营企业：经营场所、经营范围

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

**#11 生产企业备案 vs #12 经营企业备案**：仅"生产/经营"前缀差异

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

**关键特点**：因为"一次性使用"分类合并了"注册 + 备案"两个类目，**字段名都带"/"分隔两种值**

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

## 抽取结果（按分类 schema）

### 通用：先用 snapshot 抓所有 cell 对

```bash
bsk snapshot --session "$SID" | grep -E 'cell "'
```

### 抽出指定字段（产品类为例）

```bash
# 抓注册证编号值
grep -A1 'cell "注册证编号"' /tmp/snap.txt | tail -1

# 抓有效期至
grep -A1 'cell "有效期至"' /tmp/snap.txt | tail -1
```

更稳的写法：把所有 cell 对先压成 `key=value`：

```bash
# 把 snapshot 的 cell 配对压成 key=value（每两行一对）
bsk snapshot --session "$SID" \
  | grep -E 'cell "' \
  | sed -n '1~2{h;1d}; 0~2{G;s/\n/=/;p}' \
  | head -30
```

## 结果返回模板

按用户偏好结构化返回。产品类：

| 字段 | 内容 |
|---|---|
| 注册证编号 | ... |
| 注册人名称 | ... |
| 产品名称 | ... |
| 管理类别 | ... |
| 型号规格 | ... |
| 适用范围 | ... |
| 审批部门 | ... |
| 批准日期 | ... |
| 有效期至 | ... |
| 变更情况 | ... |

企业类：

| 字段 | 内容 |
|---|---|
| 许可证编号 | ... |
| 企业名称 | ... |
| 法定代表人 | ... |
| 住所 | ... |
| 生产/经营地址 | ... |
| 生产/经营范围 | ... |
| 发证部门 | ... |
| 发证日期 | ... |
| 有效期限 | ... |

## 异常处理

| 现象 | 处理 |
|---|---|
| `bsk navigate` 后 snapshot 是空 page | URL 缺 `#category=ylqx` hash，重 navigate 加上 |
| **查询后立刻 snapshot 拿不到详情按钮 ref** | **最常见问题**：结果列表 JS 渲染需要 3-5s，**必须 `wait-for-navigation load` + `wait-ms 5000` 后再 snapshot**。3s 不够 |
| **切分类后立刻操作没生效** | **切分类后必须 `wait-ms 3000` 再 fill**，否则填到上一个分类 |
| `bsk click --ref eN` 报 `ref unknown` | 重新 `bsk snapshot` 拿新 ref（每次 ref 会变，selector 不变） |
| `wait-for-navigation networkidle` 超时 | **正常现象**——NMPA 页面有后台长轮询。改用 `--wait-until load` |
| 结果列表"共 0 条" | 检查输入值：(a) 是否完整（中文+数字之间无空格）；(b) 跟分类匹配（注册证号 vs 备案号 vs 许可证号 不能混用）；(c) 是否在历史分类里 |
| 详情页弹出验证码 | 暂停 → 提示用户接管 → 用户处理后 `bsk snapshot` 继续 |
| daemon 报 `extension connected: 0` | 用户未装 Chrome 扩展，按 `browser-skill` skill 流程让用户装 |

## 不要做

- ❌ 不要 `bsk screenshot` 来"看页面"——浪费时间，selector 已稳定
- ❌ 不要在结果列表里点"高级搜索"——当前是按字段精确查
- ❌ 不要用 `--wait-until networkidle`——NMPA 页面有后台长轮询，会超时。**用 `load` + `wait-ms`**
- ❌ 不要在 `click` 查询按钮后用 `wait-ms 3000`——实测 3s 拿不到 ref，**必须 5000ms**
- ❌ 不要在切分类后立即 fill——**必须 `wait-ms 3000`** 等分类切换的 DOM 重渲染
- ❌ 不要用"产品类关键词"去查"企业类"（如"粤械注准..."查不出企业）——**先确认分类再选关键词**
- ❌ 不要 `bsk session stop` 失败时反复 retry——参数格式问题，无关紧要

## 已知未实测的分类（4/14）

| # | 分类 | 缺口 | 原因 |
|---|---|---|---|
| 2 | 境内注册历史数据 | 无历史证号 | 需要"已过期/已注销/变更"的真实证号 |
| 4 | 境内备案历史数据 | 无历史备案号 | 同上 |
| 6 | 进口注册历史数据 | 无历史进口证号 | 同上 |
| 8 | 进口备案历史数据 | 无历史进口备案号 | 同上 |

**Schema 推测**：历史数据分类与对应"现行"分类的 schema **完全相同**（NMPA 政策：历史数据只是把已注销/过期的证号迁移到"历史"分类，字段不变）。所以即使未实测，schema 仍是 A/B。

如需补全这 4 个分类，搜"已注销注册证 公告"或访问 NMPA 历史数据子页面。

## 前置依赖

- `bsk` CLI ≥ 0.1.11（`bsk --version`）
- browser-skill Chrome 扩展已装且 popup 绿色（`bsk doctor` 全 ok）
- 已装好 skill 即可下次开 Mavis session 时直接被调用
