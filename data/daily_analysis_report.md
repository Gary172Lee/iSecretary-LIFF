# 盤後選股分析

> 報告狀態：**完成**｜產生時間：2026-12-22 14:23:58（Asia/Taipei）

## 1. 今日結論

**今日無可直接買進標的。**
Raw候選 32 檔；舊路徑退役觀察 0 檔；新假設v2.1預先登記觀察 0 檔。
Full Validation已由使用者暫緩，不會自動執行，也不會耗用七年驗證的Actions額度。
Swing Buy 20D：4 檔合格；依 Extension Momentum 作第二層排序，v4.0 Gate 不變。
Swing Buy 20D：候選池 4；正式 Buy Now 0。正式名單以現價 Forward Entry Edge 為準。
Deep Recovery v2：22 檔評估候選；v1 strict 同日對照 10 檔；均不是BuyNow。

## 2. 資料日期、版本、工具讀取結果、P0安全與歷史來源稽核

- 報告版本：`daily_after_market_report_v6_deep_recovery_transition_v2`
- 產生時間：2026-12-22 14:23:58（Asia/Taipei）
- latest_indicators：2026-12-22 14:23:33
- gate_diagnostics：2026-12-22 14:23:50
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
- 今日候選池：4；Buy Now：0；Wait Pullback：2；Reject：2。
**今日 Buy Now = 0 檔。寧可沒有標的，也不把已過度延伸的強勢股當成現在可追價。**
**Wait Pullback（股票可強，但現價不是好買點；不列正式買進）**
- 6121 新普｜**Wait Pullback**：現價進場優勢 50.14；剩餘空間 10.0%；Forward RR 1.43；Pullback參考 288.75；原因：entry_quality_below_7、five_day_runup_above_12pct、forward_entry_edge_score_below_80、forward_rr_below_1_8。
- 1519 華城｜**Wait Pullback**：現價進場優勢 41.21；剩餘空間 10.0%；Forward RR 1.43；Pullback參考 552.00；原因：entry_quality_below_7、extension_from_sma20_above_12pct、five_day_runup_above_12pct、forward_entry_edge_score_below_80。
- Forward Entry policy：`swing_forward_entry_edge_v1`。
- 驗證狀態：not_evaluable_until_completed_buy_now_30；以每次 BuyNow 當日現價固定為D0，驗證T+20報酬、MFE、勝率與先停損率。

## 3B. Deep Recovery 3M（Historical Drawdown → Recovery Transition v2）

