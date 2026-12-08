# DOWN — 老朋友下樓梯

<img src="assets/icon-512.png" width="128" alt="老朋友下樓梯 App 圖示">

一款「下樓梯」類型的網頁小遊戲：平台不斷往上升，左右移動讓小礦工落到下方的平台，避開頂端尖刺，看能下到地下幾階。

單一 `index.html`，不需安裝、不需網路，用瀏覽器直接開啟即可遊玩（手機也可以）。

## 玩法

- 被平台推到頂端尖刺：扣血，並穿過腳下平台往下掉
- 彈簧彈跳高度不會超過上一個台階（最高到上一層平台下方一點點）
- 被彈簧彈到頂端尖刺：不會掉下去，會一直來回彈、一直扣血
- 掉出畫面底部：直接出局
- 每踩上一塊新的平台回復 1 點生命；尖刺平台不回血；彈簧每彈一下都回血
- 每往下 20 階，平台上升速度加快一次

平台種類：一般、尖刺、輸送帶（左／右）、彈簧、翻板。

## 操作

| | 按鍵 |
|---|---|
| 1 人 | ← → 或 A D |
| 2 人 | P1：A D　P2：← → |
| 進入選單 | 開場自動示範時，點擊畫面或按任意鍵 |
| 開始／重來 | Enter 或 Space |
| 暫停 | P 或 Esc |
| 靜音 | M |
| 手機 | 畫面下方的方向按鈕 |

## 難度

生命 10、左右移動速度 200、尖刺扣 4 血（三種難度共用）。

| | 平台上升速度 | 彈簧 | 輸送帶 | 尖刺平台 | 平台間距 | 翻板 |
|---|---|---|---|---|---|---|
| 簡單 | 100 | 12% | 12% | 15% | 75 | 12% |
| 困難 | 130 | 15% | 15% | 18% | 85 | 15% |
| 地獄 | 160 | 18% | 18% | 21% | 95 | 18% |

每往下 20 階平台上升速度 +10（上限 300）。選單的「平台上升倍率」滑桿（0.5×–2.0×）只影響平台上升速度，不影響人物移動。「自訂」可在進階設定裡調整所有參數。

## Android App（APK）

每次推送到 `main`，GitHub Actions 會自動打包 APK 並發布到 [Releases](https://github.com/AlgerLo-ai/DOWN/releases/latest)。

- 下載：<https://github.com/AlgerLo-ai/DOWN/releases/latest/download/LaoPengYouXiaLouTi.apk>
- 手機打開下載的 APK 安裝；第一次需允許「安裝未知來源的應用程式」。新版可直接覆蓋安裝。
- App 圖示與啟動畫面由遊戲本身的繪圖程式產生（`assets/icon-1024.png` 可用於 Google Play 商店）。
- 用 [Capacitor](https://capacitorjs.com/) 把 `index.html` 包成 App，設定在 `capacitor.config.json` 與 `android/`。

### Google AdMob 廣告位

App 畫面最下方固定留一條橫幅廣告位（網頁版網址加 `?ad` 可預覽位置）。目前用的是 Google 官方**測試** ID，換成自己的要改兩處：

| 項目 | 位置 |
|---|---|
| 應用程式 ID（`ca-app-pub-…~…`） | `android/app/src/main/res/values/strings.xml` 的 `admob_app_id` |
| 橫幅廣告單元 ID（`ca-app-pub-…/…`） | `index.html` 的 `ADMOB.bannerId`，並把 `ADMOB.testing` 改成 `false` |

> `android/app/sideload.keystore` 是側載測試用的簽章，公開在 repo 裡；要上架 Google Play 請另外建立正式金鑰並用 App Bundle（AAB）上傳。
