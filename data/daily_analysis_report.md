# 盤後選股分析

> 報告狀態：**完成**｜產生時間：2026-12-18 14:22:41（Asia/Taipei）

## 1. 今日結論

**今日無可直接買進標的。**
Raw候選 27 檔；舊路徑退役觀察 0 檔；新假設v2.1預先登記觀察 0 檔。
Full Validation已由使用者暫緩，不會自動執行，也不會耗用七年驗證的Actions額度。
Swing Buy 20D：3 檔合格；依 Extension Momentum 作第二層排序，v4.0 Gate 不變。
Swing Buy 20D：候選池 3；正式 Buy Now 0。正式名單以現價 Forward Entry Edge 為準。
Deep Recovery v2：10 檔評估候選；v1 strict 同日對照 1 檔；均不是BuyNow。

## 2. 資料日期、版本、工具讀取結果、P0安全與歷史來源稽核

- 報告版本：`daily_after_market_report_v6_deep_recovery_transition_v2`
- 產生時間：2026-12-18 14:22:41（Asia/Taipei）
- latest_indicators：2026-12-18 14:22:17
- gate_diagnostics：2026-12-18 14:22:33
- 資料為今日：是
- 策略與引擎版本相容：是
- Diagnostic版本：`gate_diagnostics_v21_swing_buy_20d`
- 舊路徑Manifest來源稽核：是
- P0安全：是；歷史洩漏=0；每日洩漏=0
- GitHub Actions本機檔案讀取：
  - `data/latest_indicators.json`：成功
  - `data/gate_diagnostics.json`：成功
  - `data/failed_breakout_watchlist.json`：成功
  - `data/performance_summary.json`：成功
  - `data/historical_event_trade_v14_manifest.json`：成功
  - `data/new_entry_hypothesis_v21_smoke_manifest.json`：成功
  - `data/new_entry_hypothesis_v21_full_manifest.json`：略過／不存在（file_not_found）
  - `data/new_entry_hypothesis_v21_full_summary.json`：略過／不存在（file_not_found）
  - `data/swing_performance_summary.json`：成功
  - `data/deep_recovery_3m_candidates.json`：成功
  - `data/deep_recovery_transition_v2_candidates.json`：成功

## 3. 正式Direct Buy結果

**今日無可直接買進標的。**
判定依據：`direct_buy_signal=true`且`direct_buy_blocker=false`的候選為0。

## 3A. Swing Buy 20D（Forward Entry Edge / 現價獲利優先）

核心目標：找『以今天現價買進，未來5～20交易日仍有足夠獲利空間』，不是找最近漲最強的股票。
- v4.0 qualified 只作候選池；Direct Buy真值與v4.0 Gate不變。
- Extension Momentum 降為 15% 輔助；最終正式 Swing 買進名單只接受 `swing_forward_entry_decision=BuyNow`。
- 今日候選池：3；Buy Now：0；Wait Pullback：2；Reject：1。
**今日 Buy Now = 0 檔。寧可沒有標的，也不把已過度延伸的強勢股當成現在可追價。**
**Wait Pullback（股票可強，但現價不是好買點；不列正式買進）**
- 3260 威剛｜**Wait Pullback**：現價進場優勢 39.41；剩餘空間 10.0%；Forward RR 1.43；Pullback參考 280.25；原因：current_price_far_above_pullback_reference、entry_quality_below_7、extension_from_sma20_above_12pct、five_day_runup_above_12pct。
- 3529 力旺｜**Wait Pullback**：現價進場優勢 37.57；剩餘空間 10.0%；Forward RR 1.43；Pullback參考 2845.00；原因：current_price_far_above_pullback_reference、entry_quality_below_7、extension_from_sma20_above_12pct、five_day_runup_above_12pct。
- Forward Entry policy：`swing_forward_entry_edge_v1`。
- 驗證狀態：not_evaluable_until_completed_buy_now_30；以每次 BuyNow 當日現價固定為D0，驗證T+20報酬、MFE、勝率與先停損率。

