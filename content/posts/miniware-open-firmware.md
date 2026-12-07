---
title: "焊接工具解放計畫 — Miniware 烙鐵開源韌體全面升級"
date: 2026-12-07
draft: false
tags: ["Miniware", "開源韌體", "焊接", "STM32", "Web Bluetooth", "IronOS", "OpenWare"]
categories: ["專案推薦"]
description: "Miniware 硬體不錯但韌體很爛？OpenWare 從零重寫 TS1C 與 MHP50 韌體，解鎖 5V 充電、G-code 回焊、Web Bluetooth 遙控，還能在瀏覽器裡先試玩。"
---

## 前言

買了一把 Miniware 的無線烙鐵，硬體手感不錯，拿起來有份量，放下去有底座——但用了三天你就會開始罵韌體。

5V 充電器插上去不會充電（原廠堅持要 30W PD 才給你充）、加熱板的回焊 profile 只有六個數字可以調、手機 app 連不上因為它只認自家基地台的私有協議。花了兩千塊買的工具，被軟體鎖成半殘。

這正是 OpenWare 專案存在的理由：**硬體很好，韌體重寫就好。**

## 專案概述

[OpenWare](https://hackaday.io/project/207548-openware-open-firmware-for-miniware-tools) 是開發者 Vladislav Zaytsev 從零撰寫的開源韌體，目前支援兩款 Miniware 裝置：

| 裝置 | MCU | 功能定位 |
|------|-----|----------|
| **TS1C** 無線烙鐵（基地台 + 手柄） | WCH CH579M (Cortex-M0 + BLE 4.2) × 2 | 超級電容無線焊接 |
| **MHP50** 迷你加熱板 | WCH CH32F208 (Cortex-M3 + BLE) | 50×50mm 回焊加熱 |

兩個韌體都是 MIT 授權，完全從頭寫起，不是在原廠韌體上面 patch。

### 安裝方式

最優雅的部分：**刷韌體就像複製檔案一樣簡單。**

1. 按住按鈕插上 USB，裝置會出現一個磁碟（`TS1C_DFU` 或 `MHP50_DFU`）
2. 把 `.hex` 檔拖進去
3. 等它變成 `.rdy` 就完成了

要回到原廠韌體？用 Miniware 官方的 updater 就行，OpenWare 從不覆寫原廠 bootloader 區域。**零風險嘗試。**

### 瀏覽器模擬器

不想刷就先試：兩款裝置都有 [WebAssembly 模擬器](https://openware-project.github.io/openware-ts1c/emulator/)，在瀏覽器裡就能操作完整的韌體介面，連 Web Bluetooth 手機 app 也有 demo 模式可以玩。

## 技術亮點

### TS1C 無線烙鐵：5V 也能充

原廠韌體的最大痛點：**沒有 30W PD 合約就不充電。** 你的 5V/2A 行動電源？不行。你的 MacBook 充電器只給 9V？也不行。

OpenWare 的做法：

- **5V 充電器**：讀取 CC 線上的電流廣告值（例如 USB-A 的 2A），以 5V × 1.9A 充電，約 8 分鐘從 2.6V 充到 4.1V
- **9-12V PD**：不再堅持要最高電壓的 PDO，而是選功率最大的——9V/2A（18W）也照吃
- **直接加熱**：9-12V 輸入時可以直接從 USB 線供電加熱，不需要先充超級電容

一個韌體改動，讓你的烙鐵從「只能在工作台用」變成「任何 USB 插座旁都能焊」。

### TS1C 智慧休眠

原廠：放回底座就一直加熱到你手動關。

OpenWare：

1. **放回底座** → 維持預熱溫度
2. **閒置 10 分鐘** → 降到 Idle Temp（預設 150°C）
3. **閒置 30 分鐘** → 完全休眠（加熱關閉、螢幕熄滅、LED 熄滅，底座繼續充電）
4. **拿起烙鐵** → 自動喚醒並開始加熱

不需要按任何按鈕，放下就休息，拿起就工作。

### MHP50 加熱板：G-code 回焊

原廠的回焊 profile 只有六個數字：升溫、保溫、焊接，然後冷卻到 40°C。一個 phase 只要板溫超過目標就算結束，沒有 timeout，沒有容錯。

OpenWare 把回焊 profile 變成 `.gcode` 文字檔：

```
; 無鉛回焊 profile
G1 T150 S60 D5   ; 60 秒升到 150°C，容差 ±5°C
G1 T200 S30 D3   ; 30 秒升到 200°C
G1 T250 S15 D2   ; 15 秒升到 250°C（峰值）
G1 T150 S30      ; 30 秒降到 150°C
M106             ; 開風扇加速冷卻
```

- 最多 16 個 profile，存在加熱板自己的 USB 磁碟裡
- 每個步驟可以設定時間、溫度容差、穩定時間
- 可以控制風扇、RGB LED、蜂鳴器
- 如果某步驟無法達到目標溫度，會明確告訴你是哪一步失敗
- `RUNLOG.TXT` 記錄每秒的板溫、設定值、輸出功率——完整的製程日誌

### Web Bluetooth 遙控

兩款裝置都支援 Web Bluetooth，手機瀏覽器就能當遙控器：

- **TS1C**：手機 app 可以完全取代基地台，顯示溫度、調整設定、查看遙測數據
- **MHP50**：即時監控加熱曲線
- 通訊協議從原本的私有二進位格式改為 SCPI 風格的文字協議，方便除錯和擴展

### USB PD 智慧管理（MHP50）

原廠在開機時只協商一次 PD，之後插上 DC 電源也不會切換。OpenWare 每秒重新檢查輸入源，DC 插頭後插也能即時切換，不需要重新啟動。

功率上限設為 20V（標準 PD 上限），刻意不支援 EPR（Extended Power Range）——因為 100W 已經超過 DC 插座額定的 90W，安全第一。

## 與 IronOS 的比較

提到 Miniware 開源韌體，不能不提 [IronOS](https://github.com/Ralim/IronOS)——8.5k GitHub stars、3,487 commits、支援 30+ 語言的老牌專案。

| | IronOS | OpenWare |
|---|--------|----------|
| **支援裝置** | TS100、TS80/TS80P、Pinecil 等有線烙鐵 | TS1C 無線烙鐵、MHP50 加熱板 |
| **授權** | GPL-3.0 | MIT |
| **成熟度** | 非常成熟，數千用戶 | 早期階段，作者自用 |
| **重疊** | 目前無 | 目前無 |

兩個專案目前**完全不重疊**——IronOS 專注有線烙鐵，OpenWare 專注無線烙鐵和加熱板。如果你有 TS100 或 Pinecil，IronOS 是首選；如果你有 TS1C 或 MHP50，OpenWare 是目前唯一的開源選項。

## 心得與延伸

### 為什麼這件事重要

焊接工具是 maker 的基本工具，但「基本」不代表不需要好的軟體。原廠韌體的人為限制——不讓 5V 充電、不讓手機直連、回焊 profile 只有六個數字——這些都不是硬體限制，是軟體選擇。

OpenWare 證明了一件事：**當硬體足夠好，社群可以讓軟體更好。** WCH 的 CH579M 和 CH32F208 都是相對冷門的 MCU，但 Vladislav 還是從零逆向了硬體、寫出了完整的韌體、做出了瀏覽器模擬器。這種「硬體很好所以值得花時間解放它」的精神，正是開源硬體社群最迷人的地方。

### 可以延伸的方向

- **溫度曲線記錄**：MHP50 的 RUNLOG.TXT 已經記錄每秒數據，加上 Python 腳本就能畫出完整的回焊曲線圖
- **自動化測試**：Web Bluetooth + SCPI 協議 = 可以寫腳本自動控制加熱板，適合需要重複製程的小量生產
- **其他 Miniware 裝置**：專案頁面提到還有其他裝置在移植清單上，未來可能支援更多工具

### 風險提示

專案目前標記為 **early stage**，作者明確表示「在作者的板子上可以跑，使用風險自負」。好消息是隨時可以刷回原廠韌體，壞消息是如果你的板子硬體版本不同，可能需要自己除錯。

## 參考資料

- [Hackaday 原文報導](https://hackaday.com/2026/12/06/open-firmware-for-miniware-soldering-gear/)
- [OpenWare 專案頁面（Hackaday.io）](https://hackaday.io/project/207548-openware-open-firmware-for-miniware-tools)
- [openware-ts1c GitHub（TS1C 韌體）](https://github.com/openware-project/openware-ts1c)
- [openware-mhp50 GitHub（MHP50 韌體）](https://github.com/openware-project/openware-mhp50)
- [IronOS GitHub（TS100/TS80/Pinecil 韌體）](https://github.com/Ralim/IronOS)
- [TS1C 瀏覽器模擬器](https://openware-project.github.io/openware-ts1c/emulator/)
- [MHP50 瀏覽器模擬器](https://openware-project.github.io/openware-mhp50/emulator/)
