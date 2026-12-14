# 可變字體軸 Variable Font Axes

手寫向量字形輪廓（H A R n a e o），不載入任何字體檔。以 OpenType `gvar` 式的 delta 內插模擬可變字體：每個字形有預設母版與 wght／wdth／opsz 三軸極端母版，所有母版點數與順序完全對應，任意軸座標的輪廓 = 預設輪廓 + Σ 正規化軸座標 × 該軸母版位移向量。

## 功能

- wght 100–900、wdth 50–125、opsz 8–144 三軸滑桿與預設組合（Thin／Black／Condensed Bold／Display Light／Caption）
- 軸座標正規化（預設 0、最小 −1、最大 +1，分段線性，OpenType 慣例）即時讀數
- 輪廓點與母版殘影顯示，呈現點對應關係；詞彙預覽以同軸座標逐字內插
- 主筆畫寬、advance、輪廓邊界即時量測；wght 軸自動掃描動畫
- `window.__app` 暴露 `normalizeAxis`、`interpolateGlyph`、`glyphBounds` 等純函數

## 免責聲明

非營利教育用途，教學示意模型。字形為手寫示意輪廓，非任何真實字體；內插數學為簡化教學版（無 tuple variation、avar、HVAR 等完整規格）。
