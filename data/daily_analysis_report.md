# 盤後選股分析

> 報告狀態：**部分完成**｜產生時間：2027-01-01 14:22:15（Asia/Taipei）

## 1. 今日結論

**部分完成：必要資料未全部成功產生；以下依現有檔案分析。**
**今日資料尚未更新；以下使用最近一次成功資料。**
**今日無可直接買進標的。**
Raw候選 43 檔；舊路徑退役觀察 0 檔；新假設v2.1預先登記觀察 2 檔。
Full Validation已由使用者暫緩，不會自動執行，也不會耗用七年驗證的Actions額度。
Swing Buy 20D：10 檔合格；依 Extension Momentum 作第二層排序，v4.0 Gate 不變。
Swing Buy 20D：候選池 10；正式 Buy Now 0。正式名單以現價 Forward Entry Edge 為準。
Deep Recovery v2：17 檔評估候選；v1 strict 同日對照 8 檔；均不是BuyNow。

## 2. 資料日期、版本、工具讀取結果、P0安全與歷史來源稽核

- 報告版本：`daily_after_market_report_v6_deep_recovery_transition_v2`
- 產生時間：2027-01-01 14:22:15（Asia/Taipei）
- latest_indicators：2027-01-01 14:22:04
- gate_diagnostics：未取得
- 資料為今日：否
- 策略與引擎版本相容：否
- Diagnostic版本：`未取得`
- 舊路徑Manifest來源稽核：是
- P0安全：是；歷史洩漏=0；每日洩漏=未載明
- GitHub Actions本機檔案讀取：
  - `data/latest_indicators.json`：成功
  - `data/gate_diagnostics.json`：失敗（file_not_found）
  - `data/failed_breakout_watchlist.json`：成功
  - `data/performance_summary.json`：略過／不存在（file_not_found）
  - `data/historical_event_trade_v14_manifest.json`：成功
  - `data/new_entry_hypothesis_v21_smoke_manifest.json`：成功
  - `data/new_entry_hypothesis_v21_full_manifest.json`：略過／不存在（file_not_found）
  - `data/new_entry_hypothesis_v21_full_summary.json`：略過／不存在（file_not_found）
  - `data/swing_performance_summary.json`：略過／不存在（file_not_found）
  - `data/deep_recovery_3m_candidates.json`：成功
  - `data/deep_recovery_transition_v2_candidates.json`：成功

## 3. 正式Direct Buy結果

**今日無可直接買進標的。**
判定依據：`direct_buy_signal=true`且`direct_buy_blocker=false`的候選為0。

## 3A. Swing Buy 20D（Forward Entry Edge / 現價獲利優先）

核心目標：找『以今天現價買進，未來5～20交易日仍有足夠獲利空間』，不是找最近漲最強的股票。
- v4.0 qualified 只作候選池；Direct Buy真值與v4.0 Gate不變。
- Extension Momentum 降為 15% 輔助；最終正式 Swing 買進名單只接受 `swing_forward_entry_decision=BuyNow`。
- 今日候選池：10；Buy Now：0；Wait Pullback：7；Reject：3。
**今日 Buy Now = 0 檔。寧可沒有標的，也不把已過度延伸的強勢股當成現在可追價。**
**Wait Pullback（股票可強，但現價不是好買點；不列正式買進）**
- 2412 中華電｜**Wait Pullback**：現價進場優勢 64.83；剩餘空間 9.7%；Forward RR 2.17；Pullback參考 171.25；原因：forward_entry_edge_score_below_80、traceable_headroom_below_12pct。
- 2609 陽明｜**Wait Pullback**：現價進場優勢 59.58；剩餘空間 10.0%；Forward RR 1.43；Pullback參考 58.25；原因：forward_entry_edge_score_below_80、forward_rr_below_1_8、pa_requires_pullback_only、traceable_headroom_below_12pct。
- 2049 上銀｜**Wait Pullback**：現價進場優勢 47.81；剩餘空間 10.0%；Forward RR 1.43；Pullback參考 340.25；原因：current_price_far_above_pullback_reference、entry_quality_below_7、extension_from_sma20_above_12pct、forward_entry_edge_score_below_80。
- 1519 華城｜**Wait Pullback**：現價進場優勢 46.20；剩餘空間 10.0%；Forward RR 1.43；Pullback參考 577.75；原因：entry_quality_below_7、extension_from_sma20_above_12pct、forward_entry_edge_score_below_80、forward_rr_below_1_8。
- 3529 力旺｜**Wait Pullback**：現價進場優勢 41.47；剩餘空間 10.0%；Forward RR 1.43；Pullback參考 3575.00；原因：current_price_far_above_pullback_reference、entry_quality_below_7、extension_from_sma20_above_12pct、forward_entry_edge_score_below_80。
- 8050 廣積｜**Wait Pullback**：現價進場優勢 40.76；剩餘空間 10.0%；Forward RR 1.43；Pullback參考 67.15；原因：current_price_far_above_pullback_reference、entry_quality_below_7、extension_from_sma20_above_12pct、forward_entry_edge_score_below_80。
- 2379 瑞昱｜**Wait Pullback**：現價進場優勢 40.08；剩餘空間 10.0%；Forward RR 1.43；Pullback參考 783.00；原因：current_price_far_above_pullback_reference、entry_quality_below_7、extension_from_sma20_above_12pct、five_day_runup_above_12pct。
- Forward Entry policy：`swing_forward_entry_edge_v1`。
- 驗證狀態：尚未累積足夠BuyNow完成樣本；以每次 BuyNow 當日現價固定為D0，驗證T+20報酬、MFE、勝率與先停損率。

