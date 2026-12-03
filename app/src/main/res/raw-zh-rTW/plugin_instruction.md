Paddle OCR (PP-OCRv6) 為 AutoJs6 指令碼辨識螢幕或圖片中的文字, 辨識在本機離線完成. 可以僅取得文字, 也可以同時取得每段文字的信賴度與位置, 用於尋找介面上的文字或讀取圖片內容.

### 開始使用

1. 確認 AutoJs6 外掛中心裡本外掛已啟用.
2. 在指令碼中呼叫 `ocr.paddle()` 辨識目前螢幕, 或呼叫 `ocr.paddle("圖片路徑")` 辨識圖片檔案, 範例見下文.

### 在指令碼中使用

辨識目前螢幕上的文字, 傳回文字陣列 (首次執行時會要求螢幕擷取權限):

```js
let texts = ocr.paddle();
console.log(texts);
```

辨識圖片檔案中的文字:

```js
let texts = ocr.paddle("./test.png");
console.log(texts);
```

需要信賴度與位置時改用 `detect`, 每項結果包含文字, 信賴度與矩形範圍:

```js
let results = ocr.paddle.detect("./test.png");
results
    .filter((o) => o.confidence >= 0.8)
    .forEach((o) => console.log(o.text, o.bounds));
```

- 本外掛有三個變體: Small (預設), Tiny (速度最快, 適合低階裝置), Medium (高精確度, 模型較大). 每個變體是一個獨立的外掛.
- 安裝了多個 Paddle OCR 外掛時, 預設使用的外掛可以在本外掛設定頁的 "變體優先順序" 中調整; 也可以在呼叫時指定, 例如 `ocr.paddle("./test.png", { variant: "v6", profile: "tiny" })`.

### 執行需求

- Android 8.0 或更高版本, AutoJs6 6.8.0 或更高版本.
- 辨識螢幕時需要允許 AutoJs6 擷取螢幕畫面.

更多用法 (辨識區域, 結果篩選等) 見 AutoJs6 文件的 [光學字元識別 (OCR)](https://supermonster003.github.io/AutoJs6-Documentation/#/ocr) 章節.
