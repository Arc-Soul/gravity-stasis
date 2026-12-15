# 重力停滯 Gravity Stasis

在漂浮的隕石之間跳躍，趕在 Boss 的光速攻擊打碎你腳下的石塊之前，找到下一個落腳處。
一款用 Three.js 製作、直接在瀏覽器裡玩的 Boss 戰原型。

Leap between floating meteor rocks and find your next footing before the boss's light-speed
attack shatters the rock you're standing on. A browser boss-fight prototype built with Three.js.

![戰鬥畫面](screenshot-battle.png)

## 怎麼玩 / How to play

| 操作 | 說明 |
| --- | --- |
| 左鍵 / 空白鍵 | 跳到游標指著的石塊 |
| 移動游標 | 瞄準（戰鬥中會一直自動射擊） |
| P / Esc | 暫停 |
| M | 聲音開關 |

- 石塊會隨時間崩落，時間越久越危險。
- 外環和浮板是裝甲，打不動；本體傷害很低；橘色弱點才是主要傷害來源。
- 碎石擋路時可以直接射碎。

| Control | Action |
| --- | --- |
| Left click / Space | Jump to the rock under the cursor |
| Move mouse | Aim (you auto-fire the whole fight) |
| P / Esc | Pause |
| M | Toggle sound |

## 在本機執行 / Run locally

整個遊戲只有一個 `index.html`，Three.js 從 CDN 載入，所以需要網路。
建議用簡單的本機伺服器開啟（直接雙擊檔案在部分瀏覽器可能無法載入模組）：

```bash
python -m http.server 8000
# 然後打開 http://localhost:8000
```

## 測試模式 / Debug

在網址後面加上 `?debug`（例如 `index.html?debug`），戰鬥中右上角會出現「測試：直接勝利」按鈕，
可以直接看勝利動畫。

## 技術 / Tech

- Three.js r170（importmap 從 jsDelivr 載入）
- 全部模型、材質、音樂與音效都是程式即時產生，沒有外部素材檔
