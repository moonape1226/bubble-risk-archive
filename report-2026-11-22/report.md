# 2026-11-22 AI 泡沫破裂預測報告
報告日期：2026-11-22｜ISO 週次：2026-W47｜預測窗口：2026-11-22 → 2027-05-23｜前次基準：report-2026-11-08（14天前）

## 結論
**結論：yes**

R1 市場回撤已在進行中：NASDAQ-100 於 2026-11-19 已距 52 週高點回撤 15.08%，距 R1 門檻只差約 11.69% 的再下跌，而 Fed 正在通膨回升下準備 12 月升息（FedWatch 隱含 12 月升息逾 90%），10Y 實質殖利率 2.88% 為 2002 年以來新高，政策端不但沒有緩衝、反而在收緊。再加上 CoreWeave（負債約 $46.9bn）2031 年債利差仍在 1,000 bps 以上的困境區，R1 與 R3 兩條路徑在 182 天內至少一條完成的可能性高於不完成。

## 解析條件
**問題：** 自報告日起 182 天內，AI 泡沫是否破裂？

窗口內以下任一條件成立即解析為 yes，否則為 no：

- **R1 市場回撤：** FRED `NASDAQ100` 任一日收盤 ≤ 該日（含）之前 252 個交易日最高收盤 × 0.75，即自 52 週高點回撤 ≥ 25%。
- **R2 資本支出收縮：** Microsoft、Alphabet、Amazon、Meta 四家之中至少兩家，在財報、法說會或 8-K 中將當年度或次年度資本支出指引下修（相較該公司前一次正式指引）。
- **R3 AI 信用事件：** 以 AI 資料中心／算力為主業、負債 ≥ 50 億美元的借款人，發生破產申請、超過寬限期的付款違約，或完成 distressed exchange。

解析版本：v1

## 三條路徑現況

### R1 市場回撤
NASDAQ-100 最新收盤 26,517.05（2026-11-19），252 個交易日收盤高點 31,224.69（2026-10-06），距 52 週高點回撤 15.08%；R1 門檻水位 23,418.52，自最新收盤再跌約 11.69% 即觸發（`valuation.ndx_drawdown`）。同期 S&P 500 收 7,175.83、距 200DMA -2.34%，已跌破 200 日均線（`valuation.sp500_trend`）；VIX 28.44，共同時間軸 7 日窗（2026-11-12 → 2026-11-19）VIX +52.09%、S&P 500 -5.49%，comove=false，屬正常的避險負相關而非同漲（`structural.vix_spx_comove`）。VIX 期貨曲線在 2026-11-19 轉為 backwardation（VIX 28.44 對 VIX3M 27.03），隱含相關性 COR1M 升至 29.30（`structural.cross_asset_derivatives`）。CNN Fear & Greed 於 2026-11-20 跌至 9.7（`retail.fear_greed`），同一報導稱 S&P 500 當日再跌 3.55%；FRED 的 NASDAQ100 序列尚未收錄 2026-11-20，該日跌幅只作背景，不據以計算回撤。

**判讀：** 回撤已完成門檻的約六成，跌勢在 11 月加速（11/05 單日 NASDAQ-100 -6.36%、本週被報導為科技股 2020 年以來最差的一週）。窗口內推動越線的催化劑包括 12/09 FOMC 升息、2027 年 1 月下旬至 2 月初的 hyperscaler 財報、以及槓桿 ETF／margin 部位的被動去槓桿；反向力量是極度恐懼的情緒讀數在歷史上常伴隨反彈。

### R2 資本支出收縮
- Microsoft：2026-10-28（FY27 Q1 法說會）將曆年 2026 capex 指引自約 $175bn 下修至約 $170bn——**下修**，公司歸因於第三方 GPU 容量交付遞延至下半財年、屬時程性調整，並表示下半財年 capex 將加速（`ai.hyperscaler_capex`）。
- Alphabet：2026-10-28 維持 2026 年 $195–205bn——**持平**（前一季已自 $180–190bn 上修），並稱 2027 年將「顯著增加」。
- Amazon：2026-10-29 維持 2026 年現金 capex 約 $220bn——**持平**（7 月自 $200bn 上修），2027 年「明顯更多」。
- Meta：2026-10-21 將 2026 年指引由 $130–145bn 收窄為 $135–145bn——**上修**（下緣上調），2027 年預算尚未給出。

四家中目前一家下修（Microsoft），但該次下修發生於 2026-10-28、在本次預測窗口之前。窗口內有兩輪財報：2027 年 1 月下旬至 2 月初的 Q4 財報（四家皆尚未公布日期）與 2027 年 4 月下旬的 Q1 財報。

**判讀：** 距 R2 仍遠。Nvidia 2026-11-17 公布的 data-center 營收年增 110% 並上修展望（`ai.compute_supply_demand`），需求端尚未出現讓 hyperscaler 集體砍 capex 的證據；BofA 11 月基金經理人調查有 52% 預期六個月內至少一家 hyperscaler 下修 capex（`institutional.bofa_jpm_survey`），但 R2 需要兩家在窗口內正式下修，通常要等 R1 式的股價壓力或融資成本惡化傳導到董事會決策，屬 R1 的下游路徑。

### R3 AI 信用事件
符合規模門檻的主要借款人是 CoreWeave：2026-09-30 總負債約 $46.9bn（有追索權約 $41.6bn）、現金約 $4.1bn，一年內到期債務約 $10.6bn、未動用額度自 $10.0bn 降至約 $5.7bn（`structural.ai_infrastructure_debt`）。信用定價方面，CoreWeave 9.75% 2031 年債 2026-11-12 報約 82.25、2031 年債利差 2026-11-19 約 1,062 bps；Oracle 五年期 CDS 約 305 bps、已接近 single-B 指數水位，而 Morgan Stanley 2026-11-11 指出多數 hyperscaler 利差在大額發債後收窄、只有 Oracle 走闊（`valuation.ai_credit_schism`）。CoreWeave 2026-11-10 財報營收 $3.66bn（年增 168%）、backlog $132.5bn、上修全年展望，並於 2026-11-11 被報導以 Nvidia 晶片與投資級客戶合約擔保洽談至少 $4bn、收益率約 7–7.5% 的貸款，同時承諾 2027 年前不再發行母公司層級無擔保債。本次檢索未見任何規模達標借款人的付款違約、寬限期、covenant waiver、distressed exchange 或破產申請；TeraWulf（本金約 $5.73bn）與 Nebius（$5.75bn 可轉債）亦達規模門檻但未見壓力事件。

**判讀：** R3 尚未觸發，但 CoreWeave 的債券定價已處困境區，且它同時面對約 $10.6bn 的一年內到期債務與縮水的未動用額度；窗口內若 R1 式股價重挫關閉股權與無擔保債市場、或擔保貸款市場轉弱（2026-11-16 已有亞洲資料中心銀團貸款罕見延後），distressed exchange 是最可能的觸發形式。目前其擔保融資管道仍開、營運現金流仍在成長，故 R3 本身的完成機率低於 R1。

