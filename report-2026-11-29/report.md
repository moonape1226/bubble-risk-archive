# 2026-11-29 AI 泡沫破裂預測報告
報告日期：2026-11-29｜ISO 週次：2026-W48｜預測窗口：2026-11-29 → 2027-05-30｜前次基準：report-2026-11-22（7天前）

## 結論
**結論：yes**

R1 市場回撤仍是主導路徑：NASDAQ-100 在 2026-11-20 收盤已較 52 週高點低 19.84%，感恩節週雖反彈約 6.8%，2026-11-27 仍距 52 週高點回撤 14.41%，再跌約 12.38% 即觸發 R1；而 Fed 在 12/08–09 會議的升息定價約 97–100%，修正得不到政策緩衝。信用端 CoreWeave（總債務約 $47.5bn）無擔保債在 2026-11-24 創發行以來新低、殖利率約 18%，銀行亦因晶片出口管制暫停多筆資料中心貸款，R3 與 R1 互相強化，使窗口內至少一條路徑完成的可能性仍高於不完成。

## 解析條件
**問題：** 自報告日起 182 天內，AI 泡沫是否破裂？

窗口內以下任一條件成立即解析為 yes，否則為 no：

- **R1 市場回撤：** FRED `NASDAQ100` 任一日收盤 ≤ 該日（含）之前 252 個交易日最高收盤 × 0.75，即自 52 週高點回撤 ≥ 25%。
- **R2 資本支出收縮：** Microsoft、Alphabet、Amazon、Meta 四家之中至少兩家，在財報、法說會或 8-K 中將當年度或次年度資本支出指引下修（相較該公司前一次正式指引）。
- **R3 AI 信用事件：** 以 AI 資料中心／算力為主業、負債 ≥ 50 億美元的借款人，發生破產申請、超過寬限期的付款違約，或完成 distressed exchange。

解析版本：v1

## 三條路徑現況

### R1 市場回撤
NASDAQ-100 最新收盤 26,726.39（2026-11-27），252 個交易日收盤高點 31,224.69（2026-10-06），距 52 週高點回撤 14.41%；R1 門檻水位 23,418.52，自最新收盤再跌約 12.38% 即觸發（`valuation.ndx_drawdown`）。同一 252 日窗口內，2026-11-20 收盤 25,028.98，較高點低 19.84%、距門檻僅約 6.43%；隨後 2026-11-23 Nvidia 董事會恢復 Jensen Huang 執行長職務、Nvidia 單日 +31.48%，NASDAQ-100 一日回升至 26,746.10，全週約 +6.8%。S&P 500 2026-11-25 收 7,182.78、距 200DMA -2.31%、距 52 週均線 -1.02%，仍在 200 日均線之下（`valuation.sp500_trend`）。VIX 2026-11-26 為 26.80；共同時間軸 7 日窗（2026-11-18 → 2026-11-25）VIX +15.19%、S&P 500 -1.92%，comove=false，屬正常避險負相關（`structural.vix_spx_comove`）；2026-11-27 VIX 23.81 對 VIX3M 23.82，期限結構自 backwardation 回到近乎持平（`structural.cross_asset_derivatives`）。CNN Fear & Greed 由一週前約 10 回升至 2026-11-27 的 25（`retail.fear_greed`）。

**判讀：** 回撤在 11/20 一度完成門檻的約八成，感恩節週的反彈把距離拉回到約 12.38%，但並未改變推動越線的條件：12/08–09 FOMC 預期升息、12/10 公布 11 月 CPI、2027 年 1 月下旬至 2 月初的 hyperscaler 財報，以及 margin 與槓桿 ETF 部位仍處高位。以 VIX 23.81–26.80 的波動水位，半年內再跌 12.38% 並非尾部情境；反向力量是 11/27 的廣度轉強（NYSE 上漲家數對下跌約 3.25:1）與年底季節性。

### R2 資本支出收縮
- Microsoft：2026-10-28（FY27 Q1 法說會）將曆年 2026 capex 指引自約 $175bn 下修至約 $170bn——**下修**，歸因於 GPU 容量交付遞延；並稱 FY2027 capex 將成長（`ai.hyperscaler_capex`）。
- Alphabet：2026-10-28 維持 2026 年 $195–205bn——**持平**，並稱 2027 年將「顯著增加」、數字留待 Q4 法說會。
- Amazon：2026-10-29 表示 2027 年支出將「明顯多於」2026 年，未給 2027 金額——**持平**（2026 年指引未變）。
- Meta：Q3 法說會未提供 2027 年 capex 展望——**未提供指引**（2027 年）。

四家中目前一家下修（Microsoft，2026-10-28，在本次預測窗口之前），其餘三家皆預告 2027 年續增；市場共識 2027 年四家合計約 $934.5bn、較 2026 年指引的約 $732.5bn 增加約 28%。窗口內有兩輪財報：2027 年 1 月下旬至 2 月初的 Q4 財報與 2027 年 4 月下旬的 Q1 財報（日期皆尚未公布）。

**判讀：** 距 R2 仍遠。需求端證據仍強：H100 租金 11 月平均約 $3.51／小時、較 10 月 +6.3%，B200 月增 10.9%（`ai.compute_supply_demand`），Alphabet 第一方模型 API 每分鐘處理約 320 億 tokens、年增逾 4 倍（`ai.token_growth`）。R2 需要兩家在窗口內正式下修，較可能作為 R1 或融資成本惡化的下游結果出現，而非獨立觸發。

### R3 AI 信用事件
符合規模門檻的主要借款人是 CoreWeave：10-Q 揭露 2026-09-30 總債務約 $47.5bn、三項額度未動用約 $5.7bn（`structural.ai_infrastructure_debt`）。信用定價方面，CoreWeave 2031 年到期債 2026-11-24 報 76.3 與 80.9 美分、皆為發行以來新低，無擔保債殖利率約 17.9–18.6%（`valuation.ai_credit_schism`）。同期其擔保融資管道仍開：Morgan Stanley 與 MUFG 正準備銷售一筆 $4.5bn、以 Meta 合約所購 GPU 擔保的貸款，初步定價約 7–7.5%，但所得不用於償付無擔保債（`structural.ai_infrastructure_debt`）。更廣的 neocloud 融資轉緊：2026-11-25 報導指出銀行因美國晶片出口管制的法律風險，放棄 Digital Halo 的 $372M 全額包銷貸款、重新評估 Aolani 的 $480M 貸款，至少一檔私募信貸基金婉拒 GMI Cloud 的 $300M 貸款，Bridge Data Centres 的 $6.6bn 貸款進入額外盡職調查。本次檢索未見任何規模達標借款人的付款違約、寬限期、covenant waiver、distressed exchange 或破產申請。