## 3B. Deep Recovery 3M（Historical Drawdown → Recovery Transition v2）

本池與 Direct Buy、Swing v4.0、Forward Entry 完全獨立；不改寫任何既有 Gate 或買進真值。
- v2 核心：近63交易日內先辨識 peak→後續 trough 的最大事件回撤；事件回撤至少30%，再評估目前是否由低點開始復甦。
- v2 不再要求『目前價格仍低於63D高點30%』；因此真正回升到 -29%、-25% 等位置的股票不會只因復甦本身而被淘汰。
- 仍維持 WeakUp 以上、Extension ≥55、Candidate Score ≥60；沒有降低分數或趨勢門檻。
- 一旦完全收復事件高點，視為 recovery transition 已完成，不再列入本池。
- 今日 v2 評估候選：17 檔；v1 strict 同日對照：8 檔。
- **6488 環球晶｜Deep Recovery v2**：現價 604.00；事件高點 1215.00（2026-10-07）；事件低點 441.50（2026-11-20）；事件最大回撤 -63.7%；目前距事件高點 -50.3%；自低點回升 +36.8%；復甦進度 21.0%；Recovery StrongUp；延伸動能 86.0／Strong；候選分 85.80／RecoveryLeading；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
- **8299 群聯｜Deep Recovery v2**：現價 1845.00；事件高點 2110.00（2026-10-01）；事件低點 1320.00（2026-11-20）；事件最大回撤 -37.4%；目前距事件高點 -12.6%；自低點回升 +39.8%；復甦進度 66.5%；Recovery ModerateUp；延伸動能 90.0／Strong；候選分 82.00／RecoveryLeading；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2301 光寶科｜Deep Recovery v2**：現價 229.50；事件高點 300.00（2026-10-07）；事件低點 175.50（2026-11-20）；事件最大回撤 -41.5%；目前距事件高點 -23.5%；自低點回升 +30.8%；復甦進度 43.4%；Recovery ModerateUp；延伸動能 82.0／Strong；候選分 79.60／RecoveryReady；題材 `electronic/power`；基本面/消息面：待ChatGPT排程即時健康審核。
- **5483 中美晶｜Deep Recovery v2**：現價 167.50；事件高點 224.00（2026-10-07）；事件低點 117.00（2026-11-20）；事件最大回撤 -47.8%；目前距事件高點 -25.2%；自低點回升 +43.2%；復甦進度 47.2%；Recovery ModerateUp；延伸動能 87.0／Strong；候選分 79.10／RecoveryReady；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2308 台達電｜Deep Recovery v2**：現價 1115.00；事件高點 2050.00（2026-10-06）；事件低點 900.00（2026-11-20）；事件最大回撤 -56.1%；目前距事件高點 -45.6%；自低點回升 +23.9%；復甦進度 18.7%；Recovery ModerateUp；延伸動能 76.0／Strong；候選分 77.80／RecoveryReady；題材 `electronic/power`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2345 智邦｜Deep Recovery v2**：現價 1875.00；事件高點 2130.00（2026-10-12）；事件低點 1230.00（2026-11-20）；事件最大回撤 -42.3%；目前距事件高點 -12.0%；自低點回升 +52.4%；復甦進度 71.7%；Recovery ModerateUp；延伸動能 81.0／Strong；候選分 76.30／RecoveryReady；題材 `network_optical/networking`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3532 台勝科｜Deep Recovery v2**：現價 198.00；事件高點 513.00（2026-10-07）；事件低點 163.50（2026-12-15）；事件最大回撤 -68.1%；目前距事件高點 -61.4%；自低點回升 +21.1%；復甦進度 9.9%；Recovery WeakUp；延伸動能 78.0／Strong；候選分 74.90／RecoveryReady；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
- **6182 合晶｜Deep Recovery v2**：現價 62.90；事件高點 135.00（2026-10-02）；事件低點 54.20（2026-12-15）；事件最大回撤 -59.9%；目前距事件高點 -53.4%；自低點回升 +16.1%；復甦進度 10.8%；Recovery WeakUp；延伸動能 73.0／Moderate；候選分 73.40／RecoveryReady；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3443 創意｜Deep Recovery v2**：現價 6810.00；事件高點 8610.00（2026-11-13）；事件低點 5070.00（2026-11-25）；事件最大回撤 -41.1%；目前距事件高點 -20.9%；自低點回升 +34.3%；復甦進度 49.2%；Recovery ModerateUp；延伸動能 66.0／Moderate；候選分 71.80／RecoveryReady；題材 `semiconductor/asic`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3008 大立光｜Deep Recovery v2**：現價 4355.00；事件高點 7325.00（2026-10-12）；事件低點 3620.00（2026-11-23）；事件最大回撤 -50.6%；目前距事件高點 -40.5%；自低點回升 +20.3%；復甦進度 19.8%；Recovery WeakUp；延伸動能 70.0／Moderate；候選分 71.50／RecoveryReady；題材 `electronic/optical`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2352 佳世達｜Deep Recovery v2**：現價 27.85；事件高點 33.80（2026-10-30）；事件低點 23.60（2026-11-20）；事件最大回撤 -30.2%；目前距事件高點 -17.6%；自低點回升 +18.0%；復甦進度 41.7%；Recovery ModerateUp；延伸動能 68.0／Moderate；候選分 69.40／RecoveryEmerging；題材 `computer_peripheral`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2376 技嘉｜Deep Recovery v2**：現價 255.00；事件高點 388.50（2026-10-05）；事件低點 204.00（2026-12-15）；事件最大回撤 -47.5%；目前距事件高點 -34.4%；自低點回升 +25.0%；復甦進度 27.6%；Recovery ModerateUp；延伸動能 75.0／Strong；候選分 68.50／RecoveryEmerging；題材 `computer_peripheral/gpu`；基本面/消息面：待ChatGPT排程即時健康審核。
- **5347 世界｜Deep Recovery v2**：現價 118.00；事件高點 191.00（2026-10-06）；事件低點 106.00（2026-12-15）；事件最大回撤 -44.5%；目前距事件高點 -38.2%；自低點回升 +11.3%；復甦進度 14.1%；Recovery WeakUp；延伸動能 60.0／Moderate；候選分 66.50／RecoveryEmerging；題材 `semiconductor`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3035 智原｜Deep Recovery v2**：現價 190.50；事件高點 231.50（2026-10-29）；事件低點 156.00（2026-11-20）；事件最大回撤 -32.6%；目前距事件高點 -17.7%；自低點回升 +22.1%；復甦進度 45.7%；Recovery ModerateUp；延伸動能 57.0／Moderate；候選分 65.10／RecoveryEmerging；題材 `semiconductor/asic`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3552 同致｜Deep Recovery v2**：現價 31.70；事件高點 45.80（2026-10-02）；事件低點 25.90（2026-11-20）；事件最大回撤 -43.4%；目前距事件高點 -30.8%；自低點回升 +22.4%；復甦進度 29.1%；Recovery ModerateUp；延伸動能 65.0／Moderate；候選分 63.50／RecoveryEmerging；題材 `electronic`；基本面/消息面：待ChatGPT排程即時健康審核。
- **3105 穩懋｜Deep Recovery v2**：現價 562.00；事件高點 615.00（2026-10-05）；事件低點 381.00（2026-11-20）；事件最大回撤 -38.0%；目前距事件高點 -8.6%；自低點回升 +47.5%；復甦進度 77.4%；Recovery ModerateUp；延伸動能 61.0／Moderate；候選分 61.30／RecoveryEmerging；題材 `semiconductor/rf`；基本面/消息面：待ChatGPT排程即時健康審核。
- **2454 聯發科｜Deep Recovery v2**：現價 3740.00；事件高點 5165.00（2026-10-05）；事件低點 3350.00（2026-11-20）；事件最大回撤 -35.1%；目前距事件高點 -27.6%；自低點回升 +11.6%；復甦進度 21.5%；Recovery WeakUp；延伸動能 58.0／Moderate；候選分 60.90／RecoveryEmerging；題材 `semiconductor/asic/networking`；基本面/消息面：待ChatGPT排程即時健康審核。
**Near Miss / 第一失敗 Gate：**
- 5425 台半｜第一失敗 Gate=`extension_score_below_55`；事件回撤 -44.5%；目前距事件高點 -34.6%；自低點回升 +17.7%；Trend=ModerateUp；Extension=54.0；Score=未載明。
- 8215 明基材｜第一失敗 Gate=`extension_score_below_55`；事件回撤 -38.2%；目前距事件高點 -29.1%；自低點回升 +14.7%；Trend=WeakUp；Extension=54.0；Score=未載明。
- 2324 仁寶｜第一失敗 Gate=`extension_score_below_55`；事件回撤 -38.5%；目前距事件高點 -31.0%；自低點回升 +12.2%；Trend=ModerateUp；Extension=51.0；Score=未載明。
- 4966 譜瑞-KY｜第一失敗 Gate=`extension_score_below_55`；事件回撤 -40.2%；目前距事件高點 -32.1%；自低點回升 +13.5%；Trend=ModerateUp；Extension=47.0；Score=未載明。
- 2439 美律｜第一失敗 Gate=`extension_score_below_55`；事件回撤 -37.0%；目前距事件高點 -25.7%；自低點回升 +17.9%；Trend=ModerateUp；Extension=43.0；Score=未載明。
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
- 今日新假設候選數：2
- **Breakout Retest Acceptance：**
- **1229 聯華｜不可買**：階段 `breakout_confirmed`；類型 `breakout_retest_acceptance`；分數 100.00；RR 1.04；目標 4.13%；原因：P0 Shadow Mode：獨立掃描器兩條現行進場假設均已退役，待重新設計與正式驗證
- **2352 佳世達｜不可買**：階段 `entry_confirmed`；類型 `breakout_retest_acceptance`；分數 99.29；RR 2.60；目標 14.54%；原因：P0 Shadow Mode：獨立掃描器兩條現行進場假設均已退役，待重新設計與正式驗證
- **Post-Breakout Compression Expansion：**
  - 今日無compression預先登記研究觀察。