## 支持 yes 的證據
- [R1] NASDAQ-100 2026-11-19 收 26,517.05、距 52 週高點回撤 15.08%，只差約 11.69% 即達 R1 門檻 23,418.52，跌勢在 11 月加速，S&P 500 已跌破 200DMA（-2.34%）。`valuation.ndx_drawdown` `valuation.sp500_trend`
- [R1] Fed 在股市修正中轉向升息而非護盤：FedWatch 2026-11-17 隱含 12 月升息逾 90%，10 月會議紀錄（2026-11-18 公布）稱維持利率是「close call」；同時 10Y 名目殖利率 5.04%、實質殖利率 2.88%（2026-11-19），9 月 CPI 年增 3.7% 且 10 月月增 0.4%，政策緩衝空間被通膨封住。`monetary.fedwatch` `monetary.dfii10` `monetary.cpi_yoy`
- [R3] CoreWeave（總負債約 $46.9bn）信用仍處困境定價：2031 年債利差 2026-11-19 約 1,062 bps、Oracle 五年期 CDS 約 305 bps 接近 single-B 水位，而 hyperscaler 利差收窄，信用市場已把 neocloud／Oracle 與 hyperscaler 分開定價。`valuation.ai_credit_schism` `structural.ai_infrastructure_debt`
- [R1] 去槓桿的燃料仍在：FINRA margin debt 10 月約 $1.45T、僅較 6 月紀錄低 3.6%；SOXL 在 10 月下跌約 48% 的同時淨流入 $7.27bn，TQQQ 規模約 $34.24bn（2026-11-11），槓桿多頭部位在跌勢中加碼而非退場。`retail.margin_debt` `structural.leveraged_etf_aum`
- [整體] 機構尚未投降：BofA 11 月調查（2026-11-17）現金水位 3.6%、低於 4.0% 賣出訊號，「AI 泡沫」34% 與「AI hyperscaler 信用事件」31% 為前兩大尾部風險，淨 38% 認為企業過度投資的紀錄高位；Hartnett 稱「沒有足夠恐懼可以買進」。`institutional.bofa_jpm_survey`
- [R2] hyperscaler 已靠舉債支撐 capex：Alphabet Q3 FCF -$9.1bn、Amazon 過去十二個月 FCF -$42.4bn、Meta Q3 FCF 約 -$2.12bn，2026-10-29 至 11-04 五筆 hyperscaler 發債合計約 $66.9bn；Microsoft 已於 2026-10-28 下修 2026 年 capex 指引至約 $170bn。`ai.hyperscaler_financing_mix` `ai.hyperscaler_capex`
- [整體] 市場內部結構惡化：2026-11-18 NYSE 上漲量能僅 17.9%、Nasdaq 52 週新高減新低為 -742、連續第 57 個負值交易日。`breadth.advance_decline`

## 支持 no 的證據
- [R2] AI 需求端仍在加速而非轉弱：Nvidia 2026-11-17 公布 data-center 營收 $107.6bn（年增 110%），Q4 營收指引 $130bn 並將 FY28 成長展望上調至約 75%；TrendForce 預估 2027 年 HBM 均價年增 121%，GPU 租金 2026 年回升。`ai.compute_supply_demand`
- [R2] 四家 hyperscaler 只有 Microsoft 下修，且屬交付時程遞延；Alphabet、Amazon 維持、Meta 上修下緣，三家皆預告 2027 年 capex 續增，R2 所需的「窗口內兩家正式下修」目前看不到。`ai.hyperscaler_capex`
- [R3] 整體信用與資金市場沒有壓力：HY OAS 3.52%、IG OAS 0.94%（2026-11-19）仍處循環低位；SOFR−IORB 僅 +1 bp、99th 尾差 +8 bps、SRF 動用 0.001（十億美元），secured funding 無失序跡象。`monetary.hy_oas` `monetary.ig_oas` `monetary.repo_stress_srf`
- [R3] CoreWeave 融資管道仍開：2026-11-10 財報營收年增 168%、backlog $132.5bn、上修全年展望；2026-11-11 被報導洽談至少 $4bn、收益率約 7–7.5% 的投資級擔保貸款，並承諾 2027 年前不再發母公司層級無擔保債。`structural.ai_infrastructure_debt`
- [R1] 情緒已在極度恐懼區，常見於修正後段：CNN Fear & Greed 2026-11-20 為 9.7，AAII 看空 51.4%、看多 30.8%（2026-11-11 當週）；margin debt 10 月月減 2.3%，去槓桿已有序開始。`retail.fear_greed` `retail.aaii` `retail.margin_debt`
- [R1] 估值已部分洩壓：S&P 500 本益比 23.55、Shiller CAPE 36.44（2026-11-20），較 11 月初明顯回落，價格拉伸已轉為低於 200DMA。`valuation.sp500_pe_cape` `valuation.sp500_trend`
- [整體] 美債需求偏軟但未失序：2026-11-10 10Y 標售 tail 約 1 bp、bid-to-cover 2.46，2026-11-12 30Y tail 約 0.4 bp，2026-11-19 10Y TIPS tail 0.3 bp；無國債市場失序報導。`monetary.treasury_auctions`

## 與前期比較
前次結論：無前次預測（report-2026-11-08 為舊格式評分報告）

- 前次為六維度評分報告，其分數與分級不轉換為 yes/no。
- 自前次以來 NASDAQ-100 自 2026-11-06 附近續跌，2026-11-19 已距高點回撤 15.08%，S&P 500 跌破 200DMA（前次距 200DMA 為 +0.42%）。
- 10Y 殖利率自前次的 4.86%（2026-11-06）升至 5.04%、實質殖利率自 2.63% 升至 2.88%，FedWatch 的 12 月升息定價自 76.8% 升至逾 90%：前次的「通膨鏈退火」被利率重新上行取代。
- CoreWeave 2026-11-10 財報優於預期、債價小幅反彈，但 2031 年債利差仍在 1,000 bps 以上；Anthropic 於 2026-11-19 以 $83 上市，首日 +17%、週五收 +7%。

## 資料缺漏與不確定性
- `valuation.mag7_multiples` ⛔ FETCH FAILED：本次未取得可稽核的 Mag 7 合計前瞻本益比與 10 年均值對照。估值面已由 S&P 500 本益比與 CAPE 涵蓋，此缺口不會改變結論。
- `breadth.rsp_spy` ⛔ FETCH FAILED：未取得 11 月的 RSP 對 SPY 年初至今數字。廣度已由 A/D 與新低資料涵蓋，不會改變結論。
- `structural.treasury_basis_trade` ⛔ FETCH FAILED：script 的 `cftc_lev_funds`、`move_index`、`ofr_repo` 三區塊皆 fetch_failed，WebSearch 未取得窗口內的 CFTC 槓桿基金部位或 MOVE 水位。repo 壓力由 SOFR−IORB／SRF 涵蓋且無壓力；若基差交易出現平倉，會強化 R1 而非削弱，故缺口只可能讓結論更偏 yes。
- 最大不確定性一：2026-11-20 的跌幅尚未進入 FRED NASDAQ100 序列；若該日 NASDAQ-100 跌幅與 S&P 500 的 3.55% 相當或更大，距 R1 門檻會明顯縮短，推向 yes。
- 最大不確定性二：12/09 FOMC。若 Fed 因股市修正而暫緩升息，折現率壓力解除，R1 的完成機率下降，推向 no；若如定價升息並維持鷹派，推向 yes。
- 最大不確定性三：CoreWeave 約 $4bn 投資級擔保貸款能否完成，以及 2027 年 1 月下旬至 2 月初的 hyperscaler 財報是否出現第二家下修；前者失敗推向 R3，後者出現推向 R2。

## 數據附錄

