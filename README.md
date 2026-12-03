# 卓穎與卓枕的星光書屋

女孩與小貓的英文閱讀童話冒險 —— 單檔 HTML 互動遊戲。

## 線上遊玩

**https://cathychiocc.github.io/zhuozhen-storybook/**

由 GitHub Pages 託管，推送 `main` 分支後約 1 分鐘自動更新。

## 專案結構

```
index.html      單檔應用（Tailwind CDN + Font Awesome，所有圖片以 base64 內嵌）
assets/         原始素材（地圖、場景、卓枕四表情、旅途小貓朋友插畫）
設計規格.md      完整設計規格
```

> `index.html` 已把圖片全部內嵌成 base64，所以整個站只要這一個檔案就能跑，
> `assets/` 僅作為素材備份，不影響部署。

## 功能

- 沉浸式大地圖主頁：森林 / 字典 / 花園 / 列車 / 高塔 / 小屋，點圖案才進入子場景
- 找卓枕玩：撫摸、餵食、逗貓棒、叫名字、拍照、四種表情（趴著 / 打哈欠 / 翻肚 / 大笑）
- 星願衣櫥：小貓本體、服裝披風、頭飾花環、隨身配件、房間地墊，配件以 SVG 圖層真實穿在貓身上
- 五大挑戰：故事書庫、雙語字典、單詞庫、外部書庫、AI 命題診斷
- 時光相簿：合照牆 + 旅途遇見的小貓朋友插畫

## 本機預覽

直接用瀏覽器打開 `index.html` 即可，無需建置。

## 部署到 GitHub Pages

1. 建立倉庫並推上 `main` 分支
2. Settings → Pages → Source 選 `Deploy from a branch` → 分支 `main`、目錄 `/ (root)`
3. 等 1–2 分鐘，網址即為 `https://<帳號>.github.io/<倉庫名>/`

`.nojekyll` 已包含在內，避免 GitHub 的 Jekyll 處理忽略底線開頭的檔案。

## 授權

個人學習與教學用途。
