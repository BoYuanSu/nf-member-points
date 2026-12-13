# NF MEMBER 快速閱覽集點工具

一個純前端的 NF MEMBER MOVIE / RADIO 快速閱覽與集點進度工具。

## 功能

- 整合 724 筆內容：619 部 MOVIE 與 105 集 RADIO
- 顯示已點選進度、預估累積點數與完成率
- 支援類別、子分類、標題搜尋與已/未點選篩選
- 可一次開啟多筆未點選連結
- 可複製未點選網址、匯出或匯入點選紀錄
- 點選紀錄自動儲存在瀏覽器的 `localStorage`
- 支援按 `N` 開啟下一筆未點選內容
- 採用響應式版面，支援桌面與手機瀏覽

## 使用方式

直接開啟 `index.html`，或透過 GitHub Pages 發佈後使用。

## GitHub Pages

在儲存庫設定中開啟 GitHub Pages：

1. 前往 `Settings` → `Pages`
2. **Source** 選擇 `Deploy from a branch`
3. **Branch** 選擇 `main`
4. **Folder** 選擇 `/(root)`

儲存後，頁面會由 GitHub Pages 提供；此儲存庫目前預期網址為：

`https://boyuansu.github.io/nf-member-points/index.html`

## 資料與紀錄

- 所有內容清單與介面邏輯都包含在 `index.html`
- 點選紀錄只儲存在使用者目前的瀏覽器，不會上傳或同步
- 匯出的紀錄為 JSON 陣列，可透過「匯入紀錄」按鈕恢復
- 清除瀏覽器網站資料或使用無痕模式可能會造成紀錄遺失
