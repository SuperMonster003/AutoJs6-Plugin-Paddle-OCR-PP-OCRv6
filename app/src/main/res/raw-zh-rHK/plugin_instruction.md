Paddle OCR (PP-OCRv6) 為 AutoJs6 腳本識別螢幕或圖片中的文字, 識別在本機離線完成. 可以僅取得文字, 也可以同時取得每段文字的置信度與位置, 用於尋找介面上的文字或讀取圖片內容.

### 開始使用

1. 確認 AutoJs6 插件中心裏本插件已啟用.
2. 在腳本中調用 `ocr.paddle()` 識別目前螢幕, 或調用 `ocr.paddle("圖片路徑")` 識別圖片檔案, 範例見下文.

### 在腳本中使用

識別目前螢幕上的文字, 傳回文字陣列 (首次運行時會請求截圖權限):

```js
let texts = ocr.paddle();
console.log(texts);
```

識別圖片檔案中的文字:

```js
let texts = ocr.paddle("./test.png");
console.log(texts);
```

需要置信度與位置時改用 `detect`, 每項結果包含文字, 置信度與矩形範圍:

```js
let results = ocr.paddle.detect("./test.png");
results
    .filter((o) => o.confidence >= 0.8)
    .forEach((o) => console.log(o.text, o.bounds));
```

- 本插件有三個變體: Small (默認), Tiny (速度最快, 適合低階裝置), Medium (高精度, 模型較大). 每個變體是一個獨立的插件.
- 安裝了多個 Paddle OCR 插件時, 默認使用的插件可以在本插件設定頁的 "變體優先級" 中調整; 也可以在調用時指定, 例如 `ocr.paddle("./test.png", { variant: "v6", profile: "tiny" })`.

### 運行要求

- Android 8.0 或更高版本, AutoJs6 6.8.0 或更高版本.
- 識別螢幕時需要允許 AutoJs6 截圖.

更多用法 (識別區域, 結果篩選等) 見 AutoJs6 文檔的 [光學字符識別 (OCR)](https://supermonster003.github.io/AutoJs6-Documentation/#/ocr) 章節.
