# 盤後選股分析

> 報告狀態：**完成**｜產生時間：2026-12-01 14:24:33（Asia/Taipei）

## 1. 今日結論

**今日無可直接買進標的。**
Raw候選 14 檔；舊路徑退役觀察 0 檔；新假設v2.1預先登記觀察 0 檔。
Full Validation已由使用者暫緩，不會自動執行，也不會耗用七年驗證的Actions額度。
Swing Buy 20D：3 檔合格；依 Extension Momentum 作第二層排序，v4.0 Gate 不變。
Swing Buy 20D：候選池 3；正式 Buy Now 0。正式名單以現價 Forward Entry Edge 為準。
Deep Recovery v2：23 檔評估候選；v1 strict 同日對照 13 檔；均不是BuyNow。

## 2. 資料日期、版本、工具讀取結果、P0安全與歷史來源稽核

- 報告版本：`daily_after_market_report_v6_deep_recovery_transition_v2`
- 產生時間：2026-12-01 14:24:33（Asia/Taipei）
- latest_indicators：2026-12-01 14:24:07
- gate_diagnostics：2026-12-01 14:24:23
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
- 3293 鈊象｜**Wait Pullback**：現價進場優勢 55.43；剩餘空間 10.0%；Forward RR 1.43；Pullback參考 779.00；原因：forward_entry_edge_score_below_80、forward_rr_below_1_8、traceable_headroom_below_12pct。
- 1476 儒鴻｜**Wait Pullback**：現價進場優勢 54.33；剩餘空間 10.0%；Forward RR 1.43；Pullback參考 379.50；原因：forward_entry_edge_score_below_80、forward_rr_below_1_8、traceable_headroom_below_12pct。
- Forward Entry policy：`swing_forward_entry_edge_v1`。
- 驗證狀態：not_evaluable_until_completed_buy_now_30；以每次 BuyNow 當日現價固定為D0，驗證T+20報酬、MFE、勝率與先停損率。

## 3B. Deep Recovery 3M（Historical Drawdown → Recovery Transition v2）

