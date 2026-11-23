# 練習資料集說明

本資料夾的 CSV 檔皆為**作者以程式模擬產生或以模擬環境收集**的教學用資料，不含任何真實個人或企業資訊，可自由用於本書練習。
產生程式見 `tools/generate_datasets.py`（固定亂數種子，可完全重現）。

每個資料集提供兩個版本：

| 版本 | 用途 |
|---|---|
| `*_raw.csv` | 原始資料，**刻意保留**缺值、重複、格式不一致、輸入錯誤等實務常見問題，用來練習資料前處理 |
| `*_clean.csv` | 依書中步驟清理後的結果，可直接用於建模，也可用來核對自己的清理結果 |

所有檔案編碼為 **UTF-8 with BOM**（`utf-8-sig`），用 Excel 直接開啟中文不會亂碼；`pd.read_csv()` 不需額外指定編碼。

## Colab 載入方式

```python
import pandas as pd
BASE = "https://raw.githubusercontent.com/caijiayou/Book-Machine-Learning-v1-/main/datasets/"
df = pd.read_csv(BASE + "ch2_telecom_churn_raw.csv")
```

## 資料集總表

| 檔案 | 章節 | 任務 | 筆數 × 欄數 | 目標欄位 |
|---|---|---|---|---|
| ch2_telecom_churn_raw / clean | 第二章、第四章 | 二元分類（不平衡） | 3,036 × 15 / 3,000 × 14 | `churn` |
| ch2_used_car_price_raw / clean | 第二章、第四章 | 回歸 | 2,525 × 12 / 2,483 × 12 | `price_wan` |
| ch3_retail_transactions_raw / clean | 第三章 | 前處理、特徵工程 | 52,343 × 7 / 48,842 × 8 | — |
| ch3_retail_rfm | 第三章 | 分群（K-means、GMM） | 1,200 × 6 | — |
| ch5_cartpole_demos | 第五章 5-3 | 行為複製（分類） | 28,413 × 9 | `action` |
| ch5_mountaincar_demos | 第五章 5-4 | 行為複製（分類） | 23,872 × 7 | `action` |
| ch5_highway_demos | 第五章 5-5 | 行為複製（分類） | 10,759 × 31 | `action` |

---

## 1. 電信客戶流失 `ch2_telecom_churn_*.csv`

**情境**：電信公司想找出可能解約的客戶，提前提供優惠留客。流失率約 18%。

| 欄位 | 說明 | 型態 |
|---|---|---|
| customer_id | 客戶編號 | 文字 |
| gender | 性別（男／女） | 類別 |
| age | 年齡 | 整數 |
| city | 居住縣市 | 類別 |
| contract_type | 合約類型（月租／一年約／兩年約） | 類別 |
| tenure_months | 在網月數 | 整數 |
| monthly_fee | 月租費（元） | 整數 |
| data_usage_gb | 每月平均數據用量（GB） | 浮點數 |
| call_minutes | 每月通話分鐘數 | 整數 |
| service_calls | 近 6 個月撥打客服次數 | 整數 |
| complaints_6m | 近 6 個月客訴次數 | 整數 |
| payment_method | 付款方式 | 類別 |
| family_plan | 是否為家庭方案（是／否） | 類別 |
| cancel_date | 解約日期（**僅 raw 版**） | 日期 |
| **churn** | **是否流失（1＝流失）** | 0/1 |

**raw 版刻意埋入的問題**

| 問題 | 欄位 | 數量 |
|---|---|---|
| 完全重複的列 | 全部 | 36 列 |
| 缺值 | age 45、data_usage_gb 122、payment_method 57、monthly_fee 30 | — |
| 不合理數值 | age（0、-1、150、999）、data_usage_gb（-1） | 12、9 筆 |
| 數字混入單位，整欄變文字 | monthly_fee（如 `599元`） | 152 筆 |
| 類別寫法不一致 | gender（M/F）、city（台/臺）、contract_type（尾端空白）、payment_method（Credit Card） | — |
| **資料洩漏** | cancel_date：只有流失客戶才有值 | — |

**教學重點**：先分析再清理、中位數補值、IQR 離群檢驗的侷限（次數型資料）、資料洩漏、不平衡資料的評估指標。
範例 notebook：`notebooks/ch2_telecom_churn_範例.ipynb`

---

## 2. 二手車價格 `ch2_used_car_price_*.csv`

**情境**：二手車商想依車況自動估價。

| 欄位 | 說明 | 型態 |
|---|---|---|
| car_id | 車輛編號 | 文字 |
| brand | 品牌 | 類別 |
| year | 出廠年份（2008–2024） | 整數 |
| mileage_km | 里程數（公里） | 整數 |
| engine_cc | 排氣量（cc） | 整數 |
| fuel | 燃料（汽油／柴油／油電） | 類別 |
| transmission | 變速箱（自排／手排） | 類別 |
| owners | 歷任車主數 | 整數 |
| accident | 是否有事故紀錄（有／無） | 類別 |
| color | 車色 | 類別 |
| city | 所在縣市 | 類別 |
| **price_wan** | **售價（萬元）** | 浮點數 |

**raw 版刻意埋入的問題**