本池與 Direct Buy、Swing v4.0、Forward Entry 完全獨立；不改寫任何既有 Gate 或買進真值。
- v2 核心：近63交易日內先辨識 peak→後續 trough 的最大事件回撤；事件回撤至少30%，再評估目前是否由低點開始復甦。
- v2 不再要求『目前價格仍低於63D高點30%』；因此真正回升到 -29%、-25% 等位置的股票不會只因復甦本身而被淘汰。
- 仍維持 WeakUp 以上、Extension ≥55、Candidate Score ≥60；沒有降低分數或趨勢門檻。
- 一旦完全收復事件高點，視為 recovery transition 已完成，不再列入本池。
- 今日 v2 評估候選：22 檔；v1 strict 同日對照：10 檔。
- **6669 緯穎｜Deep Recovery v2**：現價 1625.00；事件高點 2290.00（2026-10-06）；事件低點 1325.00（2026-11-20）；事件最大回撤 -42.1%；目前距事件高點 -29.0%；自低點回升 +22.6%；復甦進度 31.1%；Recovery StrongUp；延伸動能 86.0／Strong；候選分 87.80／RecoveryLeading；題材 `computer_peripheral/ai_server`；基本面/消息面：待ChatGPT排程即時健康審核。
- **5269 祥碩｜Deep Recovery v2**：現價 1375.00；事件高點 1545.00（2026-10-14）；事件低點 1025.00（2026-12-11）；事件最大回撤 -33.7%；目前距事件高點 -11.0%；自低點回升 +34.1%；復甦進度 67.3%；Recovery ModerateUp；延伸動能 89.0／Strong；候選分 85.70／RecoveryLeading；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3260 威剛｜Deep Recovery v2**：現價 342.00；事件高點 389.00（2026-09-21）；事件低點 235.50（2026-11-20）；事件最大回撤 -39.5%；目前距事件高點 -12.1%；自低點回升 +45.2%；復甦進度 69.4%；Recovery ModerateUp；延伸動能 89.0／Strong；候選分 85.70／RecoveryLeading；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3035 智原｜Deep Recovery v2**：現價 199.50；事件高點 231.50（2026-10-29）；事件低點 156.00（2026-11-20）；事件最大回撤 -32.6%；目前距事件高點 -13.8%；自低點回升 +27.9%；復甦進度 57.6%；Recovery ModerateUp；延伸動能 87.0／Strong；候選分 85.10／RecoveryLeading；題材 `semiconductor/asic`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2377 微星｜Deep Recovery v2**：現價 132.00；事件高點 168.50（2026-10-28）；事件低點 114.00（2026-12-15）；事件最大回撤 -32.3%；目前距事件高點 -21.7%；自低點回升 +15.8%；復甦進度 33.0%；Recovery ModerateUp；延伸動能 77.0／Strong；候選分 81.10／RecoveryLeading；題材 `computer_peripheral`；基本面/消息面：待ChatGPT排程即時健康審核。
- **4966 譜瑞-KY｜Deep Recovery v2**：現價 404.50；事件高點 582.00（2026-09-22）；事件低點 343.50（2026-11-20）；事件最大回撤 -41.0%；目前距事件高點 -30.5%；自低點回升 +17.8%；復甦進度 25.6%；Recovery WeakUp；延伸動能 80.0／Strong；候選分 80.50／RecoveryLeading；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3443 創意｜Deep Recovery v2**：現價 6700.00；事件高點 8610.00（2026-11-13）；事件低點 5070.00（2026-11-25）；事件最大回撤 -41.1%；目前距事件高點 -22.2%；自低點回升 +32.1%；復甦進度 46.0%；Recovery ModerateUp；延伸動能 79.0／Strong；候選分 78.70／RecoveryReady；題材 `semiconductor/asic`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3552 同致｜Deep Recovery v2**：現價 30.70；事件高點 45.80（2026-10-02）；事件低點 25.90（2026-11-20）；事件最大回撤 -43.4%；目前距事件高點 -33.0%；自低點回升 +18.5%；復甦進度 24.1%；Recovery ModerateUp；延伸動能 82.0／Strong；候選分 77.60／RecoveryReady；題材 `electronic`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2301 光寶科｜Deep Recovery v2**：現價 211.00；事件高點 300.00（2026-10-07）；事件低點 175.50（2026-11-20）；事件最大回撤 -41.5%；目前距事件高點 -29.7%；自低點回升 +20.2%；復甦進度 28.5%；Recovery ModerateUp；延伸動能 71.0／Moderate；候選分 75.30／RecoveryReady；題材 `electronic/power`；基本面/消息面：待ChatGPT排程即時健康審核。
- **5425 台半｜Deep Recovery v2**：現價 69.90；事件高點 105.50（2026-10-05）；事件低點 58.60（2026-11-20）；事件最大回撤 -44.5%；目前距事件高點 -33.7%；自低點回升 +19.3%；復甦進度 24.1%；Recovery WeakUp；延伸動能 77.0／Strong；候選分 73.60／RecoveryReady；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2352 佳世達｜Deep Recovery v2**：現價 28.35；事件高點 33.80（2026-10-30）；事件低點 23.60（2026-11-20）；事件最大回撤 -30.2%；目前距事件高點 -16.1%；自低點回升 +20.1%；復甦進度 46.6%；Recovery ModerateUp；延伸動能 80.0／Strong；候選分 73.00／RecoveryReady；題材 `computer_peripheral`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3105 穩懋｜Deep Recovery v2**：現價 575.00；事件高點 615.00（2026-10-05）；事件低點 381.00（2026-11-20）；事件最大回撤 -38.0%；目前距事件高點 -6.5%；自低點回升 +50.9%；復甦進度 82.9%；Recovery WeakUp；延伸動能 77.0／Strong；候選分 72.60／RecoveryReady；題材 `semiconductor/rf`；基本面/消息面：待ChatGPT排程即時健康審核。
- **5483 中美晶｜Deep Recovery v2**：現價 147.50；事件高點 224.00（2026-10-07）；事件低點 117.00（2026-11-20）；事件最大回撤 -47.8%；目前距事件高點 -34.2%；自低點回升 +26.1%；復甦進度 28.5%；Recovery ModerateUp；延伸動能 74.0／Moderate；候選分 72.20／RecoveryReady；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
- **6147 頎邦｜Deep Recovery v2**：現價 138.00；事件高點 232.00（2026-10-14）；事件低點 116.00（2026-11-20）；事件最大回撤 -50.0%；目前距事件高點 -40.5%；自低點回升 +19.0%；復甦進度 19.0%；Recovery WeakUp；延伸動能 75.0／Strong；候選分 70.00／RecoveryReady；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
- **6488 環球晶｜Deep Recovery v2**：現價 550.00；事件高點 1215.00（2026-10-07）；事件低點 441.50（2026-11-20）；事件最大回撤 -63.7%；目前距事件高點 -54.7%；自低點回升 +24.6%；復甦進度 14.0%；Recovery WeakUp；延伸動能 67.0／Moderate；候選分 69.60／RecoveryEmerging；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2439 美律｜Deep Recovery v2**：現價 60.90；事件高點 81.70（2026-10-14）；事件低點 51.50（2026-12-15）；事件最大回撤 -37.0%；目前距事件高點 -25.5%；自低點回升 +18.3%；復甦進度 31.1%；Recovery WeakUp；延伸動能 68.0／Moderate；候選分 67.90／RecoveryEmerging；題材 `electronic`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3532 台勝科｜Deep Recovery v2**：現價 194.00；事件高點 513.00（2026-10-07）；事件低點 163.50（2026-12-15）；事件最大回撤 -68.1%；目前距事件高點 -62.2%；自低點回升 +18.7%；復甦進度 8.7%；Recovery WeakUp；延伸動能 72.0／Moderate；候選分 65.60／RecoveryEmerging；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
- **6138 茂達｜Deep Recovery v2**：現價 198.50；事件高點 287.50（2026-10-05）；事件低點 178.50（2026-12-14）；事件最大回撤 -37.9%；目前距事件高點 -31.0%；自低點回升 +11.2%；復甦進度 18.3%；Recovery WeakUp；延伸動能 66.0／Moderate；候選分 65.30／RecoveryEmerging；題材 `semiconductor/power`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2454 聯發科｜Deep Recovery v2**：現價 3730.00；事件高點 5285.00（2026-09-24）；事件低點 3350.00（2026-11-20）；事件最大回撤 -36.6%；目前距事件高點 -29.4%；自低點回升 +11.3%；復甦進度 19.6%；Recovery WeakUp；延伸動能 61.0／Moderate；候選分 64.30／RecoveryEmerging；題材 `semiconductor/asic/networking`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2347 聯強｜Deep Recovery v2**：現價 73.90；事件高點 103.00（2026-10-16）；事件低點 69.50（2026-11-20）；事件最大回撤 -32.5%；目前距事件高點 -28.3%；自低點回升 +6.3%；復甦進度 13.1%；Recovery ModerateUp；延伸動能 57.0／Moderate；候選分 64.10／RecoveryEmerging；題材 `computer_peripheral`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2376 技嘉｜Deep Recovery v2**：現價 246.00；事件高點 388.50（2026-10-05）；事件低點 204.00（2026-12-15）；事件最大回撤 -47.5%；目前距事件高點 -36.7%；自低點回升 +20.6%；復甦進度 22.8%；Recovery WeakUp；延伸動能 65.0／Moderate；候選分 62.50／RecoveryEmerging；題材 `computer_peripheral/gpu`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2324 仁寶｜Deep Recovery v2**：現價 25.80；事件高點 37.95（2026-10-28）；事件低點 23.35（2026-12-15）；事件最大回撤 -38.5%；目前距事件高點 -32.0%；自低點回升 +10.5%；復甦進度 16.8%；Recovery WeakUp；延伸動能 68.0／Moderate；候選分 61.40／RecoveryEmerging；題材 `computer_peripheral`；基本面/消息面：待ChatGPT排程即時健康審核。
**Near Miss / 第一失敗 Gate：**
- 5347 世界｜第一失敗 Gate=`candidate_score_below_60`；事件回撤 -44.5%；目前距事件高點 -38.2%；自低點回升 +11.3%；Trend=WeakUp；Extension=57.0；Score=59.1。
- 2308 台達電｜第一失敗 Gate=`candidate_score_below_60`；事件回撤 -56.1%；目前距事件高點 -48.3%；自低點回升 +17.8%；Trend=WeakUp；Extension=58.0；Score=56.9。
- 8215 明基材｜第一失敗 Gate=`extension_score_below_55`；事件回撤 -38.9%；目前距事件高點 -30.3%；自低點回升 +14.2%；Trend=WeakUp；Extension=54.0；Score=未載明。
- 3711 日月光投控｜第一失敗 Gate=`extension_score_below_55`；事件回撤 -40.0%；目前距事件高點 -30.4%；自低點回升 +16.0%；Trend=WeakUp；Extension=50.0；Score=未載明。
- 3008 大立光｜第一失敗 Gate=`extension_score_below_55`；事件回撤 -50.6%；目前距事件高點 -43.3%；自低點回升 +14.8%；Trend=WeakUp；Extension=49.0；Score=未載明。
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
- Raw候選：32
- 正式Direct Buy：0
- 研究退役觀察：0
- 新假設候選：0
- 主要排除原因：
  - Tradeable Second Leg path 未通過：做多方向一致：19檔
  - Tradeable Second Leg path 未通過：型態與分數品質：19檔
  - Tradeable Second Leg path 未通過：進場確認：19檔
  - Tradeable Second Leg path 未通過：合法突破情境：19檔
  - Tradeable Second Leg path 未通過：突破跟隨：19檔
  - Tradeable Second Leg path 未通過：對手方被困：19檔
  - Tradeable Second Leg path 未通過：True Breakout 品質：19檔
  - Tradeable Second Leg path 未通過：可交易第二段：19檔
