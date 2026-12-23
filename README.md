# 海報輸出（poster-web）

單檔網頁海報編輯器：不用安裝、不用後端，開瀏覽器就能排海報，再用 A4／A3 分割列印貼成大海報，或直接存成 PDF。

線上版：<https://cormort.github.io/poster-web/>

## 功能

- **範本**：88 款，分 9 類（公部門／商號／學校／醫院／企業／活動／生活／橫幅）
- **分割列印**：可選紙張、張數、留邊與黏貼重疊，輸出時自動畫黏貼區與裁切線
- **文字**：多種字型（含免費網路字型）、外框、陰影、漸層字、文字框、彎曲（文字藝術師式）
- **形狀**：線條、外框、幾何、箭號、星形、圖說，可聯集／交集／減去
- **照片**：20 種裁切形狀、濾鏡、白邊、去白底、去背疊圖
- **QR 碼**：內建向量 QR 產生器（Versions 1–10），不連外
- **存檔**：自動存在瀏覽器（localStorage＋IndexedDB 放圖片），可匯出／匯入 `.poster.json`

## 部署

`index.html` 一個檔案就是整個網站，推到 `main` 之後由 GitHub Pages 直接服務，沒有建置步驟。

## 程式結構（index.html 內，依序）

| 區塊 | 內容 |
| --- | --- |
| `<style id="page">` | 列印時動態寫入 `@page{size:…}` |
| `<style>` | 全部樣式（面板、畫布、列印、形狀裁切） |
| `#bar` | 上方工具列與彈出面板 |
| `#panel` | 右側屬性面板（用 `data-kind` 切換顯示欄位） |
| `<script>` | 全部程式：版面計算 → 序列化 → 選取／拖曳 → 範本 → 填色 → 彎曲字 → 列印／匯出 |

## 新增一款範本

範本集中在 `TPLS`，一款長這樣：

```js
'名稱': [['p', 2, 2, 5, '#底標色'],            // 版面：[方向 p|l, 橫向張數, 縱向張數, 留邊mm, 底色]
  art(`<rect width="400" height="574" fill="#…"/>`),  // 底圖：內嵌 SVG，可刪可換
  [['標題', 6, 12, '#ffffff'], ...]],               // 文字：[內容, top%, 字級cqw, 顏色, 選項]
```

- **一定要同時加進 `TPL_CAT`**，否則會落到預設分類 `event`。
- 文字選項：`{ stroke: 1, font: '"Noto Serif TC",serif', rot: -6, left: 11, vert: 1, fill: '…', warp: 'arcUp', wa: 40 }`；
  沒給 `left` 就以估算字寬置中（全形 1em、半形 0.55em）。
- 橫幅類用 `['l', 4, 1, 5, '#…']`，底圖 `art(..., 1120, 200)`。
- 字級單位是 **cqw＝成品寬度的 1%**，所以同一組數字在 39cm 與 100cm 的成品上看起來一樣大。

### 新增範本後的驗收

文字的寬度是用字數估的，改字會跑掉，請實際量：

```js
// 套用範本後，檢查每個文字框都在海報內、且沒有互相重疊（旋轉文字的 bbox 重疊是誤判，看截圖確認）
[...document.querySelectorAll('#poster .text')].map(e => { const q = e.getBoundingClientRect(), p = document.getElementById('poster').getBoundingClientRect();
  return [e.textContent.slice(0,10), Math.round(q.left-p.left), Math.round(q.right-p.left), Math.round(p.width)]; })
```

驗收標準：`left >= 0`、`right <= width`，且截圖看過一次。

## 新增字型（Google Fonts）前要驗的兩件事

1. **是不是繁體字集**：`https://fonts.google.com/metadata/fonts` 抓下來，篩 `subsets` 含 `chinese-traditional` 的家族。
   只標 `chinese-simplified` 的（例如馬善政、ZCOOL 系列）在繁體字上會缺字——實測 30 個常用字就缺 17–18 個。
2. **缺不缺字**：用官方 `text=` 參數把字縮成子集，再用 fontTools 讀 cmap，就知道哪幾個字沒有：

```python
css = get("https://fonts.googleapis.com/css2?family=<Family>&text=" + quote(corpus))
font = TTFont(BytesIO(get(re.search(r"url\((https://[^)]+)\)", css).group(1))))
cmap = set().union(*(set(t.cmap) for t in font["cmap"].tables))
miss = "".join(c for c in corpus if ord(c) not in cmap)   # 空字串＝全都有
```

`text=` 一次送太多字會被截斷，分批（每批 100–120 字）送。語料直接拿 `index.html` 裡所有 CJK 字元最準（範本與介面用得到的字）。
日系的 Dela Gothic One／Potta One／Rampart One 就是在這一步刷掉的（缺「籲、囍」，其他字也零星缺）。

## 出處

「包浩斯幾何／瑞士網格／粗框快閃店／藍圖工作坊／和風茶會／蒸汽波之夜」的配色參考 [html-ppt-skill](https://github.com/lewislulu/html-ppt-skill)（MIT，© 2026 lewis），版面與插圖為重新繪製。

## 已踩過的坑

- **匯出 PNG／JPG 只認「本機安裝」的字型**：匯出走 SVG＋foreignObject，SVG 當圖片載入時不會載入外部字型，思源／霞鶩／粉圓／日系字都會退回系統字型。列印與存 PDF 不受影響。
- **`load()` 的 `data-*` 白名單是手寫的**：新增任何 `data-xxx` 屬性，除了寫入時自動保存以外，還要加進 `load()` 那個陣列，否則重新載入會掉。
- **形狀的 `src` 與文字框的 `--fg` 不存檔**：兩者都內含整張填色圖，存了幾張就會塞爆 localStorage；`data()` 會拿掉，`load()` 從 `data-*` 重畫。
- **匯出用的 CSS 是另一份字串**（`exportPosterImage()` 裡）：新增 `img[data-shape=…]` 或文字框樣式時要兩邊都改，不然匯出的圖跟畫面不一樣。
- **`tile()` 的黏貼重疊會被夾在可印區內**：重疊 ≥ 可印寬度時前進量變負數，成品尺寸會是負的（畫布消失）。
- **圖片只壓到 2400px**：`readImgUrl()` 匯入時就把大圖縮成 2400px 長邊（webp 90%），大尺寸輸出約 100dpi；要更高解析度得改這個上限。
- **IndexedDB 的圖片不會回收**：刪掉的圖仍留在 `poster-web-db`，長期使用會慢慢長大。