**判讀：** R3 尚未觸發，但 CoreWeave 的無擔保債定價處於困境區，而擔保與無擔保融資之間的價差（約 7% 對約 18%）顯示市場把風險集中在無擔保層級——窗口內若 R1 式股價重挫或晶片管制使擔保貸款市場也關閉，distressed exchange 是最可能的觸發形式。$4.5bn Meta 擔保貸款若順利完成，可暫緩流動性壓力，故 R3 本身的完成可能性仍低於 R1。

## 支持 yes 的證據
- [R1] NASDAQ-100 2026-11-20 收盤 25,028.98，已較 52 週高點低 19.84%、距 R1 門檻 23,418.52 僅約 6.43%；2026-11-27 反彈後仍距 52 週高點回撤 14.41%，S&P 500 仍低於 200DMA（-2.31%）。`valuation.ndx_drawdown` `valuation.sp500_trend`
- [R1] Fed 在修正中收緊：FedWatch 顯示 12/08–09 會議升息 25 bps 定價約 97.4%（2026-11-27 週報），亦有報導指為 100%；最新年增 CPI 3.7%（2026-09 月資料），10 月月增 0.4%，10Y 名目 4.85%、實質 2.73%（2026-11-25），通膨封住政策緩衝空間。`monetary.fedwatch` `monetary.cpi_yoy` `monetary.dfii10`
- [R3] CoreWeave（總債務約 $47.5bn）2031 年債 2026-11-24 報 76.3 與 80.9 美分、皆創發行以來新低，無擔保債殖利率約 18%，與其約 7–7.5% 的擔保貸款價差顯示無擔保層級已被當作困境信用定價。`valuation.ai_credit_schism` `structural.ai_infrastructure_debt`
- [R3] neocloud 融資管道收縮：2026-11-25 報導銀行因晶片出口管制放棄或重評 Digital Halo（$372M）、Aolani（$480M）貸款，私募信貸婉拒 GMI Cloud（$300M），Bridge Data Centres $6.6bn 貸款延長審查；Datasection 2026-11-16 因訂單流失與海外租約到期將營收指引下修 89%。`structural.ai_infrastructure_debt` `ai.capital_cycle`
- [R1] 去槓桿燃料仍在：FINRA margin debt 10 月約 $1.45T、年增約 22%；BofA 11 月調查（2026-11-17）現金水位 3.6%，低於 4.0% 賣出訊號；感恩節週 7 檔 Anthropic 2 倍單一個股 ETF 於 2026-11-23 起掛牌。`retail.margin_debt` `institutional.bofa_jpm_survey` `structural.us_single_stock_etf`
- [整體] 私募信貸贖回壓力持續：BCRED Q3 tender 按比例接受約 49.9%（2026-11-03 申報），Blue Owl Credit Income Corp. 贖回申請達 16.8%、按比例接受 29.8%，gate proration / breach 已跨多檔基金。`monetary.private_credit_liquidity`
- [整體] 投機性 AI 資產轉弱：Anthropic 在感恩節週首度跌破 IPO 價，Renaissance IPO Index 年初至今 -6.8% 對 S&P 500 +5.8%（2026-11-25）。`speculation.ipo_heat` `speculation.upcoming_ai_ipos`

## 支持 no 的證據
- [R1] 反彈力度強且廣：NASDAQ-100 由 2026-11-20 的 25,028.98 回升至 2026-11-27 的 26,726.39（約 +6.8%），S&P 500 創 2008 年以來最佳感恩節週（+5.6%），11/27 NYSE 上漲對下跌約 3.25:1、11 大類股全數上漲；CNN Fear & Greed 由約 10 升至 25。`valuation.ndx_drawdown` `breadth.advance_decline` `retail.fear_greed`
- [R2] AI 需求端仍在加速：H100 租金 11 月平均約 $3.51／小時（月增 6.3%）、B200 月增 10.9%；Alphabet 第一方模型 API 每分鐘約 320 億 tokens、年增逾 4 倍，算力尚無過剩跡象。`ai.compute_supply_demand` `ai.token_growth`
- [R2] 四家 hyperscaler 只有 Microsoft 下修且屬交付遞延，Alphabet、Amazon 預告 2027 年 capex 明顯增加，共識 2027 年四家合計約 $934.5bn（較 2026 年 +28%），R2 所需的「窗口內兩家正式下修」目前看不到。`ai.hyperscaler_capex`
- [R3] 整體信用與資金市場仍平靜：HY OAS 3.77%、IG OAS 0.99%（2026-11-26）處循環低位；SOFR−IORB +5 bps、99th 尾差 +13 bps（2026-11-25），SRF 動用 23.15（十億美元，2026-11-27，屬月底例行），secured funding 無失序跡象。`monetary.hy_oas` `monetary.ig_oas` `monetary.repo_stress_srf`
- [R3] CoreWeave 擔保融資仍可取得：Morgan Stanley／MUFG 準備銷售 $4.5bn、以 Meta 合約 GPU 擔保、定價約 7–7.5% 的貸款，可紓緩近期流動性。`structural.ai_infrastructure_debt`
- [整體] 美債需求偏軟但未失序：2026-11-25 7 年期標售 $44bn、得標 4.708% 對 WI 4.698%（tail 1 bp）、bid-to-cover 2.43；10Y 自前次 4.92% 降至 4.85%，10Y 期限溢價自 0.9864% 降至 0.8888%。`monetary.treasury_auctions` `monetary.dgs10` `monetary.term_premium`
- [R1] 估值已部分洩壓：S&P 500 本益比 23.55、Shiller CAPE 36.44（2026-11-20），等權重 RSP 年初至今 +13.97% 對 SPY +5.92%（2026-11-25），漲勢並非全靠少數權值股。`valuation.sp500_pe_cape` `breadth.rsp_spy`

## 與前期比較
前次結論：yes（report-2026-11-22）

本次結論：維持

- 前次 yes_basis `valuation.ndx_drawdown`：仍成立但減弱。前次 15.08%（2026-11-19）之後，11/20 收盤一度較高點低 19.84%，感恩節週反彈後回到 14.41%；「跌勢加速」的部分已被反彈逆轉，但距門檻仍只需再跌約 12.38%，且 252 日高點（2026-10-06）在整個預測窗口內不會滾出視窗。
- 前次 yes_basis `monetary.fedwatch`：仍成立。12/08–09 FOMC 升息定價由前次的逾 90% 升至約 97.4%（亦有報導為 100%），反彈並未改變政策收緊路徑。
- 前次 yes_basis `valuation.ai_credit_schism`：仍成立且加劇。CoreWeave 2031 年債 2026-11-24 創發行以來新低、殖利率約 18%，前次的約 1,062 bps 困境定價進一步惡化；同時 $4.5bn 擔保貸款顯示擔保層級仍可融資。
- 新增：2026-11-25 報導銀行因晶片出口管制暫停或重評多筆資料中心貸款（`structural.ai_infrastructure_debt`），使 R3 的融資管道風險上升。
- 抵銷因素：Nvidia 執行長復職帶動 2026-11-23 單日大漲，市場廣度與情緒回升（`breadth.advance_decline`），這是本次沒有讓 yes 更堅定的主要原因。