## 3B. Deep Recovery 3M（Historical Drawdown → Recovery Transition v2）

本池與 Direct Buy、Swing v4.0、Forward Entry 完全獨立；不改寫任何既有 Gate 或買進真值。
- v2 核心：近63交易日內先辨識 peak→後續 trough 的最大事件回撤；事件回撤至少30%，再評估目前是否由低點開始復甦。
- v2 不再要求『目前價格仍低於63D高點30%』；因此真正回升到 -29%、-25% 等位置的股票不會只因復甦本身而被淘汰。
- 仍維持 WeakUp 以上、Extension ≥55、Candidate Score ≥60；沒有降低分數或趨勢門檻。
- 一旦完全收復事件高點，視為 recovery transition 已完成，不再列入本池。
- 今日 v2 評估候選：10 檔；v1 strict 同日對照：1 檔。
- **5269 祥碩｜Deep Recovery v2**：現價 1210.00；事件高點 1545.00（2026-10-14）；事件低點 1025.00（2026-12-11）；事件最大回撤 -33.7%；目前距事件高點 -21.7%；自低點回升 +18.0%；復甦進度 35.6%；Recovery ModerateUp；延伸動能 88.0／Strong；候選分 89.40／RecoveryLeading；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3260 威剛｜Deep Recovery v2**：現價 318.00；事件高點 396.50（2026-09-18）；事件低點 235.50（2026-11-20）；事件最大回撤 -40.6%；目前距事件高點 -19.8%；自低點回升 +35.0%；復甦進度 51.2%；Recovery ModerateUp；延伸動能 87.0／Strong；候選分 81.10／RecoveryLeading；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2345 智邦｜Deep Recovery v2**：現價 1840.00；事件高點 2130.00（2026-10-12）；事件低點 1230.00（2026-11-20）；事件最大回撤 -42.3%；目前距事件高點 -13.6%；自低點回升 +49.6%；復甦進度 67.8%；Recovery ModerateUp；延伸動能 84.0／Strong；候選分 80.20／RecoveryLeading；題材 `network_optical/networking`；基本面/消息面：待ChatGPT排程即時健康審核。
- **8050 廣積｜Deep Recovery v2**：現價 64.90；事件高點 67.10（2026-10-14）；事件低點 46.15（2026-11-20）；事件最大回撤 -31.2%；目前距事件高點 -3.3%；自低點回升 +40.6%；復甦進度 89.5%；Recovery ModerateUp；延伸動能 89.0／Strong；候選分 79.70／RecoveryReady；題材 `computer_peripheral`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3443 創意｜Deep Recovery v2**：現價 6760.00；事件高點 8610.00（2026-11-13）；事件低點 5070.00（2026-11-25）；事件最大回撤 -41.1%；目前距事件高點 -21.5%；自低點回升 +33.3%；復甦進度 47.7%；Recovery ModerateUp；延伸動能 76.0／Strong；候選分 77.80／RecoveryReady；題材 `semiconductor/asic`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3035 智原｜Deep Recovery v2**：現價 193.00；事件高點 231.50（2026-10-29）；事件低點 156.00（2026-11-20）；事件最大回撤 -32.6%；目前距事件高點 -16.6%；自低點回升 +23.7%；復甦進度 49.0%；Recovery ModerateUp；延伸動能 80.0／Strong；候選分 77.00／RecoveryReady；題材 `semiconductor/asic`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3552 同致｜Deep Recovery v2**：現價 32.20；事件高點 45.80（2026-10-02）；事件低點 25.90（2026-11-20）；事件最大回撤 -43.4%；目前距事件高點 -29.7%；自低點回升 +24.3%；復甦進度 31.7%；Recovery WeakUp；延伸動能 81.0／Strong；候選分 72.80／RecoveryReady；題材 `electronic`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3105 穩懋｜Deep Recovery v2**：現價 586.00；事件高點 615.00（2026-10-05）；事件低點 381.00（2026-11-20）；事件最大回撤 -38.0%；目前距事件高點 -4.7%；自低點回升 +53.8%；復甦進度 87.6%；Recovery ModerateUp；延伸動能 77.0／Strong；候選分 72.10／RecoveryReady；題材 `semiconductor/rf`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2347 聯強｜Deep Recovery v2**：現價 73.90；事件高點 103.00（2026-10-16）；事件低點 69.50（2026-11-20）；事件最大回撤 -32.5%；目前距事件高點 -28.3%；自低點回升 +6.3%；復甦進度 13.1%；Recovery WeakUp；延伸動能 64.0／Moderate；候選分 65.70／RecoveryEmerging；題材 `computer_peripheral`；基本面/消息面：待ChatGPT排程即時健康審核。
- **6669 緯穎｜Deep Recovery v2**：現價 1600.00；事件高點 2290.00（2026-10-06）；事件低點 1325.00（2026-11-20）；事件最大回撤 -42.1%；目前距事件高點 -30.1%；自低點回升 +20.8%；復甦進度 28.5%；Recovery WeakUp；延伸動能 65.0／Moderate；候選分 65.00／RecoveryEmerging；題材 `computer_peripheral/ai_server`；基本面/消息面：待ChatGPT排程即時健康審核。
**Near Miss / 第一失敗 Gate：**
- 3044 健鼎｜第一失敗 Gate=`candidate_score_below_60`；事件回撤 -33.3%；目前距事件高點 -13.1%；自低點回升 +30.2%；Trend=ModerateUp；Extension=66.0；Score=59.8。
- 6274 台燿｜第一失敗 Gate=`weakup_gate_not_met`；事件回撤 -68.9%；目前距事件高點 -67.6%；自低點回升 +4.2%；Trend=NotUp；Extension=未載明；Score=未載明。
- 3532 台勝科｜第一失敗 Gate=`weakup_gate_not_met`；事件回撤 -68.1%；目前距事件高點 -63.4%；自低點回升 +15.0%；Trend=NotUp；Extension=未載明；Score=未載明。
- 8046 南電｜第一失敗 Gate=`weakup_gate_not_met`；事件回撤 -67.9%；目前距事件高點 -66.4%；自低點回升 +4.4%；Trend=NotUp；Extension=未載明；Score=未載明。
- 3189 景碩｜第一失敗 Gate=`weakup_gate_not_met`；事件回撤 -64.6%；目前距事件高點 -62.6%；自低點回升 +5.7%；Trend=NotUp；Extension=未載明；Score=未載明。
- 基本面 Healthy/Caution/Risk 與 News Risk Low/Medium/High 不在 scanner 杜撰，交由 ChatGPT 排程依當日官方/可靠來源即時補充。

