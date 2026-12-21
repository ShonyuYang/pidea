---
title: "自製電子顯微鏡的電子源 — 在家把鎢絲燒到噴電子"
date: 2026-12-21
draft: false
tags: ["SEM", "真空", "電子槍", "熱離子發射", "鎢絲", "Raspberry Pi Pico", "Rust", "開源"]
categories: ["專案推薦"]
description: "一個軟體工程師決定在家造掃描式電子顯微鏡，第一步是搞定真空，第二步是讓鎢絲吐出電子——這比想像中難多了。"
---

## 前言

光學顯微鏡的解析度受限於可見光波長（約 400–700 nm），想看更小的東西，就得換一種「光」——電子束。電子的等效波長比可見光短上萬倍，理論上可以看到原子層級的細節。這就是掃描式電子顯微鏡（SEM）的基本原理。

聽起來很高端？原理其實只有三件事：**真空、電子源、感測器**。但魔鬼全在細節裡。軟體工程師 [Chris Doble](https://github.com/chrisdoble) 決定在家從零打造一台開源 SEM，最新一集影片記錄了最關鍵的零件——電子源的自製過程，結果發現「讓鎢絲好好吐電子」這件事，遠比想像中困難。

## 專案概述

### 整體路線圖

Chris 的 SEM 專案拆成幾個階段，每一步都是獨立的工程挑戰：

| 階段 | 內容 | 狀態 |
|------|------|------|
| 🔧 真空系統 | 旋片泵 + 渦輪分子泵，達到 10⁻⁶ mbar | ✅ 完成 |
| 🎛️ 真空控制器 | RPi Pico 2 + Rust 韌體，統一介面 | ✅ 完成 |
| 💡 電子源 | 鎢絲熱離子發射，特性量測 | 🔄 進行中 |
| 🔭 電子透鏡 | 靜電或電磁聚焦 | ⏳ 規劃中 |
| 📡 偵測器 | Everhart-Thornley 二次電子偵測器 | ⏳ 規劃中 |
| 🖥️ 成像 | 掃描控制 + 電腦成像 | ⏳ 規劃中 |

### 真空系統：花錢解決的第一關

SEM 需要極高真空（至少 10⁻⁵ mbar），否則電子會被空氣分子散射。Chris 的真空系統分兩級：

- **粗抽**：旋片式機械泵，從大氣壓抽到約 10⁻³ mbar
- **精抽**：Pfeiffer TMH 071 P 渦輪分子泵，從 18 mbar 一路抽到 10⁻⁷ mbar
- **量測**：Edwards WRG-S 寬域壓力計，涵蓋整個壓力範圍

為了統一控制這些設備（壓力計走 RS-232、渦輪泵走 RS-485），Chris 設計了一塊自製 PCB，核心是 **Raspberry Pi Pico 2**，韌體用 **Rust** 撰寫，透過 USB 提供單一介面給主機電腦。實測壓力達到 10⁻⁶ mbar，而且還在繼續下降。

### 電子源：這集的主角

電子源的原理是**熱離子發射（thermionic emission）**——把金屬加熱到夠高的溫度，表面電子獲得足夠動能，就能克服功函數（work function）逃逸出來。

用的是現成的鎢絲燈絲（tungsten filament），外觀就像白熾燈泡裡的那根線。但目的不是照亮真空腔——而是讓它噴出電子。

## 技術亮點

### 熱離子發射的物理

電子逃逸的行為由 **Richardson-Dushman 方程式**描述：

```
J = A × T² × exp(-φ / kT)
```

其中：
- **J**：電流密度（A/m²）
- **A**：Richardson 常數（鎢約 60–120 A/cm²K²）
- **T**：絕對溫度（K）
- **φ**：功函數（鎢約 4.5 eV）
- **k**：波茲曼常數

鎢的功函數 4.5 eV 意味著需要加熱到約 **2,500–2,700 K** 才能獲得有意義的發射電流。這個溫度已經接近鎢的熔點（3,422°C），所以操作窗口其實很窄。

### 四線式真空量測的巧思

要控制發射電流，首先得知道燈絲溫度。Chris 的做法是透過量測電阻來推算溫度（電阻隨溫度變化）。但這裡有個兩難：

- 量測電阻需要通電流
- 通電流會加熱燈絲
- 加熱後的電阻就不是「冷態」電阻了

解法是設計了**四個饋通接頭（feedthrough）**，使用四線式量測法（Kelvin sensing），用極小的量測電流精確讀取電阻值，避免量測本身對燈絲造成加熱。整套系統搭配 Rigol DHO-814 示波器和 DP-932E 電源供應器，透過 USB TMC 協定自動化控制。

### 不均勻加熱的殘酷現實

理論很美好，現實很骨感。Chris 發現鎢絲的加熱**極度不均勻**——中間最熱、兩端較冷，這導致：

- 電阻值是整根燈絲的平均值，無法代表任何一個點的溫度
- 溫度與電阻的對應關係變成「傻瓜的差事」（a fool's errand）
- 光學測溫（pyrometry）也因為面積太大而不可靠

Hackaday 留言區的討論相當精彩——有人建議用光譜擬合黑體曲線，有人提到商用 SEM 燈絲之所以做得很小，正是為了避免這個問題。最終 Chris 決定在下一集直接用**探針量測發射電流**，繞過溫度量測這個坑。

### 電子槍的完整架構

在實際的 SEM 中，電子源只是電子槍的一部分。完整的電子槍還包括：

| 元件 | 功能 |
|------|------|
| **陰極（鎢絲）** | 熱離子發射產生電子 |
| **Wehnelt 圓筒** | 負偏壓聚焦，形成交叉點（crossover） |
| **萃取電極** | 加速電子形成束流 |
| **陽極** | 最終加速，典型 1–30 kV |

Wehnelt 圓筒施加負偏壓，讓電子束收斂成一個直徑約 25–100 μm 的虛擬點光源（crossover），這個點就是後續電磁透鏡的「物」。

### 鎢絲 vs LaB₆：材料選擇

留言區有資深 SEM 操作員分享經驗，值得記錄：

| 特性 | 鎢絲（W） | 六硼化鑭（LaB₆） |
|------|-----------|-----------------|
| 功函數 | ~4.5 eV | ~2.7 eV |
| 工作溫度 | ~2,700 K | ~1,800 K |
| 亮度 | 較低 | 高 5–10× |
| 壽命 | 40–100 hr | 500–1,000 hr |
| 真空需求 | 10⁻⁵ mbar | 10⁻⁷ mbar |
| 價格 | ~$5–15 | ~$200–500 |
| 一致性 | 差異大，需挑選 | 穩定 |

Chris 選擇鎢絲是合理的起步——便宜、容易取得、真空要求較低。但如果專案持續推進，LaB₆ 會是明顯的升級路線。

### X 射線安全：不可忽視的風險

留言區另一個重要討論是輻射安全。當電子被高壓加速後撞擊金屬表面，會產生**制動輻射（Bremsstrahlung）**，也就是 X 射線：

- 低於幾 kV：X 射線劑量可忽略
- 15–30 kV（典型 SEM 操作電壓）：需要注意屏蔽
- 80 kV 以上：鋁殼不夠，需要鉛屏蔽

有經驗的物理學家在留言中強調：「說 80 kV 以下不用擔心」是危險的過度簡化。醫學影像用 28 kV 就能穿透 4 cm 軟組織。**DIY SEM 必須認真對待輻射防護**，包括劑量計監測和適當屏蔽。

## 心得與延伸

### 為什麼這個專案值得關注

這不是一個「週末就能完成」的專案。Chris 的 SEM 計畫展示了幾件事：

1. **開源硬科學儀器是可能的**：所有設計檔案、韌體原始碼、甚至電子槍模擬器都公開在 GitHub 上
2. **軟體工程技能可以遷移**：Rust 韌體、USB TMC 協定實作、自動化量測——這些都是軟體工程師的強項
3. **失敗也是內容**：鎢絲不均勻加熱的問題、電阻測溫的死胡同，這些「走錯路」的紀錄比成功更有教育價值

### 站在巨人的肩膀上

Chris 的專案受到 [Ben Krasnow](https://makezine.com/article/science/my-scanning-electron-microscope/) 的啟發。Ben 在 2012 年就在家造出了能用的 SEM，證明這件事「是可能的」。另一位高中生 [Rafael Vogler](https://hackaday.io/project/206273-diy-scanning-electron-microscope) 也正在用不到 $5,000 的預算挑戰同樣的目標，他採用的是擴散泵而非渦輪分子泵，走的是另一條技術路線。

### 預估成本

| 項目 | 估計費用 |
|------|---------|
| 旋片式機械泵（二手） | $200–500 |
| 渦輪分子泵（二手） | $500–2,000 |
| 壓力計 + 控制器 | $200–500 |
| 真空腔體 + 饋通接頭 | $300–800 |
| 鎢絲燈絲（一包） | $10–30 |
| RPi Pico 2 + 自製 PCB | $20–50 |
| 電源供應器 + 示波器 | $500–1,500 |
| **合計** | **$1,730–5,380** |

這還不包括後續的電磁透鏡和偵測器。完整 SEM 的 DIY 成本大約在 $3,000–8,000 之間，對比商用入門款的 $75,000+，依然是極具吸引力的價格。

### 延伸方向

- **碳奈米管陰極**：2025 年發表的論文展示了用光熱離子碳奈米管陰極（photothermionic CNT cathode）打造低成本緊湊型電子顯微鏡的可能性
- **場發射電子槍（FEG）**：比熱離子源亮度高 1,000×，但需要超高真空（10⁻⁹ mbar）
- **桌上型 SEM**：近年商用桌上型 SEM（如 Phenom、Hitachi TM 系列）已降到 $30,000–50,000，開源版本有機會再壓低一個數量級

## 參考資料

- 🔗 原文報導：[Making An Electron Source For Your DIY Electron Microscope — Hackaday](https://hackaday.com/2026/12/19/making-an-electron-source-for-your-diy-electron-microscope/)
- 📺 影片：[My homemade electron microscope is cooking itself — YouTube](https://www.youtube.com/watch?v=EbzX-lcJhhA)
- 📺 真空系統影片：[Reaching 10⁻⁶ mbar for my homemade electron microscope — YouTube](https://www.youtube.com/watch?v=Ku04_mVZx_E)
- 💻 GitHub Repo：[chrisdoble/scanning-electron-microscope](https://github.com/chrisdoble/scanning-electron-microscope)
- 🔗 真空控制器報導：[A High-Vacuum Controller For An Eventual Electron Microscope — Hackaday](https://hackaday.com/2026/06/02/a-high-vacuum-controller-for-an-eventual-electron-microscope/)
- 🔗 Ben Krasnow 的 DIY SEM：[My Scanning Electron Microscope — Make:](https://makezine.com/article/science/my-scanning-electron-microscope/)