## 資料缺漏與不確定性
- `valuation.mag7_multiples` ⛔ FETCH FAILED：本次未取得 11 月 Mag 7 合計本益比與其 10 年均值對照。估值面已由 S&P 500 本益比與 CAPE 涵蓋，此缺口不會改變結論。
- 最大不確定性一：12/08–09 FOMC 與 12/10 的 11 月 CPI。若 Fed 因通膨降溫而暫緩或只做一次性升息並轉為中性，折現率壓力解除、R1 的完成可能性下降，推向 no；若升息 50 bps 或預告續升，推向 yes。
- 最大不確定性二：Nvidia 執行長復職後的反彈能否延續。若 NASDAQ-100 收復 200 日均線並擴散到 neocloud 信用，R1 與 R3 都會降溫，推向 no；若反彈失敗並跌破 11/20 低點 25,028.98，距門檻僅剩約 6.43%，強烈推向 yes。
- 最大不確定性三：CoreWeave $4.5bn Meta 擔保貸款能否完成，以及晶片出口管制是否擴大到更多資料中心貸款；前者失敗或後者擴大推向 R3，前者完成則延後 R3。2027 年 1 月下旬至 2 月初的 hyperscaler 財報若出現第二家下修，會推向 R2。

## 數據附錄

### Raw data
| source_id | 指標 | 數值 | 來源（FRED series ID / URL） | 資料日期 | 抓取 timestamp |
|---|---|---|---|---|---|
| valuation.sp500_trend | sp500_trend latest（S&P 500 收盤） | 7182.78 | FRED API (series_id=SP500) | 2026-11-25 | 2026-11-29T09:07:21+08:00 |
| valuation.sp500_trend | sp500_trend dev200_pct（距 200DMA %） | -2.31 | FRED API (series_id=SP500) | 2026-11-25 | 2026-11-29T09:07:21+08:00 |
| valuation.ndx_drawdown | ndx_drawdown latest（NASDAQ-100 收盤） | 26726.39 | FRED API (series_id=NASDAQ100) | 2026-11-27 | 2026-11-29T09:07:21+08:00 |
| valuation.ndx_drawdown | ndx_drawdown high（252 日最高收盤） | 31224.69 | FRED API (series_id=NASDAQ100) | 2026-10-06 | 2026-11-29T09:07:21+08:00 |
| valuation.ndx_drawdown | ndx_drawdown drawdown_pct（距高點回撤 %） | 14.41 | FRED API (series_id=NASDAQ100) | 2026-11-27 | 2026-11-29T09:07:21+08:00 |
| retail.household_equity_allocation | BOGZ1FL153064486Q latest（家庭股票占金融資產 %，2026-Q2 季資料） | 48.2301354474 | FRED API (series_id=BOGZ1FL153064486Q) | 2026-04-01 | 2026-11-29T09:07:21+08:00 |
| monetary.fed_funds | DFEDTARU latest（Fed funds 目標上緣 %） | 4.0 | FRED API (series_id=DFEDTARU) | 2026-11-28 | 2026-11-29T09:07:21+08:00 |
| monetary.fed_funds | DFEDTARL latest（Fed funds 目標下緣 %） | 3.75 | FRED API (series_id=DFEDTARL) | 2026-11-28 | 2026-11-29T09:07:21+08:00 |
| monetary.hy_oas | BAMLH0A0HYM2 latest（HY OAS %） | 3.77 | FRED API (series_id=BAMLH0A0HYM2) | 2026-11-26 | 2026-11-29T09:07:21+08:00 |
| monetary.ig_oas | BAMLC0A0CM latest（IG OAS %） | 0.99 | FRED API (series_id=BAMLC0A0CM) | 2026-11-26 | 2026-11-29T09:07:21+08:00 |
| monetary.dgs10 | DGS10 latest（10Y 名目殖利率 %） | 4.85 | FRED API (series_id=DGS10) | 2026-11-25 | 2026-11-29T09:07:21+08:00 |
| monetary.dfii10 | DFII10 latest（10Y 實質殖利率 %） | 2.73 | FRED API (series_id=DFII10) | 2026-11-25 | 2026-11-29T09:07:21+08:00 |
| monetary.t10yie | T10YIE latest（10Y 損益平衡通膨 %） | 2.15 | FRED API (series_id=T10YIE) | 2026-11-27 | 2026-11-29T09:07:21+08:00 |
| monetary.wti | DCOILWTICO latest（WTI 美元／桶） | 82.24 | FRED API (series_id=DCOILWTICO) | 2026-11-24 | 2026-11-29T09:07:21+08:00 |
| monetary.t5yifr | T5YIFR latest（5y5y forward %） | 2.14 | FRED API (series_id=T5YIFR) | 2026-11-27 | 2026-11-29T09:07:21+08:00 |
| monetary.term_premium | THREEFYTP10 latest（Kim-Wright 10Y 期限溢價 %） | 0.8888 | FRED API (series_id=THREEFYTP10) | 2026-11-20 | 2026-11-29T09:07:21+08:00 |
| monetary.repo_stress_srf | SOFR latest（SOFR %） | 3.95 | FRED API (series_id=SOFR) | 2026-11-25 | 2026-11-29T09:07:21+08:00 |
| monetary.repo_stress_srf | SOFR99 latest（SOFR 99th 分位 %） | 4.03 | FRED API (series_id=SOFR99) | 2026-11-25 | 2026-11-29T09:07:21+08:00 |
| monetary.repo_stress_srf | IORB latest（IORB %） | 3.9 | FRED API (series_id=IORB) | 2026-11-29 | 2026-11-29T09:07:21+08:00 |
| monetary.repo_stress_srf | RPONTTLD latest（Fed 隔夜 repo 操作量，十億美元） | 23.15 | FRED API (series_id=RPONTTLD) | 2026-11-27 | 2026-11-29T09:07:21+08:00 |
| monetary.walcl | WALCL latest（Fed 資產） | 6,732,044（$6.73T，百萬美元） | FRED API (series_id=WALCL) | 2026-11-25 | 2026-11-29T09:07:21+08:00 |
| monetary.ecb_boj | ECBASSETSW latest（ECB 資產） | 5,923,063（€5.92T，百萬歐元） | FRED API (series_id=ECBASSETSW) | 2026-11-20 | 2026-11-29T09:07:21+08:00 |
| monetary.ecb_boj | JPNASSETS latest（BOJ 資產） | 6,261,882（¥626.19T，億日圓） | FRED API (series_id=JPNASSETS) | 2026-10-01 | 2026-11-29T09:07:21+08:00 |
| structural.vix_spx_comove | VIXCLS latest（VIX 收盤） | 26.8 | FRED API (series_id=VIXCLS) | 2026-11-26 | 2026-11-29T09:07:21+08:00 |
| structural.vix_spx_comove | vix_spx_comove vix（共同時間軸 7 日窗終點） | 28.29 | FRED API (series_id=VIXCLS, SP500) | 2026-11-25 | 2026-11-29T09:07:21+08:00 |
| structural.vix_spx_comove | vix_spx_comove vix_chg_pct（7 日窗 VIX 變動 %） | 15.19 | FRED API (series_id=VIXCLS) | 2026-11-25 | 2026-11-29T09:07:21+08:00 |
| structural.nbfi_bank_loans | LNFACBW027SBOG latest（銀行對 NBFI 放款，十億美元（$2.14T）） | 2137.5731 | FRED API (series_id=LNFACBW027SBOG) | 2026-11-18 | 2026-11-29T09:07:21+08:00 |

