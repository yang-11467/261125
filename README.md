# 作業 7 / Homework 7

> 圖片來源 / Image source：`作業7.png`

## 8-2

Given the following data for a gravity station:
<br>已知某重力測站的下列資料：

| 項目 Item | 數值 Value |
| --- | --- |
| 緯度 Latitude | 48.1195° N |
| 經度 Longitude | 12.1878° E |
| 高程 Elevation | 487.9 m |
| 觀測重力 Observed gravity | 980,717.39 mGal |

**a)** Calculate the:
<br>計算下列各項：

  i) theoretical gravity;
  <br>理論重力；

  ii) free air correction;
  <br>自由空氣修正；

  iii) Bouguer correction;
  <br>布蓋修正；

  iv) free air gravity anomaly; and
  <br>自由空氣重力異常；以及

  v) Bouguer gravity anomaly.
  <br>布蓋重力異常。

**b)** Suppose that the gravity station in (a) had exactly the same latitude, longitude and observed gravity, but it was located on the surface of the ocean, over a water depth of 487.9 m. Recompute the free-air and Bouguer gravity anomalies.
<br>假設 (a) 中的重力測站具有完全相同的緯度、經度與觀測重力，但該測站位於海面上，水深為 487.9 m。試重新計算自由空氣重力異常與布蓋重力異常。

---

# 作業內容說明 / Problem Overview

## 一、題目在做什麼 / What the Problem Is About

本題是**重力探勘（gravity surveying）的資料約化（data reduction）**練習：
給定一個陸地測站的緯度、經度、高程與實測重力值，要求把實測值經過一連串「修正」後，轉換成可與地下構造對比的**重力異常**。

This is an exercise in **gravity data reduction**. Given the latitude, longitude, elevation and observed gravity of a land station, the observed value must be reduced (corrected) step by step into a **gravity anomaly** that can be interpreted in terms of subsurface structure.

題目刻意安排 (b) 小題：同一個觀測重力值，但測站改成「海面上、下方有 487.9 m 深的水層」，用來突顯**修正項取決於測站所在環境（岩石 vs. 水）**，而非只看高程數字。Part (b) deliberately keeps the same observed gravity but places the station at sea level over a 487.9 m water layer, to show that the corrections depend on the **environment (rock vs. water)**, not merely on the elevation number.

## 二、解題流程 / Solution Workflow

1. **由緯度算理論重力** `g_th(φ)`：以參考橢球（GRS80 或 1980 IGF）的正常重力公式計算。
2. **算自由空氣修正** `FAC`：測站高程 h 造成重力隨高度衰減，需補回。
3. **算布蓋修正** `BC`：測站與基準面之間的岩層（或水層）質量造成的重力效應，需扣除。
4. **自由空氣異常**：`Δg_FA = g_obs − g_th + FAC`
5. **布蓋異常**：`Δg_B = g_obs − g_th + FAC − BC`
6. **(b) 小題**：測站移到海面 → 高程 h = 0 → `FAC = 0`；但海平面到海床之間為海水（`ρ_w = 1.03 g/cm³`）取代標準岩石（`ρ = 2.67 g/cm³`），造成質量虧損 `Δρ = 1.64 g/cm³`，因此標準海洋布蓋修正（水換岩模型）需**加回** `BC_marine = +2πG(ρ − ρ_w)d ≈ +33.55 mGal`。

1. Compute **theoretical (normal) gravity** `g_th(φ)` from the latitude using the normal-gravity formula of a reference ellipsoid (GRS80 or 1980 IGF).
2. Compute the **free-air correction** `FAC` to compensate for the gravity decrease with station elevation h.
3. Compute the **Bouguer correction** `BC` to remove the attraction of the rock slab between the station and the datum.
4. **Free-air anomaly**: `Δg_FA = g_obs − g_th + FAC`.
5. **Bouguer anomaly**: `Δg_B = g_obs − g_th + FAC − BC`.
6. **Part (b)**: station at sea surface → h = 0 → `FAC = 0`; the layer below is seawater (`ρ_w = 1.03 g/cm³`) replacing crustal rock (`ρ = 2.67 g/cm³`), so the standard marine Bouguer correction adds back the mass deficit `BC_marine = +2πG(ρ − ρ_w)d ≈ +33.55 mGal`.

## 三、會用到的公式 / Key Formulas

| 項目 Item | 公式 Formula | 說明 Notes |
| --- | --- | --- |
| 理論重力 Theoretical gravity | `γ = 978032.67715 (1 + 0.00193185265241 sin²φ) / √(1 − 0.00669437999013 sin²φ)` mGal | GRS80 正常重力；φ 為緯度 latitude |
| 自由空氣修正 Free-air correction | `FAC = 0.3086 h` mGal（h 以 m 計） | 常用近似值；精確式 `(0.3087691 − 0.0004398 sin²φ) h − 7.2125×10⁻⁸ h²` |
| 布蓋修正 Bouguer correction | `BC = 2πGρh = 0.04193 ρ h` mGal；海洋水換岩 `BC_marine = 0.04193 (ρ − ρ_w) d` | ρ 以 g/cm³、h 與 d 以 m 計；岩石 ρ = 2.67，海水 ρ_w = 1.03 |
| 自由空氣異常 Free-air anomaly | `Δg_FA = g_obs − g_th + FAC` | 也稱 Faye anomaly |
| 布蓋異常 Bouguer anomaly | 陸地 `Δg_B = Δg_FA − BC`；海洋 `Δg_B = Δg_FA + BC_marine` | 若已做地形修正則為 complete Bouguer anomaly |