## 4. 舊Confirmed Breakout退役觀察

今日沒有可辨識的舊Confirmed Breakout技術通過觀察。
歷史治理：事件數 529；穩定情境 0；狀態 `retire_or_redesign_current_entry_hypothesis`。

## 5. 舊Tradeable Second Leg退役觀察

今日沒有可辨識的舊Tradeable Second Leg技術通過觀察。
歷史治理：事件數 146；穩定情境 0；狀態 `retire_or_redesign_current_entry_hypothesis`。

## 6. 新假設v2.1研究觀察

- 新假設版本：`entry_hypotheses_v2.1_preregistered`
- 新假設Guard：`未載明`
- 今日新假設候選數：0
- **Breakout Retest Acceptance：**
  - 今日無retest預先登記研究觀察。
- **Post-Breakout Compression Expansion：**
  - 今日無compression預先登記研究觀察。
上述候選全部`new_hypothesis_production_eligible=false`，只能累積前瞻資料，**不可買**。

## 7. Gate與主要失敗原因

- Universe：125
- Volume通過：99
- PA成功：99
- Raw候選：27
- 正式Direct Buy：0
- 研究退役觀察：0
- 新假設候選：0
- 主要排除原因：
  - Tradeable Second Leg path 未通過：做多方向一致：22檔
  - Tradeable Second Leg path 未通過：型態與分數品質：22檔
  - Tradeable Second Leg path 未通過：進場確認：22檔
  - Tradeable Second Leg path 未通過：合法突破情境：22檔
  - Tradeable Second Leg path 未通過：突破跟隨：22檔
  - Tradeable Second Leg path 未通過：對手方被困：22檔
  - Tradeable Second Leg path 未通過：True Breakout 品質：22檔
  - Tradeable Second Leg path 未通過：可交易第二段：22檔