### Coverage
| source_id | 類別 / source bullet | 預定來源與方法 | 狀態 |
|---|---|---|---|
| valuation.sp500_pe_cape | Valuation／S&P 500 P/E and Shiller CAPE | WebSearch（primary: SEARCH；multpl／longtermtrends） | ✓ SEARCH-VERIFIED |
| valuation.mag7_multiples | Valuation／Mag 7 weighted P/E and AI leader P/S | WebSearch（無 11 月合計本益比與 10 年均值對照） | ⛔ FETCH FAILED |
| valuation.analyst_tp_decomposition | Valuation／Analyst TP upgrade decomposition | WebSearch，90d 且同季（Q4 未見可拆解 EPS／目標 PE 的頂級券商上調） | ✗ NOT DISCLOSED |
| valuation.sp500_trend | Valuation／S&P 500 price-trend deviation | scripts/fetch_macro.py sp500_trend | ✓ API |
| valuation.ndx_drawdown | Valuation／NASDAQ-100 drawdown from 52-week high | scripts/fetch_macro.py ndx_drawdown | ✓ API |
| valuation.ai_credit_schism | Valuation／AI 信用定價分歧 | WebSearch，14d | ✓ SEARCH-VERIFIED |
| breadth.rsp_spy | Breadth／S&P 500 equal-weight (RSP) vs cap-weight (SPY) | WebSearch | ✓ SEARCH-VERIFIED |
| breadth.top10_concentration | Breadth／Top-10 concentration | WebSearch | ✓ SEARCH-VERIFIED |
| breadth.advance_decline | Breadth／Advance/decline ratio, new high/low ratio | WebSearch | ✓ SEARCH-VERIFIED |
| retail.fear_greed | Retail Sentiment／CNN Fear & Greed Index | WebSearch（primary: SEARCH；cnn.com 不可直連） | ✓ SEARCH-VERIFIED |
| retail.margin_debt | Retail Sentiment／Margin Debt: FINRA | WebSearch（finra.org 不可直連） | ✓ SEARCH-VERIFIED |
| retail.aaii | Retail Sentiment／Retail survey: AAII | WebSearch | ✓ SEARCH-VERIFIED |
| retail.social_sentiment | Retail Sentiment／Social sentiment proxies | WebSearch，7d | ✓ SEARCH-VERIFIED |
| retail.household_equity_allocation | Retail Sentiment／Household equity allocation | scripts/fetch_macro.py BOGZ1FL153064486Q | ✓ API |
| retail.naaim | Retail Sentiment／NAAIM Exposure Index | WebSearch（公開資料延遲三個月，無當週數值） | ✗ NOT DISCLOSED |
| institutional.bofa_jpm_survey | Institutional Sentiment／BofA Fund Manager Survey and JPM | WebSearch（11 月 FMS 沿用） | ✓ SEARCH-VERIFIED |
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
| monetary.ecb_boj | Monetary & Credit／Global central bank liquidity cross-check | scripts/fetch_macro.py ECBASSETSW、JPNASSETS | ✓ API（ECBASSETSW ok，no_new_obs；JPNASSETS ok，no_new_obs） |
| monetary.pboc | Monetary & Credit／PBoC aggregate financing | WebSearch | ✓ SEARCH-VERIFIED |
| monetary.private_credit_liquidity | Monetary & Credit／Private-credit / non-bank fund liquidity stress | WebSearch，30d | ✓ SEARCH-VERIFIED |
| ai.hyperscaler_capex | AI Fundamentals／Hyperscaler capex guidance | WebSearch（Q3 財報指引沿用） | ✓ SEARCH-VERIFIED |
| ai.token_growth | AI Fundamentals／AI token volume growth rate | WebSearch（Alphabet Q3 財報揭露） | ✓ SEARCH-VERIFIED |
| ai.openai_anthropic_revenue | AI Fundamentals／OpenAI / Anthropic annualized revenue | WebSearch | ✓ SEARCH-VERIFIED |
| ai.customer_concentration_rpo | AI Fundamentals／Hyperscaler AI customer concentration 與 backlog 重複計算風險 | WebSearch | ✓ SEARCH-VERIFIED |
| ai.compute_supply_demand | AI Fundamentals／AI compute supply/demand and overcapacity risk | WebSearch | ✓ SEARCH-VERIFIED |
| ai.hyperscaler_financing_mix | AI Fundamentals／Hyperscaler 融資結構（capex vs FCF / 發債） | WebSearch：quarterly_state 季頻＋event_scan 30d | ✓ SEARCH-VERIFIED components=quarterly_state:ok,event_scan:ok |
| ai.revenue_capex_gap | AI Fundamentals／AI 營收對 capex 缺口 | WebSearch＋既有 bullets 組合 | ✓ SEARCH-VERIFIED |
| ai.depreciation_life | AI Fundamentals／GPU / 伺服器折舊年限變動 | WebSearch，30d | ✗ NOT DISCLOSED |
| ai.capital_cycle | AI Fundamentals／資本週期階段 | WebSearch：quarterly_state 季頻＋event_scan 30d | ✓ SEARCH-VERIFIED components=quarterly_state:ok,event_scan:ok |
| speculation.ai_rename_spac | Speculative Behavior／Search for past 7 days: AI rename / SPAC | WebSearch，7d | ✓ SEARCH-VERIFIED（0 件） |
| speculation.ipo_heat | Speculative Behavior／IPO market heat | WebSearch（Renaissance Capital weekly recap） | ✓ SEARCH-VERIFIED |
| speculation.microcap_moonshots | Speculative Behavior／Microcap thematic moonshots | WebSearch，7d | ✓ SEARCH-VERIFIED（0 件） |
| speculation.upcoming_ai_ipos | Speculative Behavior／Upcoming AI IPOs | WebSearch，30d | ✓ SEARCH-VERIFIED |
| speculation.insider_form4 | Speculative Behavior／Insider selling at AI / market-leadership companies | WebSearch／SEC EDGAR，14d | ✓ SEARCH-VERIFIED（0 件） |
| speculation.equity_put_call | Speculative Behavior／Cboe equity-only put/call ratio | WebSearch（Cboe daily market statistics 轉載） | ✓ SEARCH-VERIFIED |
| structural.leveraged_etf_aum | Structural Leverage／US leveraged ETF AUM | WebSearch | ✓ SEARCH-VERIFIED |
| structural.us_single_stock_etf | Structural Leverage／US single-stock leveraged ETF approvals | WebSearch，30d | ✓ SEARCH-VERIFIED |
| structural.global_leveraged_approvals | Structural Leverage／Global leveraged product approvals | WebSearch，7d（韓國暫停新掛牌、日台禁止） | ✗ NOT DISCLOSED |
| structural.zero_dte | Structural Leverage／0DTE option volume | WebSearch（Cboe 月報） | ✓ SEARCH-VERIFIED |
| structural.options_volume | Structural Leverage／Options total volume: OCC | WebSearch（OCC 月報） | ✓ SEARCH-VERIFIED |
| structural.cross_asset_derivatives | Structural Leverage／Cross-asset derivatives / correlation checks | WebSearch | ✓ SEARCH-VERIFIED |
| structural.vix_spx_comove | Structural Leverage／VIX / S&P 500 co-movement | scripts/fetch_macro.py VIXCLS＋vix_spx_comove | ✓ API（VIXCLS ok；vix_spx_comove ok） |
| structural.margin_debt_crosscheck | Structural Leverage／Cross-reference only: FINRA margin debt | WebSearch | ✓ SEARCH-VERIFIED |
| structural.ai_infrastructure_debt | Structural Leverage／AI infrastructure debt financing / vendor-financing loops | WebSearch，30d | ✓ SEARCH-VERIFIED |
| structural.nbfi_bank_loans | Structural Leverage／Bank loans to nondepository financial institutions | scripts/fetch_macro.py LNFACBW027SBOG | ✓ API |
| structural.treasury_basis_trade | Structural Leverage／美債基差交易槓桿（Treasury basis-trade leverage） | script cftc_lev_funds／move_index／ofr_repo 皆 fetch_failed（主機不可達）→ WebSearch 取得 move_index | ✓ SEARCH-VERIFIED（cftc_lev_funds fetch_failed；move_index WebSearch ok；ofr_repo fetch_failed） |

