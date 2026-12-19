# Web3 Bounty & Creator OS (Lite) — User Guide
# Web3 Bounty & Creator OS（Lite 版）使用指南

A small operating system for people who earn from Web3 bounties, content,
and gig work — and get paid in USDC or other crypto. Three trackers, one
weekly loop: **find bounty → make content/work → get paid → log it → review.**
为做 Web3 赏金、内容创作和零工接单、以 USDC 等加密货币收款的人准备的
小型操作系统。三张表、一个周循环：**找赏金 → 做作品/内容 → 收款 → 记账 → 复盘。**

## What's inside / 包里有什么

| File 文件 | Purpose 用途 |
|---|---|
| `01-bounty-tracker.csv` | Track every bounty: reward, deadline, expected value, hours, result. 追踪每个赏金：奖励、截止日、期望值、工时、结果。 |
| `02-content-pipeline.csv` | Plan content and link it to bounties/products. 规划内容并关联赏金/产品。 |
| `03-usdc-income-ledger.csv` | Log every payout with fiat value, fees, tx hash. 记录每笔到账：法币估值、费用、交易哈希。 |
| `03b-usdc-ledger-formulas.md` | Copy-paste summary formulas. 可直接复制的汇总公式。 |
| `04-wallet-security-checklist.md` | Anti-scam checks before you connect, sign, or submit. 连接、签名、提交前的防诈骗核查。 |
| `05-user-guide.md` | This guide. 本指南。 |
| `06-sales-page-copy.md` | Draft sales copy (for the seller; buyers can ignore). 销售页文案草稿（供卖家，买家可忽略）。 |

## Import into Google Sheets / 导入 Google Sheets

1. Open Google Sheets → **File → Import → Upload**, choose a CSV.
   打开 Google Sheets →「文件 → 导入 → 上传」，选择 CSV。
2. Import location: **Replace spreadsheet** (new file) or **Insert new sheet(s)**
   (add to an existing workbook). Separator: **Detect automatically**.
   导入位置选「替换电子表格」或「插入新工作表」；分隔符选「自动检测」。
3. Repeat for all three CSVs so they live in one workbook as three tabs.
   三个 CSV 都导入到同一工作簿，变成三个标签页。
4. Formulas in the Expected Value / Net columns import as live formulas.
   If a cell shows the formula as text, retype it starting with `=`.
   期望值/净值列的公式会以活公式导入；若显示为文本，重新以 `=` 开头输入。
5. Freeze the header row: **View → Freeze → 1 row**.
   冻结表头：「查看 → 冻结 → 1 行」。

## Import into Notion / 导入 Notion

1. In Notion, click **••• → Merge with CSV** on an existing database, or use
   **Import → CSV** from the sidebar to create a new database.
   在 Notion 中对已有数据库用「••• → Merge with CSV」，
   或从侧边栏「Import → CSV」新建数据库。
2. After import, set property types: Deadline/Publish Date/Date → **Date**,
   Reward/Hours/Views → **Number**, Status → **Select** (create the options
   you actually use), links → **URL**.
   导入后设置属性类型：日期列→Date，金额/工时/浏览列→Number，
   状态列→Select（按你实际用的状态建选项），链接列→URL。
3. Note: CSV formulas do **not** calculate inside Notion. Either keep the
   Sheets version as the calculator, or recreate Expected Value as a Notion
   formula property: `prop("Reward USD (est.) 奖励美元估值") * prop("Win Probability % 获奖概率估计") / 100`.
   注意：CSV 公式在 Notion 里不会计算。要么保留 Sheets 版做计算，
   要么在 Notion 里把期望值重建成公式属性（见上）。

## How to fill each tracker / 每张表怎么填

### Bounty Tracker 赏金追踪

- One row per bounty, added **before** you start working — not after.
  一个赏金一行，**开工前**就建行，不要事后补。