### Raw data
| source_id | 指標 | 數值 | 來源（FRED series ID / URL） | 資料日期 | 抓取 timestamp |
|---|---|---|---|---|---|
| valuation.sp500_pe_cape | S&P 500 trailing P/E | 23.55 | https://www.multpl.com/s-p-500-pe-ratio | 2026-11-20 | 2026-11-22T09:10:00+08:00 |
| valuation.sp500_pe_cape | Shiller CAPE | 36.44 | https://www.multpl.com/shiller-pe | 2026-11-20 | 2026-11-22T09:10:00+08:00 |
| valuation.sp500_trend | sp500_trend latest（S&P 500 收盤） | 7175.83 | FRED API (series_id=SP500) | 2026-11-19 | 2026-11-22T09:07:42+08:00 |
| valuation.sp500_trend | sp500_trend dev200_pct（距 200DMA %） | -2.34 | FRED API (series_id=SP500) | 2026-11-19 | 2026-11-22T09:07:42+08:00 |
| valuation.ndx_drawdown | ndx_drawdown latest（NASDAQ-100 收盤） | 26517.05 | FRED API (series_id=NASDAQ100) | 2026-11-19 | 2026-11-22T09:07:42+08:00 |
| valuation.ndx_drawdown | ndx_drawdown high（252 日最高收盤） | 31224.69 | FRED API (series_id=NASDAQ100) | 2026-10-06 | 2026-11-22T09:07:42+08:00 |
| valuation.ndx_drawdown | ndx_drawdown drawdown_pct（距高點回撤 %） | 15.08 | FRED API (series_id=NASDAQ100) | 2026-11-19 | 2026-11-22T09:07:42+08:00 |
| retail.household_equity_allocation | BOGZ1FL153064486Q latest（家庭股票占金融資產 %，2026-Q2 季資料） | 48.2301354474 | FRED API (series_id=BOGZ1FL153064486Q) | 2026-04-01 | 2026-11-22T09:07:42+08:00 |
| monetary.fed_funds | DFEDTARU latest（Fed funds 目標上緣 %） | 4.0 | FRED API (series_id=DFEDTARU) | 2026-11-21 | 2026-11-22T09:07:42+08:00 |
| monetary.fed_funds | DFEDTARL latest（Fed funds 目標下緣 %） | 3.75 | FRED API (series_id=DFEDTARL) | 2026-11-21 | 2026-11-22T09:07:42+08:00 |
| monetary.hy_oas | BAMLH0A0HYM2 latest（HY OAS %） | 3.52 | FRED API (series_id=BAMLH0A0HYM2) | 2026-11-19 | 2026-11-22T09:07:42+08:00 |
| monetary.ig_oas | BAMLC0A0CM latest（IG OAS %） | 0.94 | FRED API (series_id=BAMLC0A0CM) | 2026-11-19 | 2026-11-22T09:07:42+08:00 |
| monetary.dgs10 | DGS10 latest（10Y 名目殖利率 %） | 5.04 | FRED API (series_id=DGS10) | 2026-11-19 | 2026-11-22T09:07:42+08:00 |
| monetary.dfii10 | DFII10 latest（10Y 實質殖利率 %） | 2.88 | FRED API (series_id=DFII10) | 2026-11-19 | 2026-11-22T09:07:42+08:00 |
| monetary.t10yie | T10YIE latest（10Y 損益平衡通膨 %） | 2.15 | FRED API (series_id=T10YIE) | 2026-11-20 | 2026-11-22T09:07:42+08:00 |
| monetary.wti | DCOILWTICO latest（WTI 美元／桶） | 89.53 | FRED API (series_id=DCOILWTICO) | 2026-11-17 | 2026-11-22T09:07:42+08:00 |
| monetary.t5yifr | T5YIFR latest（5y5y forward %） | 2.12 | FRED API (series_id=T5YIFR) | 2026-11-20 | 2026-11-22T09:07:42+08:00 |
| monetary.term_premium | THREEFYTP10 latest（Kim-Wright 10Y 期限溢價 %） | 0.9864 | FRED API (series_id=THREEFYTP10) | 2026-11-13 | 2026-11-22T09:07:42+08:00 |
| monetary.repo_stress_srf | SOFR latest（SOFR %） | 3.91 | FRED API (series_id=SOFR) | 2026-11-19 | 2026-11-22T09:07:42+08:00 |
| monetary.repo_stress_srf | SOFR99 latest（SOFR 99th 分位 %） | 3.98 | FRED API (series_id=SOFR99) | 2026-11-19 | 2026-11-22T09:07:42+08:00 |
| monetary.repo_stress_srf | IORB latest（IORB %） | 3.9 | FRED API (series_id=IORB) | 2026-11-22 | 2026-11-22T09:07:42+08:00 |
| monetary.repo_stress_srf | RPONTTLD latest（Fed 隔夜 repo 操作量，十億美元） | 0.001 | FRED API (series_id=RPONTTLD) | 2026-11-20 | 2026-11-22T09:07:42+08:00 |
| monetary.walcl | WALCL latest（Fed 資產） | 6,741,452（$6.74T，百萬美元） | FRED API (series_id=WALCL) | 2026-11-18 | 2026-11-22T09:07:42+08:00 |
| monetary.ecb_boj | ECBASSETSW latest（ECB 資產） | 5,906,258（€5.91T，百萬歐元） | FRED API (series_id=ECBASSETSW) | 2026-11-13 | 2026-11-22T09:07:42+08:00 |
| monetary.ecb_boj | JPNASSETS latest（BOJ 資產） | 6,261,882（¥626.19T，億日圓） | FRED API (series_id=JPNASSETS) | 2026-10-01 | 2026-11-22T09:07:42+08:00 |
| structural.vix_spx_comove | VIXCLS latest（VIX 收盤） | 28.44 | FRED API (series_id=VIXCLS) | 2026-11-19 | 2026-11-22T09:07:42+08:00 |
| structural.vix_spx_comove | vix_spx_comove vix（共同時間軸 7 日窗終點） | 28.44 | FRED API (series_id=VIXCLS, SP500) | 2026-11-19 | 2026-11-22T09:07:42+08:00 |
| structural.vix_spx_comove | vix_spx_comove vix_chg_pct（7 日窗 VIX 變動 %） | 52.09 | FRED API (series_id=VIXCLS) | 2026-11-19 | 2026-11-22T09:07:42+08:00 |
| structural.nbfi_bank_loans | LNFACBW027SBOG latest（銀行對 NBFI 放款，十億美元（$2.14T）） | 2137.4087 | FRED API (series_id=LNFACBW027SBOG) | 2026-11-11 | 2026-11-22T09:07:42+08:00 |