### SEARCH-VERIFIED traceability
| source_id | 項目 | search query | 結果 URL／來源 | 發布或資料日期 | 抓取 timestamp |
|---|---|---|---|---|---|
| valuation.sp500_pe_cape | S&P 500 trailing P/E 23.55、Shiller CAPE 36.44 | S&P 500 PE ratio Shiller CAPE November 2026 multpl | https://www.longtermtrends.com/sp500-price-earnings-shiller-pe-ratio/ ／Long Term Trends | 2026-11-20 | 2026-11-29T09:20:00+08:00 |
| valuation.ai_credit_schism | CoreWeave 2031 年到期債 2026-11-24 報 76.3 與 80.9 美分（皆發行以來新低），無擔保債殖利率約 17.9–18.6% | CoreWeave news November 2026 loan bonds rebound late November | https://www.tikr.com/blog/coreweave-can-borrow-at-about-7-against-metas-contract-its-unsecured-bonds-yield-nearly-18 ／TIKR | 2026-11-24 | 2026-11-29T09:18:00+08:00 |
| breadth.rsp_spy | RSP 年初至今 +13.97% 對 SPY +5.92% | RSP equal weight vs SPY year to date November 2026 performance gap | https://totalrealreturns.com/n/RSP,SPY ／Total Real Returns | 2026-11-25 | 2026-11-29T09:20:00+08:00 |
| breadth.top10_concentration | S&P 500 前十大權重約 37.0% | S&P 500 top 10 stocks weight concentration late November 2026 | https://historyofmarket.com/sp500/scatter/ ／History of Market | 2026-11-24 | 2026-11-29T09:22:00+08:00 |
| breadth.advance_decline | NYSE 上漲對下跌約 3.25:1、52 週新高 55／新低 73；11/25 為 2.04:1、新高 54／新低 629 | NYSE advance decline new highs new lows week November 27 2026 breadth | https://www.ad-hoc-news.de/boerse/news/marktberichte/dow-jones-closes-up-1-18-prozent-as-ai-shares-rebound/70563087 ／ad-hoc-news | 2026-11-27 | 2026-11-29T09:20:00+08:00 |
| retail.fear_greed | CNN Fear & Greed 2026-11-27 為 25（一週前約 10） | CNN Fear Greed index November 27 2026 reading after Thanksgiving rally | https://atranicapital.substack.com/p/week-48-market-update-for-november-86e ／Atrani Capital | 2026-11-27 | 2026-11-29T09:20:00+08:00 |
| retail.margin_debt | FINRA margin debt（2026-10 月資料）1,448,360 百萬美元（約 $1.45T），月減約 2.3%，年增約 22%，6 月紀錄約 $1.50T | FINRA margin debt October 2026 debit balances | https://www.advisorperspectives.com/dshort/updates/2026/11/20/margin-debt-finra-october-2026 ／Advisor Perspectives；https://www.gurufocus.com/economic_indicators/4264/finra-investor-margin-debt ／GuruFocus | 2026-11-20 | 2026-11-29T09:22:00+08:00 |
| retail.aaii | AAII 看多 37.1%、中性 17.5%、看空 45.4%（2026-11-25 當週） | AAII investor sentiment survey week ending November 25 2026 OR November 18 2026 | https://seekingalpha.com/news/4676815-bullish-and-bearish-views-rise-aaii-survey-shows ／Seeking Alpha；https://www.aaii.com/sentimentsurvey ／AAII | 2026-11-25 | 2026-11-29T09:20:00+08:00 |
| retail.social_sentiment | r/WallStreetBets 用戶以約 $19,000 Nvidia call 在 2026-11-23 開盤獲利約 $376,900（1,984%） | wallstreetbets retail traders Nvidia rebound call options week November 23 2026 | https://www.newsminimalist.com/articles/nvidia-options-trader-nets-1984percent-profit-after-jensen-huangs-return-c1c1b57d ／News Minimalist（引 Bloomberg） | 2026-11-23 | 2026-11-29T09:24:00+08:00 |
| institutional.bofa_jpm_survey | BofA 11 月 FMS：現金水位 3.6%，低於 4.0% 賣出訊號 | BofA Global Fund Manager Survey November 2026 cash level AI bubble tail risk | https://www.newsquawk.com/headlines/bofa-fund-manager-survey-says-just-3-of-investors-predict-a-recession-while-cash-levels-are-at-36 ／Newsquawk | 2026-11-17 | 2026-11-29T09:26:00+08:00 |
| monetary.cpi_yoy | CPIAUCSL fallback：最新公布的 CPI 年增 3.7%（2026-09 月資料）；10 月 CPI 月增 0.4%，因 2025-10 未採價 BLS 未公布 10 月年增；11 月 CPI 2026-12-10 公布 | October 2026 CPI release BLS year over year inflation | https://www.bls.gov/news.release/cpi.nr0.htm?release=20261014 ／BLS；https://www.bls.gov/cpi/notices/2026/12m-changes-202610.htm ／BLS | 2026-10-14 | 2026-11-29T09:16:00+08:00 |
| monetary.treasury_auctions | 7 年期 $44bn：得標 4.708% 對 WI 4.698%（tail 1 bp），bid-to-cover 2.43（均值 2.48） | 7-year note auction November 25 2026 high yield bid-to-cover | https://www.roic.ai/news/treasury-7-year-auction-tails-as-demand-disappoints-11-25-2026 ／ROIC | 2026-11-25 | 2026-11-29T09:26:00+08:00 |
| monetary.treasury_auctions | 5 年期 $70bn：得標 4.719%，bid-to-cover 2.37 | Treasury 2-year 5-year note auction November 24 2026 results tail | https://jorgai.com/blog/treasury-auction-schedule-november-23-25-2026 ／Jorgai | 2026-11-24 | 2026-11-29T09:22:00+08:00 |
| monetary.fedwatch | CME FedWatch：12/08–09 FOMC 升息 25 bps 定價約 97.4% | stocks rally Thanksgiving week 2026 Nasdaq Fed hike odds November 24 2026 | https://coincentral.com/weekly-recap-stocks-post-best-thanksgiving-week-since-2008-as-ai-trade-rebounds ／CoinCentral | 2026-11-27 | 2026-11-29T09:17:00+08:00 |
| monetary.fedwatch | FedWatch：12/09 會議升息機會為 100%，已維持約兩週 | Fed December hike odds fall after Waller OR Powell remarks late November 2026 fed funds futures | https://www.fool.com/investing/2026/11/27/latest-interest-rate-forecast-is-in-spells-trouble-historically-expensive-ai-bull-market/ ／The Motley Fool | 2026-11-27 | 2026-11-29T09:17:00+08:00 |
| monetary.pboc | PBoC 外匯存款準備金率上調 2 個百分點至 6%（2026-11-15 生效）；11/25 MLF 續作 8,000 億元、對 1 兆元到期淨回收 2,000 億元 | PBoC November 2026 liquidity injection OR reserve requirement OR MLF operation | https://www.scmp.com/business/article/3373053/pboc-raise-reserve-requirement-ratio-foreign-exchange-deposits-2-percentage-points ／SCMP；https://asiadaily.org/news/21055/ ／Asia Daily | 2026-11-25 | 2026-11-29T09:28:00+08:00 |
| monetary.private_credit_liquidity | BCRED Q3 tender：申請 181,287,647 股、接受 90,421,325 股（按比例約 49.9%，gate proration / breach） | BCRED Blue Owl private credit redemption requests November 2026 outflows | https://www.sec.gov/Archives/edgar/data/1803498/000180349826000059/bcred-20261103.htm ／SEC EDGAR | 2026-11-03 | 2026-11-29T09:24:00+08:00 |
| monetary.private_credit_liquidity | Blue Owl Credit Income Corp. 贖回申請 16.8%、按比例接受 29.8%；Blue Owl Technology Income Corp. 申請 39% | BCRED Blue Owl private credit redemption requests November 2026 outflows | https://www.msn.com/en-us/money/other/blue-owl-records-47-billion-in-redemption-requests-as-private-credit-pressure-lingers/ar-AA275o5X ／MSN | 2026-11-06 | 2026-11-29T09:24:00+08:00 |
| ai.hyperscaler_capex | Microsoft 曆年 2026 capex 約 $175bn → 約 $170bn（下修）；Alphabet 維持 $195–205bn、2027 顯著增加；Amazon 2027 明顯更多；Meta 未給 2027 展望 | hyperscaler capex guidance 2027 Microsoft Alphabet Amazon Meta November 2026 cut OR raise | https://www.yieldtheory.app/research/hyperscaler-capex-2027-forecast ／Yield Theory；https://gpusmith.com/articles/en/hyperscaler-ai-capex-2026 ／GPUsmith | 2026-10-29 | 2026-11-29T09:24:00+08:00 |
| ai.hyperscaler_capex | Alphabet Q3（2026-10-28）維持 2026 capex $195–205bn，2027 將顯著增加 | Alphabet Q3 2026 free cash flow capex Amazon free cash flow trailing twelve months Meta capex exceeds cash flow | https://beancount.io/blog/2026/11/07/alphabet-fy2026-q3-earnings-analysis ／Beancount | 2026-10-28 | 2026-11-29T09:30:00+08:00 |
| ai.token_growth | Alphabet 第一方模型 API 每分鐘處理近 320 億 tokens，年增逾 4 倍（Q3 財報） | Google tokens processed per month 2026 quadrillion OR OpenRouter token volume growth Q4 2026 | https://fourweekmba.com/ai-googles-api-nears-46-trillion-tokens-a-day-up-over-4x/ ／FourWeekMBA | 2026-10-28 | 2026-11-29T09:30:00+08:00 |
| ai.openai_anthropic_revenue | OpenAI 年化營收約 $50bn，目標 2026 年底 $70bn 以上 | OpenAI annualized revenue November 2026 | https://www.bloomberg.com/news/articles/2026-10-08/openai-s-annualized-revenue-nears-50-billion-ft-says ／Bloomberg | 2026-10-08 | 2026-11-29T09:24:00+08:00 |
| ai.customer_concentration_rpo | Oracle RPO 約 $664bn，其中至少約 $300bn 可能來自 OpenAI；CoreWeave 與 OpenAI 合約最高 $22.4bn（backlog 約 $132.5bn 的約六分之一）；OpenAI 年化營收約 $50bn 遠低於兩家合計承諾 | Oracle RPO OpenAI concentration CoreWeave backlog OpenAI commitments November 2026 | https://www.tikr.com/blog/oracles-backlog-is-about-half-openai-which-could-only-scrape-together-11bn ／TIKR；https://fool.com/investing/2026/11/16/larry-ellison-has-lost-145-billion-in-net-worth-ov ／The Motley Fool | 2026-11-16 | 2026-11-29T09:30:00+08:00 |
| ai.compute_supply_demand | H100 典型隨需租金 11 月平均約 $3.51／小時（較 10 月 $3.30 +6.3%），B200 約 $8.36／小時、11 月月增 10.9% | GPU rental prices H100 B200 utilization November 2026 DRAM HBM contract prices TrendForce | https://gpurentalprices.com/gpu-price-index/2026-11 ／GPU Rental Price Index | 2026-11-27 | 2026-11-29T09:24:00+08:00 |
| ai.hyperscaler_financing_mix | [quarterly_state] Alphabet Q3 營運現金流約 $42.3bn、capex $51.4bn、FCF 約 -$9.1bn（連續第二季為負），TTM FCF 約 $19.7bn | Alphabet Q3 2026 free cash flow capex Amazon free cash flow trailing twelve months Meta capex exceeds cash flow | https://fourweekmba.com/ai-google-cloud-revenue-doubles-to-30-7b-as-capex-hits-51-4b/ ／FourWeekMBA；https://www.money365.market/articles/alphabet-q3-2026-earnings-analysis ／Money365 | 2026-09-30 | 2026-11-29T09:30:00+08:00 |
| ai.hyperscaler_financing_mix | [quarterly_state] Bank of England 11 月 FSR：2026 年 hyperscaler 發債預計逾 $305bn，約占全球投資級發行 8%；Fitch 估 2027 年再增約 $280bn | hyperscaler bond sale late November 2026 Meta OR Alphabet OR Amazon OR Oracle OR Microsoft billion debt offering | https://pasqualepillitteri.it/en/news/37050/bank-of-england-ai-hyperscaler-exposure-4-trillion ／Pasquale Pillitteri | 2026-11-26 | 2026-11-29T09:24:00+08:00 |
| ai.hyperscaler_financing_mix | [event_scan] Amazon 揭露最高約 $80bn 貸款額度、Microsoft $25bn 公司債（預計 2026-11-04 交割）、Oracle 2026-11-02 定價 $10bn 票據並另發 $10bn 普通股 | hyperscaler bond sale late November 2026 Meta OR Alphabet OR Amazon OR Oracle OR Microsoft billion debt offering | https://www.datacenterdynamics.com/en/news/big-four-hyperscalers-raising-more-that-131-billion-in-debt-and-equity-for-ai-buildout/ ／DCD | 2026-11-03 | 2026-11-29T09:24:00+08:00 |
| ai.revenue_capex_gap | 分子：OpenAI 年化營收約 $50bn（Bloomberg 2026-10-08；Anthropic 本次未取得當期 run-rate、hyperscaler 自身 AI run-rate 未取得，皆不納入）；分母：top-4 2026 capex 指引合計約 $732.5bn（分母：top-4，Oracle 本次未取得當期指引不納入）；缺口約 1:15，2027 年共識分母約 $934.5bn、缺口擴大 | hyperscaler capex guidance 2027 Microsoft Alphabet Amazon Meta November 2026 cut OR raise; OpenAI annualized revenue November 2026 | https://www.yieldtheory.app/research/hyperscaler-capex-2027-forecast ／Yield Theory；Bloomberg（OpenAI run-rate） | 2026-10-29 | 2026-11-29T09:30:00+08:00 |
| ai.capital_cycle | [quarterly_state] 供給側：top-4 capex 2026 年指引約 $732.5bn → 2027 年共識約 $934.5bn（年增約 28%）；需求側：Alphabet API tokens 年增逾 4 倍、Google Cloud 營收約 $30.7bn 約倍增——需求增速高於供給增速 | hyperscaler capex guidance 2027 Microsoft Alphabet Amazon Meta November 2026 cut OR raise | https://www.yieldtheory.app/research/hyperscaler-capex-2027-forecast ／Yield Theory；https://fourweekmba.com/ai-google-cloud-revenue-doubles-to-30-7b-as-capex-hits-51-4b/ ／FourWeekMBA | 2026-10-29 | 2026-11-29T09:30:00+08:00 |
| ai.capital_cycle | [event_scan] Datasection（東京上市 AI 資料中心仲介）因大型追加訂單流失與海外租約結束，營收指引下修 89% | data center lease cancellations OR project delays November 2026 AI neocloud capacity glut | https://explainx.ai/blog/datasection-japan-neocloud-89-revenue-cut-chip-export-controls-november-2026 ／ExplainX | 2026-11-16 | 2026-11-29T09:28:00+08:00 |
| ai.capital_cycle | [event_scan] 晶片出口管制使數十億美元資料中心交易停滯（銀行放棄或重評多筆 neocloud 貸款） | data center financing private credit deal November 23 2026 neocloud loan | https://www.swissinfo.ch/eng/billions-in-data-center-deals-grind-to-halt-after-chip-curbs/92440076 ／swissinfo（Bloomberg） | 2026-11-25 | 2026-11-29T09:24:00+08:00 |
| speculation.ai_rename_spac | 0 件：7 日窗（2026-11-22 → 11-29）內無 +AI 改名或 AI SPAC 合併宣布（SpaceXSI 改名早於窗口；本週無 SPAC 定價） | company rebrands AI name change ticker OR SPAC merger AI announced November 23-27 2026; US IPO weekly recap Renaissance Capital week of November 23 2026 | Washington Times、Tech Insider、Renaissance Capital、Panabee、StockTitan | — | 2026-11-29T09:26:00+08:00 |
| speculation.ipo_heat | 感恩節週無 IPO 定價、六檔小型 IPO 首次申報；Renaissance IPO Index 年初至今 -6.8% 對 S&P 500 +5.8%；Anthropic 本週首度跌破 IPO 價 | US IPO weekly recap Renaissance Capital week of November 23 2026 | https://www.renaissancecapital.com/IPO-Center/News/122891/us-ipo-weekly-recap-anthropic-delivers-volatile-trading-in-the-quiet ／Renaissance Capital | 2026-11-27 | 2026-11-29T09:26:00+08:00 |
| speculation.microcap_moonshots | 0 件：7 日窗內無符合「<$1B、單日 ≥100%、新聞稿疊 2＋熱門主題且季營收 ≤$5M」者（QSPC 2026-11-24 上市首日下跌；QUBT 2026-11-20 +50% 在窗口外且為單一主題） | small cap stock soars 200% quantum AI space announcement November 24 2026 OR November 25 2026 | The Globe and Mail、StockTitan、Yahoo Finance、FinExus | — | 2026-11-29T09:26:00+08:00 |
| speculation.upcoming_ai_ipos | Anthropic（ANT）2026-11-19 上市，募資 $81.3bn、市值約 $1.4T，感恩節週首度跌破發行價；OpenAI 上市時程未定 | US IPO weekly recap Renaissance Capital week of November 23 2026 | https://www.renaissancecapital.com/IPO-Center/News/122891/us-ipo-weekly-recap-anthropic-delivers-volatile-trading-in-the-quiet ／Renaissance Capital | 2026-11-27 | 2026-11-29T09:26:00+08:00 |
| speculation.insider_form4 | 0 件：14 日窗內未取得同時具 SEC EDGAR filing URL、申報日、交易日與金額的 AI 領導股內部人賣出（Palantir 高層 11/20、11/23 賣出僅見二手報導，未取得 EDGAR 原件，不採用） | Form 4 insider sale November 2026 Nvidia OR Oracle OR Palantir OR Broadcom executive sold shares SEC filing | SEC EDGAR、MarketScreener、InsiderBuying、Defense World、Crypto Briefing | — | 2026-11-29T09:26:00+08:00 |
| speculation.equity_put_call | Cboe equity put/call 0.55（日資料；total 0.94、index 1.21） | Cboe equity put/call ratio November 2026 late week | https://www.thetrading.tools/put-call-ratio ／The Trading Tools（Cboe 轉載） | 2026-11-23 | 2026-11-29T09:26:00+08:00 |
| structural.leveraged_etf_aum | TQQQ 規模約 €25.3bn（2026-11-24）；截至 2026-11-10 當週 SOXL 淨流入 $1.9bn、TQQQ $1.4bn、NVDL $363M | TQQQ net assets billion November 2026; leveraged ETF flows assets TQQQ SOXL NVDL November 2026 | https://www.trackinsight.com/en/fund/TQQQ ／Trackinsight；https://finance.yahoo.com/markets/stocks/articles/soxl-tqqq-attract-record-inflows-055403876.html ／Yahoo Finance | 2026-11-24 | 2026-11-29T09:32:00+08:00 |
| structural.us_single_stock_etf | Leverage Shares、T-REX（CLAU）、GraniteShares（AIL／ANS）、Direxion（ANTO）等 7 檔 Anthropic 單一個股 2 倍多／空 ETF 於 2026-11-23 起掛牌 | single-stock leveraged ETF launch November 2026 2x Anthropic OR CoreWeave OR new ETF filing effective | https://cryptobriefing.com/leverage-shares-anthropic-2x-etfs-launch/ ／Crypto Briefing；https://www.benzinga.com/etfs/new-etfs/26/11/63557527/wall-street-goes-2x-on-anthropic-as-7-leveraged-etfs-follow-ipo ／Benzinga | 2026-11-23 | 2026-11-29T09:28:00+08:00 |
| structural.zero_dte | SPX 0DTE（2026-10 月資料）月度 ADV 360 萬口創紀錄；Cboe 自營指數選擇權 ADV 690 萬口創紀錄 | Cboe 0DTE SPX volume November 2026 record OR share | https://www.stocktitan.net/news/CBOE/cboe-global-markets-reports-trading-volume-for-october-8t05ivrohy7v.html ／Cboe via StockTitan | 2026-10-31 | 2026-11-29T09:28:00+08:00 |
| structural.options_volume | OCC（2026-10 月資料）：總選擇權約 16.2 億口（年減 3.3%）；年初至今日均 7,090 萬口（年增 18%） | OCC October 2026 monthly volume report options contracts | https://www.theocc.com/company-information/newsroom ／OCC Newsroom（2026-11-03 October 2026 Monthly Volume Report） | 2026-11-03 | 2026-11-29T09:28:00+08:00 |
| structural.cross_asset_derivatives | VIX 23.81 對 VIX3M 23.82（近乎持平、contango 邊緣），VIX6M 25.02 | VIX term structure VIX3M contango November 27 2026 | https://www.optionsanalysissuite.com/market/vix-term-structure ／Options Analysis Suite；https://www.thetrading.tools/vix-term-structure ／The Trading Tools | 2026-11-27 | 2026-11-29T09:22:00+08:00 |
| structural.margin_debt_crosscheck | FINRA margin debt（2026-10 月資料）1,448,360 百萬美元；margin debt／市值比未取得 | FINRA margin debt October 2026 debit balances | https://www.gurufocus.com/economic_indicators/4264/finra-investor-margin-debt ／GuruFocus | 2026-10-31 | 2026-11-29T09:28:00+08:00 |
| structural.ai_infrastructure_debt | CoreWeave 10-Q：2026-09-30 總債務約 $47.5bn，三項額度未動用約 $5.7bn | CoreWeave total debt third quarter 2026 10-Q billion | https://www.sec.gov/Archives/edgar/data/0001769628/000176962826000465/crwv-20260930.htm ／SEC EDGAR | 2026-11-10 | 2026-11-29T09:32:00+08:00 |
| structural.ai_infrastructure_debt | CoreWeave：Morgan Stanley／MUFG 準備銷售 $4.5bn 以 Meta 合約 GPU 擔保的貸款，初步定價 7–7.5%，所得不用於無擔保債 | CoreWeave news November 2026 loan bonds rebound late November | https://247wallst.com/investing/2026/11/26/coreweave-is-down-11-in-a-week-as-default-fears-mount-can-a-4-5-billion-meta-backed-loan-get-crwv-stock-back-to-50/ ／24/7 Wall St.（引 Bloomberg） | 2026-11-25 | 2026-11-29T09:18:00+08:00 |
| structural.ai_infrastructure_debt | 銀行因晶片出口管制放棄 Digital Halo $372M 全額包銷貸款、重評 Aolani $480M 貸款，私募信貸婉拒 GMI Cloud $300M，Bridge Data Centres $6.6bn 貸款額外盡職調查 | data center financing private credit deal November 23 2026 neocloud loan | https://www.swissinfo.ch/eng/billions-in-data-center-deals-grind-to-halt-after-chip-curbs/92440076 ／swissinfo（Bloomberg） | 2026-11-25 | 2026-11-29T09:24:00+08:00 |
| structural.treasury_basis_trade | move_index fallback：MOVE 106.3（前值 96.0）；cftc_lev_funds 與 ofr_repo 未取得窗口內數值 | MOVE index bond volatility late November 2026 | https://www.thetrading.tools/move-index ／The Trading Tools | 2026-11-20 | 2026-11-29T09:22:00+08:00 |