- Candidate Stage：
  - setup_observation：30
  - bullish_setup_ready：2

## 8. True Breakout／Follow-through／停損與no-add風險

- True Breakout：
  - Low：92
  - Unknown：21
  - High：9
  - Medium：3
- Follow-through：
  - Poor：86
  - Unknown：21
  - StrongImmediate：8
  - WeakButAcceptable：6
  - None：4
- Second Leg Trap：
  - True：25
  - False：7
- Stop Execution Blocker：
  - False：104
  - Unknown：21
- 候選資料中的no-add guardrail：45檔；停損執行阻擋：0檔。
- no-add=true時，任何pullback zone只可作`observation_only`，不得作買點或加碼點。
- **2352 佳世達｜不可買**：階段 `bullish_setup_ready`；類型 `confirmed_breakout`；分數 83.12；RR 0.74；目標 12.52%；原因：P0 Shadow Mode：獨立掃描器兩條現行進場假設均已退役，待重新設計與正式驗證
- **3045 台灣大｜不可買**：階段 `setup_observation`；類型 `tradeable_second_leg`；分數 未載明；RR 2.67；目標 未載明；原因：Tradeable Second Leg path 未通過：做多方向一致 | Tradeable Second Leg path 未通過：型態與分數品質 | Tradeable Second Leg path 未通過：進場確認 | Tradeable Second Leg path 未通過：目標報酬至少 10% | Tradeable Second Leg path 未通過：合法突破情境 | Tradeable Second Leg path 未通過：突破跟隨 | Tradeable Second Leg path 未通過：對手方被困 | Tradeable Second Leg path 未通過：True Breakout 品質 | Tradeable Second Leg path 未通過：可交易第二段
- **3529 力旺｜不可買**：階段 `setup_observation`；類型 `tradeable_second_leg`；分數 未載明；RR 1.92；目標 未載明；原因：Tradeable Second Leg path 未通過：資料、流動性與滑價 | Tradeable Second Leg path 未通過：做多方向一致 | Tradeable Second Leg path 未通過：型態與分數品質 | Tradeable Second Leg path 未通過：進場確認 | Tradeable Second Leg path 未通過：目標報酬至少 10% | Tradeable Second Leg path 未通過：合法突破情境 | Tradeable Second Leg path 未通過：突破跟隨 | Tradeable Second Leg path 未通過：對手方被困 | Tradeable Second Leg path 未通過：True Breakout 品質 | Tradeable Second Leg path 未通過：可交易第二段
- **2385 群光｜不可買**：階段 `setup_observation`；類型 `tradeable_second_leg`；分數 未載明；RR 6.89；目標 未載明；原因：Tradeable Second Leg path 未通過：做多方向一致 | Tradeable Second Leg path 未通過：型態與分數品質 | Tradeable Second Leg path 未通過：進場確認 | Tradeable Second Leg path 未通過：目標報酬至少 10% | Tradeable Second Leg path 未通過：合法突破情境 | Tradeable Second Leg path 未通過：突破跟隨 | Tradeable Second Leg path 未通過：對手方被困 | Tradeable Second Leg path 未通過：True Breakout 品質 | Tradeable Second Leg path 未通過：可交易第二段
- **6472 保瑞｜不可買**：階段 `setup_observation`；類型 `tradeable_second_leg`；分數 未載明；RR 0.88；目標 未載明；原因：Tradeable Second Leg path 未通過：做多方向一致 | Tradeable Second Leg path 未通過：型態與分數品質 | Tradeable Second Leg path 未通過：進場確認 | Tradeable Second Leg path 未通過：目標報酬至少 10% | Tradeable Second Leg path 未通過：風險報酬比至少 1.5 | Tradeable Second Leg path 未通過：合法突破情境 | Tradeable Second Leg path 未通過：突破跟隨 | Tradeable Second Leg path 未通過：對手方被困 | Tradeable Second Leg path 未通過：True Breakout 品質 | Tradeable Second Leg path 未通過：可交易第二段