- Candidate Stage：
  - setup_observation：27

## 8. True Breakout／Follow-through／停損與no-add風險

- True Breakout：
  - Low：97
  - Unknown：22
  - Medium：3
  - High：3
- Follow-through：
  - Poor：92
  - Unknown：22
  - None：5
  - StrongImmediate：3
  - DelayedStrong：3
- Second Leg Trap：
  - True：26
  - False：1
- Stop Execution Blocker：
  - False：103
  - Unknown：22
- 候選資料中的no-add guardrail：46檔；停損執行阻擋：0檔。
- no-add=true時，任何pullback zone只可作`observation_only`，不得作買點或加碼點。
- **3045 台灣大｜不可買**：階段 `setup_observation`；類型 `tradeable_second_leg`；分數 未載明；RR 6.00；目標 未載明；原因：Tradeable Second Leg path 未通過：做多方向一致 | Tradeable Second Leg path 未通過：型態與分數品質 | Tradeable Second Leg path 未通過：進場確認 | Tradeable Second Leg path 未通過：目標報酬至少 10% | Tradeable Second Leg path 未通過：合法突破情境 | Tradeable Second Leg path 未通過：突破跟隨 | Tradeable Second Leg path 未通過：對手方被困 | Tradeable Second Leg path 未通過：True Breakout 品質 | Tradeable Second Leg path 未通過：可交易第二段
- **1476 儒鴻｜不可買**：階段 `setup_observation`；類型 `tradeable_second_leg`；分數 未載明；RR 9.76；目標 未載明；原因：Tradeable Second Leg path 未通過：做多方向一致 | Tradeable Second Leg path 未通過：型態與分數品質 | Tradeable Second Leg path 未通過：進場確認 | Tradeable Second Leg path 未通過：目標報酬至少 10% | Tradeable Second Leg path 未通過：合法突破情境 | Tradeable Second Leg path 未通過：突破跟隨 | Tradeable Second Leg path 未通過：對手方被困 | Tradeable Second Leg path 未通過：True Breakout 品質 | Tradeable Second Leg path 未通過：可交易第二段
- **2880 華南金｜不可買**：階段 `setup_observation`；類型 `confirmed_breakout`；分數 未載明；RR 1.85；目標 未載明；原因：Confirmed Breakout path 未通過：做多方向一致 | Confirmed Breakout path 未通過：型態與分數品質 | Confirmed Breakout path 未通過：進場確認 | Confirmed Breakout path 未通過：目標報酬至少 10% | Confirmed Breakout path 未通過：突破進場許可
- **2395 研華｜不可買**：階段 `setup_observation`；類型 `tradeable_second_leg`；分數 未載明；RR 1.11；目標 未載明；原因：Tradeable Second Leg path 未通過：做多方向一致 | Tradeable Second Leg path 未通過：型態與分數品質 | Tradeable Second Leg path 未通過：進場確認 | Tradeable Second Leg path 未通過：目標報酬至少 10% | Tradeable Second Leg path 未通過：風險報酬比至少 1.5 | Tradeable Second Leg path 未通過：合法突破情境 | Tradeable Second Leg path 未通過：突破跟隨 | Tradeable Second Leg path 未通過：對手方被困 | Tradeable Second Leg path 未通過：True Breakout 品質 | Tradeable Second Leg path 未通過：可交易第二段
- **6472 保瑞｜不可買**：階段 `setup_observation`；類型 `tradeable_second_leg`；分數 未載明；RR 1.85；目標 未載明；原因：Tradeable Second Leg path 未通過：做多方向一致 | Tradeable Second Leg path 未通過：型態與分數品質 | Tradeable Second Leg path 未通過：進場確認 | Tradeable Second Leg path 未通過：目標報酬至少 10% | Tradeable Second Leg path 未通過：合法突破情境 | Tradeable Second Leg path 未通過：突破跟隨 | Tradeable Second Leg path 未通過：對手方被困 | Tradeable Second Leg path 未通過：True Breakout 品質 | Tradeable Second Leg path 未通過：可交易第二段