### Coverage
| source_id | 類別 / source bullet | 預定來源與方法 | 狀態 |
|---|---|---|---|
| valuation.sp500_pe_cape | Valuation／S&P 500 P/E and Shiller CAPE | multpl.com WebFetch | ✓ DIRECT |
| valuation.mag7_multiples | Valuation／Mag 7 weighted P/E and AI leader P/S | WebSearch（無合計前瞻 P/E 與 10 年均值對照的當期快照） | ⛔ FETCH FAILED |
| valuation.analyst_tp_decomposition | Valuation／Analyst TP upgrade decomposition | WebSearch，90d 且同季 | ✓ SEARCH-VERIFIED |
| valuation.sp500_trend | Valuation／S&P 500 price-trend deviation | scripts/fetch_macro.py sp500_trend | ✓ API |
| valuation.ndx_drawdown | Valuation／NASDAQ-100 drawdown from 52-week high | scripts/fetch_macro.py ndx_drawdown | ✓ API |
| valuation.ai_credit_schism | Valuation／AI 信用定價分歧 | WebSearch，14d | ✓ SEARCH-VERIFIED |
| breadth.rsp_spy | Breadth／S&P 500 equal-weight (RSP) vs cap-weight (SPY) | WebSearch（無 11 月年初至今數值） | ⛔ FETCH FAILED |
| breadth.top10_concentration | Breadth／Top-10 concentration | WebSearch | ✓ SEARCH-VERIFIED |
| breadth.advance_decline | Breadth／Advance/decline ratio, new high/low ratio | WebSearch | ✓ SEARCH-VERIFIED |
| retail.fear_greed | Retail Sentiment／CNN Fear & Greed Index | WebSearch（primary: SEARCH） | ✓ SEARCH-VERIFIED |
| retail.margin_debt | Retail Sentiment／Margin Debt: FINRA | WebSearch（finra.org 不可達） | ✓ SEARCH-VERIFIED |
| retail.aaii | Retail Sentiment／Retail survey: AAII | WebSearch | ✓ SEARCH-VERIFIED |
| retail.social_sentiment | Retail Sentiment／Social sentiment proxies | WebSearch，7d | ✓ SEARCH-VERIFIED |
| retail.household_equity_allocation | Retail Sentiment／Household equity allocation | scripts/fetch_macro.py BOGZ1FL153064486Q | ✓ API |
| retail.naaim | Retail Sentiment／NAAIM Exposure Index | WebSearch（公開資料延遲三個月、無當週數值） | ✗ NOT DISCLOSED |
| institutional.bofa_jpm_survey | Institutional Sentiment／BofA Fund Manager Survey and JPM | WebSearch | ✓ SEARCH-VERIFIED |
| monetary.fed_funds | Monetary & Credit／Fed funds rate: FRED DFEDTARU / DFEDTARL | scripts/fetch_macro.py | ✓ API（DFEDTARU ok；DFEDTARL ok） |
| monetary.hy_oas | Monetary & Credit／High Yield OAS | scripts/fetch_macro.py BAMLH0A0HYM2 | ✓ API |
| monetary.ig_oas | Monetary & Credit／Investment Grade OAS | scripts/fetch_macro.py BAMLC0A0CM | ✓ API |
| monetary.dgs10 | Monetary & Credit／10Y Treasury yield | scripts/fetch_macro.py DGS10 | ✓ API |
| monetary.dfii10 | Monetary & Credit／10Y Treasury real yield / TIPS | scripts/fetch_macro.py DFII10 | ✓ API |
| monetary.t10yie | Monetary & Credit／10Y breakeven inflation rate | scripts/fetch_macro.py T10YIE（FRED 直接） | ✓ API |
| monetary.wti | Monetary & Credit／WTI crude oil price | scripts/fetch_macro.py DCOILWTICO | ✓ API |
| monetary.cpi_yoy | Monetary & Credit／CPI YoY: FRED CPIAUCSL | script CPIAUCSL fetch_failed（無 2025-10 基期）→ WebSearch BLS | ✓ SEARCH-VERIFIED |
| monetary.t5yifr | Monetary & Credit／5y5y forward inflation expectation | scripts/fetch_macro.py T5YIFR | ✓ API |
| monetary.term_premium | Monetary & Credit／10Y 期限溢價（term premium）: FRED THREEFYTP10 | scripts/fetch_macro.py THREEFYTP10 | ✓ API |
| monetary.repo_stress_srf | Monetary & Credit／repo 資金壓力（SOFR−IORB）與 SRF 動用: FRED SOFR, SOFR99, IORB, RPONTTLD | scripts/fetch_macro.py repo_stress | ✓ API（SOFR ok；SOFR99 ok；IORB ok；RPONTTLD ok） |
| monetary.treasury_auctions | Monetary & Credit／美債標售需求（auction tail / bid-to-cover） | WebSearch，14d | ✓ SEARCH-VERIFIED |
| monetary.fedwatch | Monetary & Credit／Fed funds rate path expectations | WebSearch | ✓ SEARCH-VERIFIED |
| monetary.walcl | Monetary & Credit／Fed balance sheet: FRED WALCL | scripts/fetch_macro.py WALCL | ✓ API |
| monetary.ecb_boj | Monetary & Credit／Global central bank liquidity cross-check | scripts/fetch_macro.py ECBASSETSW、JPNASSETS | ✓ API（ECBASSETSW ok；JPNASSETS ok，no_new_obs） |
| monetary.pboc | Monetary & Credit／PBoC aggregate financing | WebSearch | ✓ SEARCH-VERIFIED |
| monetary.private_credit_liquidity | Monetary & Credit／Private-credit / non-bank fund liquidity stress | WebSearch，30d | ✓ SEARCH-VERIFIED |
| ai.hyperscaler_capex | AI Fundamentals／Hyperscaler capex guidance | WebSearch（公司公告與財報報導） | ✓ SEARCH-VERIFIED |
| ai.token_growth | AI Fundamentals／AI token volume growth rate | WebSearch（Q4 無揭露） | ✗ NOT DISCLOSED |
| ai.openai_anthropic_revenue | AI Fundamentals／OpenAI / Anthropic annualized revenue | WebSearch | ✓ SEARCH-VERIFIED |
| ai.customer_concentration_rpo | AI Fundamentals／Hyperscaler AI customer concentration 與 backlog 重複計算風險 | WebSearch | ✓ SEARCH-VERIFIED |
| ai.compute_supply_demand | AI Fundamentals／AI compute supply/demand and overcapacity risk | WebSearch | ✓ SEARCH-VERIFIED |
| ai.hyperscaler_financing_mix | AI Fundamentals／Hyperscaler 融資結構（capex vs FCF / 發債） | WebSearch：quarterly_state 季頻＋event_scan 30d | ✓ SEARCH-VERIFIED components=quarterly_state:ok,event_scan:ok |
| ai.revenue_capex_gap | AI Fundamentals／AI 營收對 capex 缺口 | WebSearch＋既有 bullets 組合 | ✓ SEARCH-VERIFIED |
| ai.depreciation_life | AI Fundamentals／GPU / 伺服器折舊年限變動 | WebSearch，30d | ✗ NOT DISCLOSED |
| ai.capital_cycle | AI Fundamentals／資本週期階段 | WebSearch：quarterly_state 季頻＋event_scan 30d | ✓ SEARCH-VERIFIED components=quarterly_state:ok,event_scan:ok |
| speculation.ai_rename_spac | Speculative Behavior／Search for past 7 days: AI rename / SPAC | WebSearch，7d | ✓ SEARCH-VERIFIED |
| speculation.ipo_heat | Speculative Behavior／IPO market heat | WebSearch（Renaissance Capital weekly recap） | ✓ SEARCH-VERIFIED |
| speculation.microcap_moonshots | Speculative Behavior／Microcap thematic moonshots | WebSearch，7d | ✓ SEARCH-VERIFIED（0 件） |
| speculation.upcoming_ai_ipos | Speculative Behavior／Upcoming AI IPOs | WebSearch，30d | ✓ SEARCH-VERIFIED |
| speculation.insider_form4 | Speculative Behavior／Insider selling at AI / market-leadership companies | WebSearch／SEC EDGAR，14d | ✓ SEARCH-VERIFIED（0 件） |
| speculation.equity_put_call | Speculative Behavior／Cboe equity-only put/call ratio | WebSearch（Cboe daily market statistics） | ✓ SEARCH-VERIFIED |
| structural.leveraged_etf_aum | Structural Leverage／US leveraged ETF AUM | WebSearch | ✓ SEARCH-VERIFIED |
| structural.us_single_stock_etf | Structural Leverage／US single-stock leveraged ETF approvals | WebSearch，30d | ✓ SEARCH-VERIFIED |
| structural.global_leveraged_approvals | Structural Leverage／Global leveraged product approvals | WebSearch，7d | ✗ NOT DISCLOSED |
| structural.zero_dte | Structural Leverage／0DTE option volume | WebSearch（Cboe 月報） | ✓ SEARCH-VERIFIED |
| structural.options_volume | Structural Leverage／Options total volume: OCC | WebSearch（OCC 月報） | ✓ SEARCH-VERIFIED |
| structural.cross_asset_derivatives | Structural Leverage／Cross-asset derivatives / correlation checks | WebSearch | ✓ SEARCH-VERIFIED |
| structural.vix_spx_comove | Structural Leverage／VIX / S&P 500 co-movement | scripts/fetch_macro.py VIXCLS＋vix_spx_comove | ✓ API（VIXCLS ok；vix_spx_comove ok） |
| structural.margin_debt_crosscheck | Structural Leverage／Cross-reference only: FINRA margin debt | WebSearch | ✓ SEARCH-VERIFIED |
| structural.ai_infrastructure_debt | Structural Leverage／AI infrastructure debt financing / vendor-financing loops | WebSearch，30d | ✓ SEARCH-VERIFIED |
| structural.nbfi_bank_loans | Structural Leverage／Bank loans to nondepository financial institutions | scripts/fetch_macro.py LNFACBW027SBOG | ✓ API |
| structural.treasury_basis_trade | Structural Leverage／美債基差交易槓桿（Treasury basis-trade leverage） | script cftc_lev_funds／move_index／ofr_repo 皆 fetch_failed → WebSearch 未取得窗口內數值 | ⛔ FETCH FAILED（cftc_lev_funds fetch_failed；move_index fetch_failed；ofr_repo fetch_failed） |