## 9. 最值得追蹤1～3檔

- **2352 佳世達｜不可買**：階段 `bullish_setup_ready`；類型 `confirmed_breakout`；分數 83.12；RR 0.74；目標 12.52%；原因：P0 Shadow Mode：獨立掃描器兩條現行進場假設均已退役，待重新設計與正式驗證
- **3045 台灣大｜不可買**：階段 `setup_observation`；類型 `tradeable_second_leg`；分數 未載明；RR 2.67；目標 未載明；原因：Tradeable Second Leg path 未通過：做多方向一致 | Tradeable Second Leg path 未通過：型態與分數品質 | Tradeable Second Leg path 未通過：進場確認 | Tradeable Second Leg path 未通過：目標報酬至少 10% | Tradeable Second Leg path 未通過：合法突破情境 | Tradeable Second Leg path 未通過：突破跟隨 | Tradeable Second Leg path 未通過：對手方被困 | Tradeable Second Leg path 未通過：True Breakout 品質 | Tradeable Second Leg path 未通過：可交易第二段
- **3529 力旺｜不可買**：階段 `setup_observation`；類型 `tradeable_second_leg`；分數 未載明；RR 1.92；目標 未載明；原因：Tradeable Second Leg path 未通過：資料、流動性與滑價 | Tradeable Second Leg path 未通過：做多方向一致 | Tradeable Second Leg path 未通過：型態與分數品質 | Tradeable Second Leg path 未通過：進場確認 | Tradeable Second Leg path 未通過：目標報酬至少 10% | Tradeable Second Leg path 未通過：合法突破情境 | Tradeable Second Leg path 未通過：突破跟隨 | Tradeable Second Leg path 未通過：對手方被困 | Tradeable Second Leg path 未通過：True Breakout 品質 | Tradeable Second Leg path 未通過：可交易第二段
本節全部是觀察資料，逐檔均為**不可買**，不得替代正式Direct Buy。

## 10. Performance Summary、Smoke限制與Full Validation狀態

- Performance完成樣本：1414；正式Direct Buy完成樣本：0。
- 被拒絕候選整體勝率：42.43%；T+5平均報酬：-0.61%；MFE：5.03%；MAE：-5.70%。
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