## 本次預測存檔

```json
{
  "date": "2026-11-29",
  "iso_week": "2026-W48",
  "weekday": "Sunday",
  "timezone": "Asia/Taipei",
  "question_version": 1,
  "resolution_version": 1,
  "answer": "yes",
  "horizon_end": "2027-05-30",
  "prior_date": "2026-11-22",
  "prior_answer": "yes",
  "flip_evidence": [],
  "yes_basis": [
    {
      "source_id": "valuation.ndx_drawdown",
      "claim": "NASDAQ-100 2026-11-20 收盤已較 52 週高點低 19.84%，反彈後仍距高點回撤 14.41%，再跌約 12.38% 即達 R1 門檻。"
    },
    {
      "source_id": "monetary.fedwatch",
      "claim": "12/08–09 FOMC 升息定價約 97–100%，Fed 在股市修正中收緊而非緩衝，修正缺乏政策下檔支撐。"
    },
    {
      "source_id": "valuation.ai_credit_schism",
      "claim": "CoreWeave（總債務約 $47.5bn）無擔保債 2026-11-24 創發行以來新低、殖利率約 18%，neocloud 信用已處困境定價，R3 與 R1 互相強化。"
    }
  ],
  "r1_drawdown_pct": 14.41,
  "resolution": null
}
```

本報告為條件式判斷，非投資建議或擇時訊號。
