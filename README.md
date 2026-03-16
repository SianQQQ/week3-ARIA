# ARIA — Assessing River Inundation risk for shelters in Taiwan

河川洪災避難所風險評估：利用河川圖資建立三級警戒緩衝區，結合消防署避難收容所資料，評估各行政區避難所洪災風險與收容量缺口。

## 分析流程

1. **資料載入**：OSM 河川中心線、消防署避難所 CSV、TGOS 鄉鎮界
2. **三級緩衝區**：在 EPSG:3826 下對河川建立 500m / 1000m / 2000m 緩衝區
3. **空間分析**：`gpd.sjoin()` 標記各避難所風險等級（高/中/低/安全）
4. **缺口分析**：按鄉鎮統計風險避難所數量與收容量
5. **視覺化**：互動地圖（Folium + MarkerCluster）+ Top 10 長條圖

## 資料來源

| 資料 | 來源 | 格式 |
|------|------|------|
| 河川中心線 | OpenStreetMap Overpass API | GeoPackage |
| 避難收容處所 | 內政部消防署 (data.gov.tw #73242) | CSV |
| 鄉鎮市區界 | 國土測繪中心 TGOS (data.gov.tw #7441) | Shapefile |

> **Note**: 水利署「河川區域」polygon 圖資僅提供互動式下載（gic.wra.gov.tw），無公開 API。本分析改用 OSM 河川中心線，以 `.buffer()` 建立近似河川影響範圍。

## 輸出檔案

- `ARIA.ipynb` — 完整分析 Notebook
- `shelter_risk_audit.json` — 避難所風險評估 JSON
- `risk_map.png` — Top 10 風險行政區長條圖

## 環境

```
geopandas, folium, mapclassify, python-dotenv, matplotlib
```

緩衝距離透過 `.env` 設定：`BUFFER_HIGH=500`, `BUFFER_MED=1000`, `BUFFER_LOW=2000`

---

## AI 診斷日誌

### 資料取得

- **問題**：水利署 GIS 平台（gic.wra.gov.tw）的河川區域 shapefile 無法透過 API 直接下載，嘗試了多個 endpoint（`/SHP/474.zip`, `/RIVER_AREA.zip`, WFS endpoints）均返回 HTML 錯誤頁面或 404。
- **解法**：改用 OSM Overpass API 下載台灣河川 relation（782 條），轉為 GeoPackage 後在 EPSG:3826 下 buffer。

### 效能優化

- **問題**：初版先 `unary_union()` 再 `.buffer()` 在 782 條河川上超過 300 秒 timeout。
- **解法**：(1) `.simplify(tolerance=10)` 簡化幾何 (2) 改為先個別 buffer 再 union，大幅降低運算時間。

### Folium 渲染

- **問題**：~5900 個避難所 marker 直接渲染導致地圖卡頓。
- **解法**：(1) 緩衝區幾何 `.simplify(50)` (2) 使用 `MarkerCluster` 分群顯示。

### 資料清理

- 原始 CSV 5973 筆 → 清理後 5888 筆（移除座標為 0/null 或超出台灣範圍的記錄）
- 部分避難所缺地址欄位，以空字串取代 NaN