上述候選全部`new_hypothesis_production_eligible=false`，只能累積前瞻資料，**不可買**。

## 7. Gate與主要失敗原因

- Universe：125
- Volume通過：未載明
- PA成功：未載明
- Raw候選：43
- 正式Direct Buy：0
- 研究退役觀察：0
- 新假設候選：2
- 主要排除原因：
  - Tradeable Second Leg path 未通過：型態與分數品質：24檔
  - Tradeable Second Leg path 未通過：進場確認：24檔
  - Tradeable Second Leg path 未通過：合法突破情境：24檔
  - Tradeable Second Leg path 未通過：突破跟隨：24檔
  - Tradeable Second Leg path 未通過：對手方被困：24檔
  - Tradeable Second Leg path 未通過：True Breakout 品質：24檔
  - Tradeable Second Leg path 未通過：可交易第二段：24檔
  - Tradeable Second Leg path 未通過：做多方向一致：23檔

## 8. True Breakout／Follow-through／停損與no-add風險

- 候選資料中的no-add guardrail：39檔；停損執行阻擋：0檔。
- no-add=true時，任何pullback zone只可作`observation_only`，不得作買點或加碼點。
- **2352 佳世達｜不可買**：階段 `entry_confirmed`；類型 `breakout_retest_acceptance`；分數 99.29；RR 2.60；目標 14.54%；原因：P0 Shadow Mode：獨立掃描器兩條現行進場假設均已退役，待重新設計與正式驗證
- **4904 遠傳｜不可買**：階段 `setup_observation`；類型 `confirmed_breakout`；分數 8.00；RR 2.35；目標 22.23%；原因：Confirmed Breakout path 未通過：做多方向一致 | Confirmed Breakout path 未通過：型態與分數品質 | Confirmed Breakout path 未通過：合法突破情境 | Confirmed Breakout path 未通過：突破跟隨 | Confirmed Breakout path 未通過：對手方被困 | Confirmed Breakout path 未通過：突破進場許可 | Confirmed Breakout path 未通過：True Breakout 品質
- **1476 儒鴻｜不可買**：階段 `setup_observation`；類型 `confirmed_breakout`；分數 未載明；RR 未載明；目標 未載明；原因：Confirmed Breakout path 未通過：做多方向一致 | Confirmed Breakout path 未通過：型態與分數品質 | Confirmed Breakout path 未通過：進場確認 | Confirmed Breakout path 未通過：目標報酬至少 10% | Confirmed Breakout path 未通過：風險報酬比至少 1.5 | Confirmed Breakout path 未通過：合法突破情境 | Confirmed Breakout path 未通過：突破跟隨 | Confirmed Breakout path 未通過：對手方被困 | Confirmed Breakout path 未通過：突破進場許可 | Confirmed Breakout path 未通過：True Breakout 品質
- **6446 藥華藥｜不可買**：階段 `setup_observation`；類型 `tradeable_second_leg`；分數 未載明；RR 1.20；目標 未載明；原因：Tradeable Second Leg path 未通過：資料、流動性與滑價 | Tradeable Second Leg path 未通過：做多方向一致 | Tradeable Second Leg path 未通過：型態與分數品質 | Tradeable Second Leg path 未通過：進場確認 | Tradeable Second Leg path 未通過：目標報酬至少 10% | Tradeable Second Leg path 未通過：風險報酬比至少 1.5 | Tradeable Second Leg path 未通過：合法突破情境 | Tradeable Second Leg path 未通過：突破跟隨 | Tradeable Second Leg path 未通過：對手方被困 | Tradeable Second Leg path 未通過：True Breakout 品質 | Tradeable Second Leg path 未通過：可交易第二段
- **2301 光寶科｜不可買**：階段 `setup_observation`；類型 `tradeable_second_leg`；分數 未載明；RR 1.64；目標 未載明；原因：Tradeable Second Leg path 未通過：做多方向一致 | Tradeable Second Leg path 未通過：型態與分數品質 | Tradeable Second Leg path 未通過：進場確認 | Tradeable Second Leg path 未通過：目標報酬至少 10% | Tradeable Second Leg path 未通過：合法突破情境 | Tradeable Second Leg path 未通過：突破跟隨 | Tradeable Second Leg path 未通過：對手方被困 | Tradeable Second Leg path 未通過：True Breakout 品質 | Tradeable Second Leg path 未通過：可交易第二段