常用常數 / Constants：`G = 6.674 × 10⁻¹¹ N·m²/kg²`、平均地殼密度 `ρ = 2.67 g/cm³`、海水密度 `ρ_w = 1.03 g/cm³`、`1 Gal = 1 cm/s² = 10³ mGal`。

## 四、參考計算結果 / Reference Results（供驗算）

| 項目 Item | (a) 陸地 Land | (b) 海面 Sea surface |
| --- | --- | --- |
| 理論重力 `g_th` (mGal) | 980,901.78（約 980,901.8） | 980,901.78（同緯度 same latitude） |
| 自由空氣修正 `FAC` (mGal) | +150.57（約 +150.6） | 0（h = 0） |
| 布蓋修正 `BC` (mGal) | 54.62（減項，ρ = 2.67） | +33.55（水換岩補回，Δρ = 2.67 − 1.03 = 1.64） |
| 自由空氣異常 `Δg_FA` (mGal) | −33.83（約 −33.8） | −184.39（約 −184.4） |
| 布蓋異常 `Δg_B` (mGal) | −88.45（約 −88.4） | −150.84（約 −150.8） |

> 補充：若部分教材／課程僅扣除海水板吸引力（`0.04193 × 1.03 × 487.9 = 21.07 mGal`）而不採水換岩模型，則 (b) 之結果為 `−205.46 mGal`；答題時請註明採用水換岩標準定義與假設。
> 數值隨採用的正常重力公式（GRS80 vs 1967 IGF）、密度與常數略有差異，答題時請標明所用公式與假設。
> Values vary slightly with the normal-gravity formula, densities and constants used; always state your formula and assumptions.

## 五、需要具備的相關知識 / Required Knowledge

### 1. 重力基本原理 / Fundamentals of Gravity
- 牛頓萬有引力、重力加速度 `g` 的定義與單位（Gal、mGal）；地表平均 `g ≈ 9.8 m/s² = 980,000 mGal`。
- 重力位（gravitational potential）、等位面（geoid）、參考橢球（reference ellipsoid）。

### 2. 地球重力場與緯度效應 / Earth's Gravity Field and Latitude Effect
- 地球自轉的離心力、橢球扁率（flattening）造成重力隨緯度變化：赤道最小、兩極最大。
- 正常重力公式（GRS80 / 1980 IGF / GRS67）與其係數意義。
- 為何「理論重力」只是緯度的函數，可作為比較基準。

### 3. 重力測量與資料約化 / Gravity Measurement and Data Reduction
- 絕對重力與相對重力測量、重力儀（gravimeter）、基準站與測線連結（base station / tie）。
- 儀器漂移修正（drift）、潮汐修正（tidal）、溫度與彈簧蠕變修正。
- 各項修正的物理意義與正負號方向（重要！）。

### 4. 高程修正：自由空氣與布蓋 / Elevation Corrections
- **自由空氣修正**：只考慮測站抬高後與基準面的距離，忽略中間物質；係數 ~0.3086 mGal/m。
- **布蓋修正**：把測站與基準面之間視為無限水平板（infinite slab），以 `2πGρh` 計算其重力效應。
- **地形修正（terrain correction）**：實際地形起伏造成的額外效應，永遠為正；加上後成為 complete Bouguer anomaly。
- 板狀近似（slab approximation）的適用條件與誤差。

### 5. 重力異常的意義與解釋 / Gravity Anomalies and Interpretation
- 自由空氣異常 vs. 布蓋異常的差異：前者保留高程效應與近地表密度變化，後者已移除水平板效應。
- 重力異常與地下密度對比（density contrast）的關係；正異常 / 負異常的地質意義。
- 為何需要區域場（regional）與殘餘場（residual）分離、向上延拓等技巧。

### 6. 海洋與水下重力 / Marine and Underwater Gravity
- 海面上測站：高程基準為海平面，`FAC = 0`；水面下的水層質量需以水密度做布蓋修正。
- 為何同一觀測值在陸地與海上會得到不同異常：**修正的是「測站到基準面之間介質」的質量效應**。
- 海水密度、水深與重力異常的關係；海底地形與沉積層的影響。

### 7. 數學與計算能力 / Mathematical Skills
- 三角函數與緯度換算（度 → rad）、`sin²φ` 的計算。
- 單位換算（m ↔ km、g/cm³ ↔ kg/m³、Gal ↔ mGal ↔ m/s²）。
- 有效位數與誤差傳遞：重力異常常需 0.1 mGal 等級精度。

### 8. 地球物理探勘整合 / Integration with Geophysical Exploration
- 重力法在石油、礦產、地下水、地熱與工程探勘中的應用。
- 與震測、磁力、電法等其他方法的綜合解釋。
- 密度模型建立（forward modeling）與反演（inversion）的基本概念。