### SEARCH-VERIFIED traceability
| source_id | 項目 | search query | 結果 URL／來源 | 發布或資料日期 | 抓取 timestamp |
|---|---|---|---|---|---|
| valuation.analyst_tp_decomposition | Bernstein 將 TSMC 目標價 554 → 600 美元（理由：ASIC CPU 新需求；未揭露 EPS／目標 PE 變動，無法拆解主導成分） | raises price target Nvidia OR TSMC OR Microsoft OR Alphabet Morgan Stanley OR Goldman OR JPMorgan OR Bernstein November 2026 | https://cryptobriefing.com/bernstein-raises-tsmc-price-target-600/ ／Crypto Briefing | 2026-11-05 | 2026-11-22T09:15:00+08:00 |
| valuation.ai_credit_schism | CoreWeave 9.75% 2031 年債價格約 82.25（Bloomberg） | CoreWeave bonds rally after earnings yield November 2026 | https://www.bloomberg.com/news/articles/2026-11-12/coreweave-bonds-rise-after-strong-earnings-soothe-debt-anxiety ／Bloomberg | 2026-11-12 | 2026-11-22T09:11:00+08:00 |
| valuation.ai_credit_schism | CoreWeave 2031 年債利差約 1,062 bps（MarketWatch 報導，經彙整站） | CoreWeave bonds CDS widen week November 21 2026 | https://www.insiderfinance.io/news/coreweave-debt-pushes-bond-yields-higher ／InsiderFinance（引 MarketWatch） | 2026-11-19 | 2026-11-22T09:11:00+08:00 |
| valuation.ai_credit_schism | Oracle 五年期 CDS 約 305 bps，接近 North American single-B 指數 | Oracle CDS spread November 2026 | https://www.ifre.com/topic-codes/2509450/cds-market-flashes-warning-on-ai-ratings-downgrades ／IFR | 2026-11-13 | 2026-11-22T09:11:00+08:00 |
| valuation.ai_credit_schism | Morgan Stanley：多數 hyperscaler 利差在發債後收窄，僅 Oracle 走闊 | CoreWeave bonds CDS widen week November 21 2026 | https://www.cnbc.com/2026/11/11/morgan-stanley-ai-bonds-hyperscalers-credit.html ／CNBC | 2026-11-11 | 2026-11-22T09:11:00+08:00 |
| breadth.top10_concentration | S&P 500 前十大權重約 37.0%（NVDA 約 6.1%） | S&P 500 top 10 stocks weight concentration November 2026 | https://www.trefis.com/articles/624815/nvidia-is-6-1-of-your-s-p-500-fund-what-is-your-number/2026-11-13 ／Trefis | 2026-11-12 | 2026-11-22T09:15:00+08:00 |
| breadth.advance_decline | NYSE 上漲量能 17.9%、Nasdaq 52 週新高減新低 -742（連續 57 個負值日），S&P 500 首度跌破 200DMA | NYSE advance decline new lows November 20 2026 stock market close | https://pro.thestreet.com/market-commentary/tuesdays-charts-the-sp-500-closes-below-its-200-dma-for-the-first-time-since-april ／TheStreet Pro | 2026-11-18 | 2026-11-22T09:15:00+08:00 |
| breadth.advance_decline | NYSE 1,852 檔中 167 檔（9.0%）創 52 週新低 | NYSE advance decline new lows November 20 2026 stock market close | https://pro.thestreet.com/trade-ideas/either-or-market-remains-in-tact-as-new-lows-expand ／TheStreet Pro | 2026-11-17 | 2026-11-22T09:15:00+08:00 |
| retail.fear_greed | CNN Fear & Greed 9.7（2022 年以來第四低；同報導 S&P 500 當日 -3.55%） | CNN Fear and Greed index extreme fear November 20 2026 | https://247wallst.com/investing/2026/11/21/wall-streets-fear-index-just-hit-9-7-history-says-the-sp-500-could-rally-10-5-in-3-weeks/ ／24/7 Wall St. | 2026-11-20 | 2026-11-22T09:25:00+08:00 |
| retail.margin_debt | FINRA margin debt（2026-10 月資料）1,448,360 百萬美元（約 $1.45T），月減 2.3%，較 6 月紀錄低 3.6%；10 月 YoY 未取得 | FINRA margin statistics October 2026 debit balances customers securities margin accounts | https://www.advisorperspectives.com/dshort/updates/2026/11/20/margin-debt-finra-october-2026 ／Advisor Perspectives | 2026-11-20 | 2026-11-22T09:15:00+08:00 |
| retail.aaii | AAII 看多 30.8%、中性 17.8%、看空 51.4%（2026-11-11 當週） | AAII sentiment survey November 19 2026 bullish bearish | https://www.aaii.com/sentimentsurvey ／AAII | 2026-11-11 | 2026-11-22T09:15:00+08:00 |
| retail.social_sentiment | Vanda：散戶截至 2026-11-13 當週買進 NVDA 約 $1.9–2bn，占散戶買盤 61%；11-16 已有 8.9% 散戶組合賣出 NVDA | wallstreetbets November 2026 traders retail Nvidia puts | https://axios.com/2026/11/16/nvidia-stocks-options-retail ／Axios | 2026-11-16 | 2026-11-22T09:15:00+08:00 |
| institutional.bofa_jpm_survey | BofA 11 月 FMS：現金 3.6%、AI 泡沫 34% 與 AI hyperscaler 信用事件 31% 為前兩大尾部風險、科技淨超配降至 12%、淨 38% 認為過度投資、52% 預期六個月內至少一家 hyperscaler 下修 capex | BofA Global Fund Manager Survey November 2026 cash level AI bubble | https://fortune.com/2026/11/17/ai-bubble-popping-bofa-fund-manager-survey-largest-cut-since-2006/ ／Fortune | 2026-11-17 | 2026-11-22T09:15:00+08:00 |
| monetary.cpi_yoy | CPIAUCSL fallback：最新公布的 CPI 年增 3.7%（2026-09 月資料，2026-10-14 發布）；10 月 CPI 月增 0.4% 但因 2025-10 未採價，BLS 未公布 10 月年增 | October 2026 CPI consumer price index BLS year over year | https://www.bls.gov/news.release/cpi.nr0.htm?release=20261014 ／BLS；https://www.bls.gov/cpi/notices/2026/12m-changes-202610.htm | 2026-10-14 | 2026-11-22T09:10:00+08:00 |
| monetary.treasury_auctions | 10Y 標售 $42bn：得標 5.020% 對 WI 5.010%（tail 1 bp），bid-to-cover 2.46 | Treasury 10-year note auction November 2026 high yield bid-to-cover tail | https://www.newsquawk.com/headlines/us-sells-usd-42bln-of-10-year-notes-tails-1bps ／Newsquawk | 2026-11-10 | 2026-11-22T09:10:00+08:00 |
| monetary.treasury_auctions | 30Y 標售 $25bn：得標 5.441% 對 WI 5.437%（tail 0.4 bp），bid-to-cover 2.36 | 30-year bond auction November 2026 Treasury results tail bid-to-cover | https://www.roic.ai/news/us-30-year-treasury-auction-tails-as-demand-weakens-11-12-2026 ／ROIC | 2026-11-12 | 2026-11-22T09:10:00+08:00 |
| monetary.treasury_auctions | 10Y TIPS 再開 $19bn：實質殖利率 2.903%（2002 年以來最高），tail 0.3 bp，bid-to-cover 2.43 | 10-year TIPS reopening auction November 2026 $19 billion high yield | https://tipswatch.com/2026/11/19/10-year-tips-auction-gets-real-yield-of-2-903-highest-in-24-years/ ／Tipswatch | 2026-11-19 | 2026-11-22T09:10:00+08:00 |
| monetary.fedwatch | 利率期貨隱含 12 月升息 25 bps 逾 90% | FedWatch December hike probability Fed funds futures November 20 2026 | https://tradingeconomics.com/united-states/implied-rates/news/602003 ／Trading Economics | 2026-11-17 | 2026-11-22T09:10:00+08:00 |
| monetary.fedwatch | 10 月 FOMC 會議紀錄：維持利率為 close call，部分委員主張升息 25 bps | FOMC minutes released November 18 2026 October meeting rate hike | https://www.investmentnews.com/equities/the-fed-came-close-to-an-october-rate-hike-fomc-minutes-show/269079 ／InvestmentNews | 2026-11-18 | 2026-11-22T09:10:00+08:00 |
| monetary.pboc | 中國 10 月新增人民幣貸款約 -1,000 億元（首次 10 月負增長），社融前十月增量 28.61 兆元、較去年少 2.29 兆 | China October 2026 aggregate financing new yuan loans PBOC | https://en.people.cn/n3/2026/1114/c90000-20519006.html ／People's Daily | 2026-11-14 | 2026-11-22T09:10:00+08:00 |
| monetary.private_credit_liquidity | BCRED Q3 tender 按比例接受 49.88%（連續第二季 gate proration / breach），申請約 $4.3bn（約 10% 股份） | BCRED redemption requests fourth quarter 2026 tender | https://altstreet.investments/news/bcred-q3-2026-tender-offer-prorated-49-88-percent-2026-11-02 ／AltStreet | 2026-11-02 | 2026-11-22T09:11:00+08:00 |
| monetary.private_credit_liquidity | Stanger：非交易型 BDC Q3 淨流出 $4.1bn（連續第三季），募資 $1.5bn 為 2020 年 Q4 以來最低 | Stanger nontraded BDC net outflows $4.1B Q3 2026 date | https://irei.com/news/non-listed-bdc-net-outflows-surpass-4b-in-q3-as-fundraising-continues-to-decline/ ／IREI | 2026-11-16 | 2026-11-22T09:11:00+08:00 |
| ai.hyperscaler_capex | Microsoft：曆年 2026 capex 指引自約 $175bn 下修至約 $170bn（FY27 Q1 法說會，第三方 GPU 交付遞延） | Microsoft fiscal first quarter 2027 results Amy Hood calendar 2026 capex $170 billion GPU-as-a-service delayed | https://finance.biggo.com/news/US_MSFT_2026-10-28 ／BigGo Finance；https://www.hl.co.uk/news/ai-hyperscalers-are-expected-to-finish-the-year-spending-a-whopping-828-billion-on-capex ／Hargreaves Lansdown | 2026-10-28 | 2026-11-22T09:11:00+08:00 |
| ai.hyperscaler_capex | Alphabet：2026 capex 維持 $195–205bn，2027 年將顯著增加 | Alphabet Q3 2026 earnings capital expenditures guidance 2026 2027 | https://ny1.com/nyc/all-boroughs/ap-top-news/2026/10/28/google-misses-revenue-expectations-alphabet-stock-sinks-in-early-after-hours-trading ／AP via NY1 | 2026-10-28 | 2026-11-22T09:10:00+08:00 |
| ai.hyperscaler_capex | Amazon：2026 現金 capex 約 $220bn 維持，2027 年明顯更多 | Amazon Q3 2026 earnings capex 2026 guidance Jassy | https://ir.aboutamazon.com/news-release/news-release-details/2026/Amazon-com-Announces-Third-Quarter-Results/ ／Amazon IR | 2026-10-29 | 2026-11-22T09:10:00+08:00 |
| ai.hyperscaler_capex | Meta：2026 capex 指引 $130–145bn 收窄為 $135–145bn（下緣上調） | Meta Q3 2026 earnings capital expenditures outlook 2026 2027 | https://finviz.com/news/405782/meta-reports-third-quarter-2026-results ／Meta 新聞稿 via Finviz | 2026-10-21 | 2026-11-22T09:10:00+08:00 |
| ai.openai_anthropic_revenue | Anthropic S-1：2026 上半年營收 $16.29bn，Q2 營收 $11.6bn | Anthropic S-1 filing revenue run-rate 2026 | https://www.fool.com/investing/2026/10/26/5-key-numbers-from-anthropic-s-s-1-filing/ ／The Motley Fool | 2026-10-26 | 2026-11-22T09:11:00+08:00 |
| ai.openai_anthropic_revenue | OpenAI 年化經常性營收接近 $70bn | OpenAI annualized revenue run rate November 2026 | https://axios.com/2026/09/29/scoop-openais-annual-recurring-revenue-nears-70b ／Axios | 2026-09-29 | 2026-11-22T09:11:00+08:00 |
| ai.customer_concentration_rpo | Oracle RPO $664bn（2026-08-31，約半數來自 OpenAI）；CoreWeave backlog $132.5bn 中 OpenAI 合約最高 $22.4bn | Oracle remaining performance obligations OpenAI concentration CoreWeave backlog November 2026 | https://www.tikr.com/blog/oracles-backlog-is-about-half-openai-which-could-only-scrape-together-11bn ／TIKR | 2026-09-30 | 2026-11-22T09:11:00+08:00 |
| ai.compute_supply_demand | Nvidia Q3 FY27：營收 $115.8bn，data center $107.6bn（年增 110%），Q4 指引 $130bn | Nvidia third quarter fiscal 2027 results data center revenue outlook November 2026 | https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Financial-Results-for-Third-Quarter-Fiscal-2027/ ／NVIDIA IR | 2026-11-17 | 2026-11-22T09:11:00+08:00 |
| ai.compute_supply_demand | TrendForce：2027 年 HBM 均價年增 121%、供給受限 | TrendForce DRAM HBM contract price forecast Q1 2027 November 2026 | https://www.trendforce.com/presscenter/news/20260929-13255.html ／TrendForce | 2026-09-29 | 2026-11-22T09:11:00+08:00 |
| ai.hyperscaler_financing_mix | [quarterly_state] Alphabet Q3 capex $51.4bn、FCF -$9.1bn；Amazon TTM FCF -$42.4bn；Meta Q3 capex $34.91bn、FCF 約 -$2.12bn；Microsoft FY27 Q1 FCF $18.63bn；Oracle FY27 Q1 FCF 約 -$5bn | Amazon third quarter 2026 capital expenditures free cash flow; Oracle Q1 fiscal 2027 capex | https://fourweekmba.com/ai-metas-q3-explained-capex-outran-its-cash-by-2-1-billion/ ／FourWeekMBA；https://www.oracle.com/news/announcement/q1fy27-earnings-release-2026-09-10/ ／Oracle | 2026-09-30 | 2026-11-22T09:11:00+08:00 |
| ai.hyperscaler_financing_mix | [quarterly_state] Fitch：2026 年主要 hyperscaler 發債約 $277bn（截至 2026-11-11） | hyperscaler bond sale November 2026 Fitch issuance | https://technode.global/2026/11/18/surging-ai-borrowing-to-raise-corporate-bond-market-volatility-in-2027-says-fitch/ ／TechNode Global | 2026-11-18 | 2026-11-22T09:11:00+08:00 |
| ai.hyperscaler_financing_mix | [event_scan] Microsoft $25bn 十檔優先無擔保投資級公司債定價（峰值訂單 $115bn） | hyperscaler bond sale November 2026 | https://www.business-standard.com/world-news/microsoft-s-25-billion-blowout-bond-puts-it-in-ai-winners-circle-126103000215_1.html ／Business Standard | 2026-10-29 | 2026-11-22T09:11:00+08:00 |
| ai.hyperscaler_financing_mix | [event_scan] 2026-10-29 至 11-04 五筆 hyperscaler 發債合計約 $66.9bn：Oracle $10bn 公司債、Alphabet €6bn、Meta $15bn 與 €9bn | hyperscaler bond sale November 2026 | https://fourweekmba.com/ai-five-hyperscaler-bond-deals-raise-66-9b-oracle-pays-8-65/ ／FourWeekMBA | 2026-11-04 | 2026-11-22T09:11:00+08:00 |
| ai.revenue_capex_gap | 分子：OpenAI 年化營收約 $70bn（Axios 2026-09-29）＋Anthropic Q2 營收 $11.6bn 年化約 $46bn，合計約 $116bn；分母：MSFT 約 170＋GOOGL 195–205＋AMZN 約 220＋META 135–145＋Oracle FY27 90–95，約 $810–835bn（分母：top-4＋Oracle）；缺口約 1:7；Microsoft AI run-rate 與 OpenAI 用量重疊故不計入 | Oracle fiscal 2027 capex guidance; Anthropic S-1 filing revenue run-rate 2026 | https://www.zacks.com/stock/news/3007007/will-rising-capex-weigh-on-oracle-s-free-cash-flow-outlook ／Zacks（Oracle FY27 capex $90–95bn） | 2026-10-28 | 2026-11-22T09:11:00+08:00 |
| ai.capital_cycle | [quarterly_state] 供給側 Nvidia data center 營收年增 110%；需求側 Google Cloud 年增 103%、Azure 年增 48%、AWS 年增 39%：供給增速高於多數需求 proxy | big tech combined capex 2026 total year-over-year growth after Q3 earnings | https://www.hl.co.uk/news/ai-hyperscalers-are-expected-to-finish-the-year-spending-a-whopping-828-billion-on-capex ／Hargreaves Lansdown；NVIDIA IR Q3 FY27 | 2026-11-17 | 2026-11-22T09:11:00+08:00 |
| ai.capital_cycle | [event_scan] SpaceX 約 $30–44bn 晶片融資架構置於資產負債表外（Apollo、Goldman Sachs 主導） | SpaceX chip financing off balance sheet November 2026 | https://www.semafor.com/article/11/18/2026/spacex-40-billion-chip-financing-to-stay-off-balance-sheet ／Semafor | 2026-11-18 | 2026-11-22T09:11:00+08:00 |
| ai.capital_cycle | [event_scan] Actis 支持的馬來西亞資料中心 $488M 銀團貸款延後（罕見暫停） | data center private credit financing deal week of November 16 2026 | https://www.bloomberg.com/news/articles/2026-11-16/asian-data-center-loan-syndication-is-delayed-in-rare-deal-pause ／Bloomberg | 2026-11-16 | 2026-11-22T09:11:00+08:00 |
| speculation.ai_rename_spac | AMPERA 以 SPAC 上市，投前估值約 $900M、募資最多 $357M（AI 能源題材）；7 日窗內無 +AI 改名 | SPAC merger AI announcement November 17 2026 OR November 18 2026 OR November 19 2026 | https://dealroom.co/news/173725-ampera-to-go-public-via-spac-at-900m-valuation-raising-up-to-357m/ ／Dealroom | 2026-11-17 | 2026-11-22T09:10:00+08:00 |
| speculation.ipo_heat | 2026-11-16 當週美國 IPO 僅 1 檔（Anthropic），$83 高於區間定價、募資約 $81.3bn，首日 +17%、週報酬 +7% | "US IPO Weekly Recap" Anthropic debut week November 16 2026 | https://www.renaissancecapital.com/IPO-Center/News/122813/us-ipo-weekly-recap-anthropic-seesaws-in-record-debut ／Renaissance Capital | 2026-11-20 | 2026-11-22T09:10:00+08:00 |
| speculation.microcap_moonshots | 0 件：7 日窗內無符合「<$1B、單日 ≥100%、新聞稿疊 2＋熱門主題且季營收 ≤$5M」者（NXAT 2026-11-20 +145% 無新聞稿、單一主題，不合格） | small cap stock soars quantum AI announcement November 2026 shares surge 200%; top stock gainers today small cap soars November 20 2026; stock soars 100% quantum OR fusion OR "crypto treasury" OR space announcement week of November 16 2026 microcap | Longbridge、Benzinga、StockAnalysis、StockTitan、RTTNews、Globe and Mail | — | 2026-11-22T09:10:00+08:00 |
| speculation.upcoming_ai_ipos | Anthropic（ANT）2026-11-19 於 Nasdaq 掛牌，$83 定價、募資約 $81.34bn，首日收 $97.17（+17.1%）；OpenAI 目標 2027 年 | Anthropic IPO pricing first day trading November 2026 | https://www.itv.com/news/2026-11-19/anthropic-begins-trading-in-the-biggest-ipo-on-record ／ITV | 2026-11-19 | 2026-11-22T09:10:00+08:00 |
| speculation.insider_form4 | 0 件：14 日窗內未取得具 SEC EDGAR filing URL、申報日、交易日與金額的 AI 領導股內部人賣出 | Form 4 insider sale Nvidia Jensen Huang shares sold November 2026 SEC filing; insider selling Form 4 Palantir OR Oracle OR Meta OR Broadcom OR CoreWeave executive sold shares November 2026; site:sec.gov Form 4 NVIDIA OR Microsoft OR Alphabet OR Amazon 2026-11-17 OR 2026-11-18 OR 2026-11-19 | SEC EDGAR、MarketScreener、openinsider（不可達）、secform4 | — | 2026-11-22T09:10:00+08:00 |
| speculation.equity_put_call | Cboe equity put/call 0.72（日資料：puts 2,159,352／calls 2,978,797） | Cboe equity put/call ratio November 20 2026 | https://www.cboe.com/us/options/market_statistics/daily/?dt=2026-11-12 ／Cboe | 2026-11-12 | 2026-11-22T09:10:00+08:00 |
| structural.leveraged_etf_aum | TQQQ 規模約 $34.24bn | TQQQ SOXL assets under management billion November 2026 | https://trackinsight.com/en/fund/TQQQ ／Trackinsight | 2026-11-11 | 2026-11-22T09:10:00+08:00 |
| structural.leveraged_etf_aum | SOXL 10 月底規模 $24.31bn、10 月淨流入 $7.27bn、10 月報酬 -47.89% | leveraged ETF assets November 2026 TQQQ SOXL NVDL | https://247wallst.com/investing/2026/11/03/dip-buyers-in-leveraged-tech-etfs-are-getting-crushed/ ／24/7 Wall St. | 2026-11-03 | 2026-11-22T09:10:00+08:00 |
| structural.us_single_stock_etf | GraniteShares 2 倍多／空 Anthropic ETF（AIL／ANS）生效，預計 2026-11-23 掛牌 | GraniteShares AIL ANS "effective" Anthropic Nasdaq IPO November 2026 | https://www.globenewswire.com/news-release/2026/11/21/3407923/0/en/graniteshares-introduces-2x-long-and-2x-short-anthropic-etfs.html ／GlobeNewswire | 2026-11-13 | 2026-11-22T09:10:00+08:00 |
| structural.zero_dte | SPX 0DTE（2026-10 月資料）月度 ADV 358 萬口、SPX ADV 550 萬口，0DTE 佔比約 65% | Cboe October 2026 trading volume 0DTE SPX share | https://www.cboe.com/insights/posts/market-metrics-that-matter-derivatives-october-2026-volume-highlights ／Cboe | 2026-10-31 | 2026-11-22T09:10:00+08:00 |
| structural.options_volume | OCC（2026-10 月資料）：總選擇權 1,619,684,735 口（年減 3.3%）、ETF 選擇權 713,968,067 口（年增 21.7%）、個股選擇權 751,858,666 口（年減 21.6%） | OCC October 2026 monthly volume report ETF options 713,968,067 | https://www.theocc.com/company-information/newsroom ／OCC Newsroom（2026-11-03 October 2026 Monthly Volume Report） | 2026-11-03 | 2026-11-22T09:10:00+08:00 |
| structural.cross_asset_derivatives | VIX 28.44 對 VIX3M 27.03（backwardation）；COR1M 29.30 | VIX term structure VIX3M contango SKEW index week November 20 2026 | https://optionsanalysissuite.com/market/vix-term-structure ／Options Analysis Suite；https://www.cboe.com/us/indices/dashboard/cor1m/ ／Cboe | 2026-11-19 | 2026-11-22T09:10:00+08:00 |
| structural.margin_debt_crosscheck | FINRA margin debt（2026-10 月資料）1,448,360 百萬美元；margin debt／市值比未取得 | FINRA margin statistics October 2026 debit balances customers securities margin accounts | https://www.gurufocus.com/economic_indicators/4264 ／GuruFocus | 2026-10-31 | 2026-11-22T09:10:00+08:00 |
| structural.ai_infrastructure_debt | CoreWeave 2026-09-30 總負債約 $46.9bn（有追索權 $41.6bn）、現金 $4.1bn；Q3 營收 $3.66bn、backlog $132.5bn | CoreWeave third quarter 2026 results debt liquidity | https://www.constellationr.com/insights/news/coreweaves-q3-shows-revenue-surge-ceo-aims-allay-debt-worries ／Constellation Research | 2026-11-10 | 2026-11-22T09:11:00+08:00 |
| structural.ai_infrastructure_debt | CoreWeave 一年內到期債務約 $10.6bn、未動用額度約 $5.7bn（10-Q 第三方解讀） | CoreWeave third quarter 2026 results debt liquidity | https://fourweekmba.com/ai-coreweaves-2027-debt-payments-jump-77-to-11b-10-q-shows/ ／FourWeekMBA | 2026-11-10 | 2026-11-22T09:11:00+08:00 |
| structural.ai_infrastructure_debt | CoreWeave 洽談至少 $4bn 投資級擔保貸款（收益率約 7–7.5%，Morgan Stanley、MUFG 主辦，Nvidia 晶片＋投資級客戶合約擔保） | CoreWeave investment-grade loan $4 billion November 2026 | https://aiweekly.co/alerts/coreweave-shops-4b-investment-grade-loan-at-7-75-half-the-yield-of-its-14-junk ／AI Weekly（引 Bloomberg） | 2026-11-11 | 2026-11-22T09:11:00+08:00 |
| structural.ai_infrastructure_debt | Bain 旗下 Bridge Data Centres 最多 $6.6bn 擴大貸款，Citi／JPM 加入晶片管制條款 | data center private credit financing deal week of November 16 2026 | https://www.bloomberg.com/news/articles/2026-11-18/us-banks-seek-chip-curbs-clause-on-loan-to-bain-data-center-firm ／Bloomberg | 2026-11-18 | 2026-11-22T09:11:00+08:00 |

## 本次預測存檔

```json
{
  "date": "2026-11-22",
  "iso_week": "2026-W47",
  "weekday": "Sunday",
  "timezone": "Asia/Taipei",
  "question_version": 1,
  "resolution_version": 1,
  "answer": "yes",
  "horizon_end": "2027-05-23",
  "prior_date": "2026-11-08",
  "prior_answer": null,
  "flip_evidence": [],
  "yes_basis": [
    {
      "source_id": "valuation.ndx_drawdown",
      "claim": "NASDAQ-100 已距 52 週高點回撤 15.08%，只差約 11.69% 即達 R1 門檻，跌勢在 11 月加速。"
    },
    {
      "source_id": "monetary.fedwatch",
      "claim": "Fed 在通膨回升下準備 12 月升息（期貨隱含逾 90%），股市修正得不到政策緩衝。"
    },
    {
      "source_id": "valuation.ai_credit_schism",
      "claim": "CoreWeave 債券仍處 1,000 bps 以上的困境定價，信用端已把 neocloud 與 hyperscaler 分開定價，R3 與 R1 互相強化。"
    }
  ],
  "r1_drawdown_pct": 15.08,
  "resolution": null
}
```

本報告為條件式判斷，非投資建議或擇時訊號。