## 9. 最值得追蹤1～3檔

- **1229 聯華｜不可買**：階段 `breakout_confirmed`；類型 `breakout_retest_acceptance`；分數 100.00；RR 1.04；目標 4.13%；原因：P0 Shadow Mode：獨立掃描器兩條現行進場假設均已退役，待重新設計與正式驗證
- **2352 佳世達｜不可買**：階段 `entry_confirmed`；類型 `breakout_retest_acceptance`；分數 99.29；RR 2.60；目標 14.54%；原因：P0 Shadow Mode：獨立掃描器兩條現行進場假設均已退役，待重新設計與正式驗證
- **4904 遠傳｜不可買**：階段 `setup_observation`；類型 `confirmed_breakout`；分數 8.00；RR 2.35；目標 22.23%；原因：Confirmed Breakout path 未通過：做多方向一致 | Confirmed Breakout path 未通過：型態與分數品質 | Confirmed Breakout path 未通過：合法突破情境 | Confirmed Breakout path 未通過：突破跟隨 | Confirmed Breakout path 未通過：對手方被困 | Confirmed Breakout path 未通過：突破進場許可 | Confirmed Breakout path 未通過：True Breakout 品質
本節全部是觀察資料，逐檔均為**不可買**，不得替代正式Direct Buy。

## 10. Performance Summary、Smoke限制與Full Validation狀態

- Performance完成樣本：0；正式Direct Buy完成樣本：0。
- 被拒絕候選整體勝率：未載明；T+5平均報酬：未載明；MFE：未載明；MAE：未載明。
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