本池與 Direct Buy、Swing v4.0、Forward Entry 完全獨立；不改寫任何既有 Gate 或買進真值。
- v2 核心：近63交易日內先辨識 peak→後續 trough 的最大事件回撤；事件回撤至少30%，再評估目前是否由低點開始復甦。
- v2 不再要求『目前價格仍低於63D高點30%』；因此真正回升到 -29%、-25% 等位置的股票不會只因復甦本身而被淘汰。
- 仍維持 WeakUp 以上、Extension ≥55、Candidate Score ≥60；沒有降低分數或趨勢門檻。
- 一旦完全收復事件高點，視為 recovery transition 已完成，不再列入本池。
- 今日 v2 評估候選：23 檔；v1 strict 同日對照：13 檔。
- **3017 奇鋐｜Deep Recovery v2**：現價 2900.00；事件高點 3685.00（2026-10-06）；事件低點 2205.00（2026-11-20）；事件最大回撤 -40.2%；目前距事件高點 -21.3%；自低點回升 +31.5%；復甦進度 47.0%；Recovery ModerateUp；延伸動能 88.0／Strong；候選分 86.40／RecoveryLeading；題材 `electronic/cooling`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2368 金像電｜Deep Recovery v2**：現價 989.00；事件高點 1285.00（2026-10-08）；事件低點 711.00（2026-11-20）；事件最大回撤 -44.7%；目前距事件高點 -23.0%；自低點回升 +39.1%；復甦進度 48.4%；Recovery ModerateUp；延伸動能 93.0／Strong；候選分 84.90／RecoveryLeading；題材 `electronic/pcb`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2345 智邦｜Deep Recovery v2**：現價 1650.00；事件高點 2205.00（2026-09-01）；事件低點 1230.00（2026-11-20）；事件最大回撤 -44.2%；目前距事件高點 -25.2%；自低點回升 +34.1%；復甦進度 43.1%；Recovery ModerateUp；延伸動能 79.0／Strong；候選分 80.70／RecoveryLeading；題材 `network_optical/networking`；基本面/消息面：待ChatGPT排程即時健康審核。
- **6669 緯穎｜Deep Recovery v2**：現價 1660.00；事件高點 2615.00（2026-09-01）；事件低點 1325.00（2026-11-20）；事件最大回撤 -49.3%；目前距事件高點 -36.5%；自低點回升 +25.3%；復甦進度 26.0%；Recovery ModerateUp；延伸動能 85.0／Strong；候選分 80.50／RecoveryLeading；題材 `computer_peripheral/ai_server`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2313 華通｜Deep Recovery v2**：現價 222.50；事件高點 252.00（2026-09-01）；事件低點 152.50（2026-11-20）；事件最大回撤 -39.5%；目前距事件高點 -11.7%；自低點回升 +45.9%；復甦進度 70.4%；Recovery ModerateUp；延伸動能 89.0／Strong；候選分 79.70／RecoveryReady；題材 `electronic/pcb`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2383 台光電｜Deep Recovery v2**：現價 4150.00；事件高點 6150.00（2026-10-12）；事件低點 2810.00（2026-11-20）；事件最大回撤 -54.3%；目前距事件高點 -32.5%；自低點回升 +47.7%；復甦進度 40.1%；Recovery WeakUp；延伸動能 78.0／Strong；候選分 78.90／RecoveryReady；題材 `electronic/pcb`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3661 世芯-KY｜Deep Recovery v2**：現價 4230.00；事件高點 4395.00（2026-10-12）；事件低點 2830.00（2026-11-06）；事件最大回撤 -35.6%；目前距事件高點 -3.8%；自低點回升 +49.5%；復甦進度 89.5%；Recovery ModerateUp；延伸動能 78.0／Strong；候選分 78.40／RecoveryReady；題材 `semiconductor/asic`；基本面/消息面：待ChatGPT排程即時健康審核。
- **8299 群聯｜Deep Recovery v2**：現價 1830.00；事件高點 2215.00（2026-09-23）；事件低點 1320.00（2026-11-20）；事件最大回撤 -40.4%；目前距事件高點 -17.4%；自低點回升 +38.6%；復甦進度 57.0%；Recovery ModerateUp；延伸動能 82.0／Strong；候選分 75.60／RecoveryReady；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3105 穩懋｜Deep Recovery v2**：現價 537.00；事件高點 615.00（2026-10-05）；事件低點 381.00（2026-11-20）；事件最大回撤 -38.0%；目前距事件高點 -12.7%；自低點回升 +40.9%；復甦進度 66.7%；Recovery WeakUp；延伸動能 82.0／Strong；候選分 75.10／RecoveryReady；題材 `semiconductor/rf`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3008 大立光｜Deep Recovery v2**：現價 4755.00；事件高點 7810.00（2026-09-02）；事件低點 3620.00（2026-11-23）；事件最大回撤 -53.6%；目前距事件高點 -39.1%；自低點回升 +31.4%；復甦進度 27.1%；Recovery WeakUp；延伸動能 70.0／Moderate；候選分 73.50／RecoveryReady；題材 `electronic/optical`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3131 弘塑｜Deep Recovery v2**：現價 1720.00；事件高點 2635.00（2026-09-08）；事件低點 1315.00（2026-11-20）；事件最大回撤 -50.1%；目前距事件高點 -34.7%；自低點回升 +30.8%；復甦進度 30.7%；Recovery WeakUp；延伸動能 75.0／Strong；候選分 73.00／RecoveryReady；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
- **5483 中美晶｜Deep Recovery v2**：現價 154.00；事件高點 224.00（2026-10-07）；事件低點 117.00（2026-11-20）；事件最大回撤 -47.8%；目前距事件高點 -31.2%；自低點回升 +31.6%；復甦進度 34.6%；Recovery WeakUp；延伸動能 73.0／Moderate；候選分 72.40／RecoveryReady；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3044 健鼎｜Deep Recovery v2**：現價 528.00；事件高點 603.00（2026-10-14）；事件低點 402.50（2026-11-20）；事件最大回撤 -33.3%；目前距事件高點 -12.4%；自低點回升 +31.2%；復甦進度 62.6%；Recovery ModerateUp；延伸動能 76.0／Strong；候選分 71.80／RecoveryReady；題材 `electronic/pcb`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2449 京元電子｜Deep Recovery v2**：現價 200.00；事件高點 317.00（2026-09-22）；事件低點 157.00（2026-11-23）；事件最大回撤 -50.5%；目前距事件高點 -36.9%；自低點回升 +27.4%；復甦進度 26.9%；Recovery WeakUp；延伸動能 74.0／Moderate；候選分 68.70／RecoveryEmerging；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3037 欣興｜Deep Recovery v2**：現價 781.00；事件高點 1325.00（2026-10-05）；事件低點 537.00（2026-11-20）；事件最大回撤 -59.5%；目前距事件高點 -41.1%；自低點回升 +45.4%；復甦進度 31.0%；Recovery WeakUp；延伸動能 75.0／Strong；候選分 68.00／RecoveryEmerging；題材 `electronic/pcb`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2360 致茂｜Deep Recovery v2**：現價 1290.00；事件高點 2440.00（2026-09-22）；事件低點 927.00（2026-11-20）；事件最大回撤 -62.0%；目前距事件高點 -47.1%；自低點回升 +39.2%；復甦進度 24.0%；Recovery WeakUp；延伸動能 73.0／Moderate；候選分 67.40／RecoveryEmerging；題材 `electronic`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2308 台達電｜Deep Recovery v2**：現價 1165.00；事件高點 2050.00（2026-10-06）；事件低點 900.00（2026-11-20）；事件最大回撤 -56.1%；目前距事件高點 -43.2%；自低點回升 +29.4%；復甦進度 23.0%；Recovery WeakUp；延伸動能 75.0／Strong；候選分 66.50／RecoveryEmerging；題材 `electronic/power`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2454 聯發科｜Deep Recovery v2**：現價 4160.00；事件高點 5285.00（2026-09-24）；事件低點 3350.00（2026-11-20）；事件最大回撤 -36.6%；目前距事件高點 -21.3%；自低點回升 +24.2%；復甦進度 41.9%；Recovery WeakUp；延伸動能 55.0／Moderate；候選分 65.00／RecoveryEmerging；題材 `semiconductor/asic/networking`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2408 南亞科｜Deep Recovery v2**：現價 369.00；事件高點 543.00（2026-08-31）；事件低點 264.50（2026-11-20）；事件最大回撤 -51.3%；目前距事件高點 -32.0%；自低點回升 +39.5%；復甦進度 37.5%；Recovery WeakUp；延伸動能 70.0／Moderate；候選分 63.50／RecoveryEmerging；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
- **6488 環球晶｜Deep Recovery v2**：現價 618.00；事件高點 1215.00（2026-10-07）；事件低點 441.50（2026-11-20）；事件最大回撤 -63.7%；目前距事件高點 -49.1%；自低點回升 +40.0%；復甦進度 22.8%；Recovery WeakUp；延伸動能 70.0／Moderate；候選分 63.50／RecoveryEmerging；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3711 日月光投控｜Deep Recovery v2**：現價 571.00；事件高點 762.00（2026-10-12）；事件低點 457.00（2026-11-20）；事件最大回撤 -40.0%；目前距事件高點 -25.1%；自低點回升 +24.9%；復甦進度 37.4%；Recovery WeakUp；延伸動能 68.0／Moderate；候選分 62.90／RecoveryEmerging；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3260 威剛｜Deep Recovery v2**：現價 286.00；事件高點 414.50（2026-09-09）；事件低點 235.50（2026-11-20）；事件最大回撤 -43.2%；目前距事件高點 -31.0%；自低點回升 +21.4%；復甦進度 28.2%；Recovery WeakUp；延伸動能 63.0／Moderate；候選分 61.40／RecoveryEmerging；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
- **5347 世界｜Deep Recovery v2**：現價 126.50；事件高點 191.00（2026-10-06）；事件低點 106.50（2026-11-20）；事件最大回撤 -44.2%；目前距事件高點 -33.8%；自低點回升 +18.8%；復甦進度 23.7%；Recovery WeakUp；延伸動能 63.0／Moderate；候選分 60.90／RecoveryEmerging；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
**Near Miss / 第一失敗 Gate：**
- 6279 胡連｜第一失敗 Gate=`extension_score_below_55`；事件回撤 -32.8%；目前距事件高點 -23.6%；自低點回升 +13.6%；Trend=WeakUp；Extension=47.0；Score=未載明。
- 3532 台勝科｜第一失敗 Gate=`weakup_gate_not_met`；事件回撤 -67.3%；目前距事件高點 -58.1%；自低點回升 +28.0%；Trend=NotUp；Extension=未載明；Score=未載明。
- 6274 台燿｜第一失敗 Gate=`weakup_gate_not_met`；事件回撤 -65.0%；目前距事件高點 -53.8%；自低點回升 +31.9%；Trend=NotUp；Extension=未載明；Score=未載明。
- 3081 聯亞｜第一失敗 Gate=`weakup_gate_not_met`；事件回撤 -61.3%；目前距事件高點 -52.4%；自低點回升 +23.1%；Trend=NotUp；Extension=未載明；Score=未載明。
- 8046 南電｜第一失敗 Gate=`weakup_gate_not_met`；事件回撤 -58.2%；目前距事件高點 -47.4%；自低點回升 +25.9%；Trend=NotUp；Extension=未載明；Score=未載明。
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
- Volume通過：101
- PA成功：101
- Raw候選：14
- 正式Direct Buy：0
- 研究退役觀察：0
- 新假設候選：0
- 主要排除原因：
  - Tradeable Second Leg path 未通過：做多方向一致：8檔
  - Tradeable Second Leg path 未通過：型態與分數品質：8檔
  - Tradeable Second Leg path 未通過：進場確認：8檔
  - Tradeable Second Leg path 未通過：合法突破情境：8檔
  - Tradeable Second Leg path 未通過：突破跟隨：8檔
  - Tradeable Second Leg path 未通過：對手方被困：8檔
  - Tradeable Second Leg path 未通過：True Breakout 品質：8檔
  - Tradeable Second Leg path 未通過：可交易第二段：8檔
