# 房市圖卡產生器

獨立靜態網站，保留兩種原始母版。所有輸入與圖卡產生均在瀏覽器內處理，不需登入。

## 使用
選擇母版，填姓名、電話、日期與核可編號，貼上以行政區分組的案源，按「產生圖卡」。可設定每張 4–6 筆，內容過多會自動分頁，支援逐張與全部 PNG 下載。

## 部署
Render Static Site：branch `main`、build command `true`、publish directory `public`。

## 母版
`public/assets/template-1.png` 與 `template-2.png` 為原始內嵌圖檔原封不動抽出。兩個 QR Code 指向不同社群，不可互換。

## 隱私
姓名、電話、核可編號僅保存在使用者瀏覽器 localStorage；無後端、無追蹤、無其他網站連接。