- **Win Probability %** is your honest estimate. 100 people at your level
  enter, one wins → about 1%. Fixed-slot bounties (first N qualified
  submissions get paid) deserve a much higher number.
  **获奖概率**要诚实估计：100 个同水平的人参赛、1 人中奖≈1%。
  固定名额型（前 N 个合格提交就付钱）可以给高得多的数字。
- **Expected Value = Reward USD × Win Probability %**. Compare it with
  **Hours Spent** to get your real effective hourly rate. A $1,000 bounty
  at 5% over 10 hours is $5/hr expected — decide with open eyes.
  **期望值 = 奖励美元估值 × 获奖概率**。再除以工时，就是真实期望时薪。
  1,000 美元赏金、5% 概率、10 小时 = 期望 5 美元/小时——睁着眼做决定。
- **Status** flow: Researching → Drafting → Submitted → Won / Lost.
  状态流转：调研中 → 制作中 → 已提交 → 已获奖 / 未获奖。
- Log losses too. The tracker only works if hours are honest.
  输了也要记。工时不诚实，这张表就没用了。

### Content Pipeline 内容管线

- One row per piece of content. Link it to the bounty or product it supports
  in **Linked Bounty/Product** — content with no link is a hobby, content
  with a link is distribution.
  一条内容一行。在「关联赏金/产品」里挂上它服务的赏金或产品——
  没关联的内容是爱好，有关联的内容是分发。
- Fill engagement numbers 48 hours after publishing, then again at 7 days
  if the platform keeps distributing.
  发布 48 小时后填互动数据；平台还在推流的话，7 天后再更新一次。

### USDC Income Ledger 收入账本

- Log every payout **the day it arrives**: date, source, token, amount,
  fiat value on receipt, fees, wallet/exchange, tx hash.
  每笔到账**当天**记录：日期、来源、币种、数量、收到时法币估值、
  费用、钱包/交易所、交易哈希。
- Only ever write **public addresses** in the ledger. Never seed phrases,
  never private keys, never exchange passwords.
  账本里只写**公开地址**。绝不写助记词、私钥、交易所密码。
- Summary formulas: see `03b-usdc-ledger-formulas.md`.
  汇总公式见 `03b-usdc-ledger-formulas.md`。

## The weekly review (30 minutes) / 周复盘（30 分钟）

1. **Bounties**: Which deadlines land this week? Kill or finish anything
   whose expected $/hr dropped below your floor.
   **赏金**：本周有哪些截止日？期望时薪跌破你的底线的，砍掉或收尾。
2. **Content**: Which post brought followers, clicks, or submissions?
   Make the sequel. Which flopped? Write one sentence on why.
   **内容**：哪条带来了粉丝、点击或提交？做续集。哪条扑了？写一句原因。
3. **Money**: Log any payout, check the monthly summary formula,
   save rule pages and statements.
   **钱**：补记到账，看月度汇总，保存规则页和对账单。
4. **Pipeline**: Add 2–3 new bounty candidates with honest probabilities.
   Pick next week's single most important submission.
   **管线**：新增 2–3 个候选赏金并诚实估概率，选定下周最重要的一次提交。
5. **Security**: Run the checklist on anything new you connected to.
   Revoke stale approvals.
   **安全**：对新连接的网站过一遍核查清单，撤销过期授权。

## Disclosure & disclaimer / 披露与免责

- This product was **created with AI assistance** and reviewed by a human
  seller before release. Example rows are illustrative, not real earnings.
  本产品由 **AI 辅助制作**，经人工卖家审核后发布。
  示例行仅为演示，不是真实收入。
- Nothing here is financial, tax, or legal advice, and nothing guarantees
  income. Bounty outcomes are competitive and uncertain; crypto payouts
  carry price, platform, and regulatory risk that varies by where you live.
  本产品不构成财务、税务或法律建议，也不保证任何收入。
  赏金结果具有竞争性和不确定性；加密收款存在价格、平台与监管风险，
  且因居住地而异。
- Verify every platform's current rules, eligibility, and payout terms on
  its official site before investing time.
  投入时间前，请在每个平台官网核实当期规则、资格与结算条款。