- Candidate Stage：
  - setup_observation：14

## 8. True Breakout／Follow-through／停損與no-add風險

- True Breakout：
  - Low：101
  - Unknown：23
  - High：1
- Follow-through：
  - Poor：97
  - Unknown：23
  - None：3
  - DelayedStrong：1
  - StrongImmediate：1
- Second Leg Trap：
  - True：14
- Stop Execution Blocker：
  - False：102
  - Unknown：23
- 候選資料中的no-add guardrail：34檔；停損執行阻擋：0檔。
- no-add=true時，任何pullback zone只可作`observation_only`，不得作買點或加碼點。
- **2412 中華電｜不可買**：階段 `setup_observation`；類型 `confirmed_breakout`；分數 未載明；RR 14.50；目標 未載明；原因：Confirmed Breakout path 未通過：做多方向一致 | Confirmed Breakout path 未通過：型態與分數品質 | Confirmed Breakout path 未通過：進場確認 | Confirmed Breakout path 未通過：目標報酬至少 10% | Confirmed Breakout path 未通過：合法突破情境 | Confirmed Breakout path 未通過：突破跟隨 | Confirmed Breakout path 未通過：對手方被困 | Confirmed Breakout path 未通過：突破進場許可 | Confirmed Breakout path 未通過：True Breakout 品質
- **2615 萬海｜不可買**：階段 `setup_observation`；類型 `tradeable_second_leg`；分數 0.00；RR 4.04；目標 10.00%；原因：Tradeable Second Leg path 未通過：做多方向一致 | Tradeable Second Leg path 未通過：型態與分數品質 | Tradeable Second Leg path 未通過：進場確認 | Tradeable Second Leg path 未通過：合法突破情境 | Tradeable Second Leg path 未通過：突破跟隨 | Tradeable Second Leg path 未通過：對手方被困 | Tradeable Second Leg path 未通過：True Breakout 品質 | Tradeable Second Leg path 未通過：可交易第二段
- **2201 裕隆｜不可買**：階段 `setup_observation`；類型 `tradeable_second_leg`；分數 0.00；RR 9.76；目標 50.31%；原因：Tradeable Second Leg path 未通過：做多方向一致 | Tradeable Second Leg path 未通過：型態與分數品質 | Tradeable Second Leg path 未通過：進場確認 | Tradeable Second Leg path 未通過：合法突破情境 | Tradeable Second Leg path 未通過：突破跟隨 | Tradeable Second Leg path 未通過：對手方被困 | Tradeable Second Leg path 未通過：True Breakout 品質 | Tradeable Second Leg path 未通過：可交易第二段
- **2892 第一金｜不可買**：階段 `setup_observation`；類型 `confirmed_breakout`；分數 0.00；RR 1.94；目標 43.33%；原因：Confirmed Breakout path 未通過：做多方向一致 | Confirmed Breakout path 未通過：型態與分數品質 | Confirmed Breakout path 未通過：進場確認 | Confirmed Breakout path 未通過：突破進場許可 | Confirmed Breakout path 未通過：True Breakout 品質
- **9904 寶成｜不可買**：階段 `setup_observation`；類型 `tradeable_second_leg`；分數 0.00；RR 未載明；目標 18.33%；原因：Tradeable Second Leg path 未通過：做多方向一致 | Tradeable Second Leg path 未通過：型態與分數品質 | Tradeable Second Leg path 未通過：進場確認 | Tradeable Second Leg path 未通過：風險報酬比至少 1.5 | Tradeable Second Leg path 未通過：合法突破情境 | Tradeable Second Leg path 未通過：突破跟隨 | Tradeable Second Leg path 未通過：對手方被困 | Tradeable Second Leg path 未通過：True Breakout 品質 | Tradeable Second Leg path 未通過：可交易第二段