| 問題 | 欄位 |
|---|---|
| 里程寫成 `12.5萬公里`，整欄變文字 | mileage_km（約 7%） |
| 品牌寫法不一致（`TOYOTA`、`toyota`、`豐田`、`Benz`、`賓士`…） | brand（約 8%） |
| 缺值 | mileage_km、engine_cc |
| 年份輸入錯誤（2205、1925、2105） | year |
| 價格多打一個 0 | price_wan（約 0.4%） |
| 重複列 | 25 列 |

**教學重點**：文字轉數值、分組補值（依年份估里程）、依群組判斷離群值、類別編碼。
價格本身呈右偏、且與車齡呈指數折舊關係：直接做線性回歸 R² ≈ 0.79，對 `price_wan` 取 log 後 R² ≈ 0.97，很適合示範「目標變數轉換」。

---

## 3. 零售交易紀錄 `ch3_retail_*.csv`

**情境**：連鎖零售會員一年（2025 年）的交易明細，想把會員分群以制定行銷策略。

### `ch3_retail_transactions_*.csv`（每列為一筆商品明細）

| 欄位 | 說明 |
|---|---|
| invoice_no | 發票號碼（`R` 開頭＝退貨，`N` 開頭＝非會員） |
| invoice_date | 交易日期 |
| member_id | 會員編號（非會員為空） |
| category | 商品類別（生鮮、零食飲料、日用品、美妝保養、3C家電、服飾） |
| quantity | 數量（退貨為負數） |
| unit_price | 單價（元） |
| channel | 通路（門市／線上） |
| amount | 金額＝quantity × unit_price（**僅 clean 版**） |

**raw 版刻意埋入的問題**：日期格式混用（`2025-03-05` 與 `2025/03/05`）、退貨列、非會員缺 member_id、單價為 0、通路寫法不一致（`Online`、`門市 `）、重複列。

### `ch3_retail_rfm.csv`（每列為一位會員，已彙整完成）

| 欄位 | 說明 |
|---|---|
| member_id | 會員編號 |
| recency_days | 最近一次消費距 2026-01-01 的天數（R） |
| frequency | 一年內消費次數（F） |
| monetary | 一年內消費總金額（M） |
| avg_basket | 平均每次消費金額 |
| online_ratio | 線上消費比例 |

**教學重點**：groupby 彙整、RFM 特徵工程、log 轉換＋標準化、手肘法與輪廓係數選 K。
資料中隱含 4 種會員型態；對 log(R, F, M) 標準化後做 K-means，輪廓係數在 K＝4 最高（約 0.48）。

---

## 4. 第五章 遊戲與自動駕駛示範資料（行為複製用）

以下三份資料由作者以「專家策略」實際操作 Gymnasium／HighwayEnv 環境收集而成，每一列代表遊戲中的一步。
資料中刻意混入一部分「帶有隨機操作的失誤回合」，讀者可依 `episode_return`（回合總得分）或 `crashed` 判斷示範品質。
收集程式見 `tools/collect_rl_datasets.py` 與 `tools/rl_experts.py`。

共通欄位：

| 欄位 | 說明 |
|---|---|
| episode | 回合編號 |
| step | 回合中的第幾步（從 0 開始） |
| action | 專家（或隨機操作）選擇的動作，**即模型要預測的目標** |
| reward | 該步獲得的獎勵 |
| episode_return | 該回合的總得分 |

### `ch5_cartpole_demos.csv`（5-3，28,413 筆，80 回合，其中 50 回合撐滿 500 步）

| 欄位 | 說明 |
|---|---|
| cart_position | 小車位置 |
| cart_velocity | 小車速度 |
| pole_angle | 桿子角度（弧度） |
| pole_angular_velocity | 桿子角速度 |
| action | 0：向左推、1：向右推 |

### `ch5_mountaincar_demos.csv`（5-4，23,872 筆，160 回合，其中 105 回合成功）

| 欄位 | 說明 |
|---|---|
| position | 小車位置（−1.2～0.6，≥ 0.5 即抵達山頂） |
| velocity | 小車速度 |
| action | 0：向左推、1：不推、2：向右推 |

得分 −200 代表 200 步內未抵達山頂（失敗）。

### `ch5_highway_demos.csv`（5-5，10,759 筆，400 回合，其中 75 回合撞車）

環境為 `highway-fast-v0`（3 線道、預設設定）。狀態為本車與最近 4 輛車的運動資訊（Kinematics），數值已由環境正規化。

| 欄位 | 說明 |
|---|---|
| ego_presence、car1～4_presence | 該車是否存在（本資料中皆為 1） |
| ego_x、ego_y | 本車在道路上的絕對位置（ego_y 表示所在車道） |
| ego_vx、ego_vy | 本車的縱向、橫向速度 |
| carN_dx、carN_dy | 第 N 輛鄰近車輛相對於本車的縱向、橫向距離 |
| carN_dvx、carN_dvy | 第 N 輛鄰近車輛相對於本車的縱向、橫向速度 |
| action | 0：左切、1：保持、2：右切、3：加速、4：減速 |
| crashed | 該回合是否以撞車結束 |

---

## 授權

本資料夾內之資料為作者自行模擬產生，版權屬《機器學習－從理論到實作攻略》作者所有，讀者可於學習、教學用途自由使用。
