# USDC Ledger — Summary Formulas / USDC 账本汇总公式说明

Works in Google Sheets and Microsoft Excel. Column letters below match
`03-usdc-income-ledger.csv` as shipped (A=ID, B=Date, C=Source, D=Category,
E=Token, F=Amount Received, G=Fiat Currency, H=Fiat Value, I=Fees,
J=Net Fiat Value, K=Wallet/Exchange, L=Tx Hash, M=Tax Note, N=Notes).
If you insert or delete columns, adjust the letters.

适用于 Google Sheets 与 Microsoft Excel。列字母与随包 CSV 一致
（A=ID、B=日期、C=来源、D=类别、E=币种、F=收到数量、G=法币、
H=法币估值、I=费用、J=净法币估值、K=钱包/交易所、L=交易哈希、
M=税务备注、N=备注）。增删列后请同步修改公式中的字母。

## Per-row formulas / 每行公式

- Net fiat value / 净法币估值 (column J, row 2):
  `=H2-I2`
- If you record a non-stablecoin token, convert first and note the rate:
  Fiat Value = Amount × price on receipt date. Keep the rate source in Notes.
  非稳定币先换算：法币估值 = 数量 × 收到当日价格，汇率来源写进备注。

## Summary formulas / 汇总公式

Paste these into a summary area (for example columns P–Q) or a separate
"Summary 汇总" sheet. Ranges cover rows 2–1000; extend if needed.
把公式粘贴到汇总区（如 P–Q 列）或单独的「Summary 汇总」工作表。
范围覆盖第 2–1000 行，不够可自行扩大。

| Metric 指标 | Formula 公式 |
|---|---|
| Total net income / 净收入合计 | `=SUM(J2:J1000)` |
| Total fees / 费用合计 | `=SUM(I2:I1000)` |
| Total USDC received / USDC 收到总量 | `=SUMIF(E2:E1000,"USDC",F2:F1000)` |
| Bounty income (net) / 赏金净收入 | `=SUMIF(D2:D1000,"Bounty*",J2:J1000)` |
| Product income (net) / 产品净收入 | `=SUMIF(D2:D1000,"Product*",J2:J1000)` |
| Content income (net) / 内容净收入 | `=SUMIF(D2:D1000,"Content*",J2:J1000)` |
| Income this month / 本月净收入 | `=SUMIFS(J2:J1000,B2:B1000,">="&DATE(YEAR(TODAY()),MONTH(TODAY()),1),B2:B1000,"<"&DATE(YEAR(TODAY()),MONTH(TODAY())+1,1))` |
| Income in a given month, e.g. Jan 2027 / 指定月份（如 2027-01） | `=SUMIFS(J2:J1000,B2:B1000,">="&DATE(2027,1,1),B2:B1000,"<"&DATE(2027,2,1))` |
| Number of payouts / 到账笔数 | `=COUNTA(A2:A1000)` |
| Average payout (net) / 平均每笔净收入 | `=IF(COUNTA(A2:A1000)>0,SUM(J2:J1000)/COUNTA(A2:A1000),"")` |

Notes / 注意：

- Category matching uses a trailing `*` wildcard so bilingual labels like
  "Bounty 赏金" still match. Keep the English word at the start of the label.
  类别匹配用了尾部通配符 `*`，所以「Bounty 赏金」这类双语标签也能匹配；
  请保持英文词在标签开头。
- Dates must be real date values (YYYY-MM-DD), not text, or SUMIFS will miss them.
  日期必须是真实日期值（YYYY-MM-DD），不能是文本，否则 SUMIFS 统计不到。
- This ledger is a record-keeping aid, not tax software. Keep sponsor rules,
  order records, tx hashes and exchange statements as your source documents.
  本账本只是记账辅助，不是报税软件。赞助方规则、订单记录、交易哈希和
  交易所对账单才是你的原始凭证。