## 9. 最值得追蹤1～3檔

- **2412 中華電｜不可買**：階段 `setup_observation`；類型 `confirmed_breakout`；分數 未載明；RR 14.50；目標 未載明；原因：Confirmed Breakout path 未通過：做多方向一致 | Confirmed Breakout path 未通過：型態與分數品質 | Confirmed Breakout path 未通過：進場確認 | Confirmed Breakout path 未通過：目標報酬至少 10% | Confirmed Breakout path 未通過：合法突破情境 | Confirmed Breakout path 未通過：突破跟隨 | Confirmed Breakout path 未通過：對手方被困 | Confirmed Breakout path 未通過：突破進場許可 | Confirmed Breakout path 未通過：True Breakout 品質
- **2615 萬海｜不可買**：階段 `setup_observation`；類型 `tradeable_second_leg`；分數 0.00；RR 4.04；目標 10.00%；原因：Tradeable Second Leg path 未通過：做多方向一致 | Tradeable Second Leg path 未通過：型態與分數品質 | Tradeable Second Leg path 未通過：進場確認 | Tradeable Second Leg path 未通過：合法突破情境 | Tradeable Second Leg path 未通過：突破跟隨 | Tradeable Second Leg path 未通過：對手方被困 | Tradeable Second Leg path 未通過：True Breakout 品質 | Tradeable Second Leg path 未通過：可交易第二段
- **2201 裕隆｜不可買**：階段 `setup_observation`；類型 `tradeable_second_leg`；分數 0.00；RR 9.76；目標 50.31%；原因：Tradeable Second Leg path 未通過：做多方向一致 | Tradeable Second Leg path 未通過：型態與分數品質 | Tradeable Second Leg path 未通過：進場確認 | Tradeable Second Leg path 未通過：合法突破情境 | Tradeable Second Leg path 未通過：突破跟隨 | Tradeable Second Leg path 未通過：對手方被困 | Tradeable Second Leg path 未通過：True Breakout 品質 | Tradeable Second Leg path 未通過：可交易第二段
本節全部是觀察資料，逐檔均為**不可買**，不得替代正式Direct Buy。

## 10. Performance Summary、Smoke限制與Full Validation狀態

- Performance完成樣本：1257；正式Direct Buy完成樣本：0。
- 被拒絕候選整體勝率：43.12%；T+5平均報酬：-0.53%；MFE：4.93%；MAE：-5.62%。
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