## 9. 最值得追蹤1～3檔

- **3045 台灣大｜不可買**：階段 `setup_observation`；類型 `tradeable_second_leg`；分數 未載明；RR 6.00；目標 未載明；原因：Tradeable Second Leg path 未通過：做多方向一致 | Tradeable Second Leg path 未通過：型態與分數品質 | Tradeable Second Leg path 未通過：進場確認 | Tradeable Second Leg path 未通過：目標報酬至少 10% | Tradeable Second Leg path 未通過：合法突破情境 | Tradeable Second Leg path 未通過：突破跟隨 | Tradeable Second Leg path 未通過：對手方被困 | Tradeable Second Leg path 未通過：True Breakout 品質 | Tradeable Second Leg path 未通過：可交易第二段
- **1476 儒鴻｜不可買**：階段 `setup_observation`；類型 `tradeable_second_leg`；分數 未載明；RR 9.76；目標 未載明；原因：Tradeable Second Leg path 未通過：做多方向一致 | Tradeable Second Leg path 未通過：型態與分數品質 | Tradeable Second Leg path 未通過：進場確認 | Tradeable Second Leg path 未通過：目標報酬至少 10% | Tradeable Second Leg path 未通過：合法突破情境 | Tradeable Second Leg path 未通過：突破跟隨 | Tradeable Second Leg path 未通過：對手方被困 | Tradeable Second Leg path 未通過：True Breakout 品質 | Tradeable Second Leg path 未通過：可交易第二段
- **2880 華南金｜不可買**：階段 `setup_observation`；類型 `confirmed_breakout`；分數 未載明；RR 1.85；目標 未載明；原因：Confirmed Breakout path 未通過：做多方向一致 | Confirmed Breakout path 未通過：型態與分數品質 | Confirmed Breakout path 未通過：進場確認 | Confirmed Breakout path 未通過：目標報酬至少 10% | Confirmed Breakout path 未通過：突破進場許可
本節全部是觀察資料，逐檔均為**不可買**，不得替代正式Direct Buy。

## 10. Performance Summary、Smoke限制與Full Validation狀態

- Performance完成樣本：1399；正式Direct Buy完成樣本：0。
- 被拒絕候選整體勝率：42.03%；T+5平均報酬：-0.72%；MFE：4.93%；MAE：-5.71%。
- 上述績效主要來自被拒絕候選，不代表正式Direct Buy或新假設有效。
- Smoke：事件數 3；正式買進洩漏 0。Smoke只證明程式與候選生成正常。
- Full Validation狀態：已由使用者暫緩。
- Full Validation包含8月均不執行；不得自動啟動七年驗證或以Smoke調整v2.1門檻。

## 11. P0／P1／P2

- **P0：**維持所有舊路徑與新假設的正式硬阻擋；正式買進洩漏必須為0。
- **P1：**只累積v2.1每日前瞻研究資料，固定現有門檻，不因少量樣本調整。
- **P2：**七年Full Validation保持暫緩，不自動建議、不自動排程；只有使用者明確重新授權才可啟用。

---
本報告由GitHub Actions依JSON規則自動產生，不使用LLM，不改變任何交易訊號。
