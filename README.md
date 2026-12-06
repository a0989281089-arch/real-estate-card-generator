# 房市圖卡產生器

公開網址：https://real-estate-card-generator.onrender.com/

獨立 Render 靜態網站；無後端、無登入、無外部程式與其他網站依賴。資料只在瀏覽器內處理，姓名、電話與核可編號保存在 localStorage。

## 使用
選擇母版，填寫姓名、電話、日期，並選擇核可編號「自行填寫」、「不顯示編號」或「沿用母版舊編號」，貼上以行政區分組的案源，再按「產生圖卡」。每張可選 4–20 筆上限（預設 8 筆，參考圖比例）；版面高度不足時仍會自動提早分頁，長文字換行與高度分頁；支援逐張與全部 PNG 下載。獨立的「（↑多戶可選）」等備註會接在前一筆有效案源後；12、15、20 筆選項會採用較緊湊版面，總案源數不受每張上限限制。

## 原始母版與 QR Code
兩張原始內嵌圖片原封不動抽出至 public/assets/template-1.png 與 template-2.png。
第一款原 QR 無法辨識，經使用者提供專屬 LINE 社群網址後，使用 qr-template-1.png 在輸出上覆蓋修復。第二款 QR 維持原始內容，兩款不可互換。

## 部署
GitHub main 自動部署至 Render Static Site。Build command: true；publish directory: public。
詳見 PROJECT_STATUS.md。
