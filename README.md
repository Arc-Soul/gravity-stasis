# 重力停滯 Gravity Stasis

在漂浮的隕石之間跳躍，趕在 Boss 的光速攻擊打碎你腳下的石塊之前，找到下一個落腳處。
兩把武器、四種 Boss 招式、破防機制，一款用 Three.js 製作、直接在瀏覽器裡玩的 Boss 戰。

Leap between floating meteor rocks and find your next footing before the boss's light-speed
attack shatters the rock you're standing on. Two weapons, four boss moves and a stagger system —
a browser boss fight built with Three.js.

![戰鬥畫面](screenshot-battle.png)

## 操作 / Controls

| 按鍵 | 說明 |
| --- | --- |
| 移動滑鼠 | 瞄準；準心指著的石塊會成為跳躍目標 |
| A / D | 依畫面左右切換目標石塊（發黃光的那塊） |
| 空白鍵 | 跳到目標石塊 |
| 左鍵 | 射擊（步槍按住連射／重力槍每按一下丟一顆隕石） |
| 右鍵 | 重力槍：吸取小隕石（最多 5 顆） |
| S | 切換武器 |
| R | 步槍換彈 |
| H | 顯示／隱藏文字提示（預設隱藏） |
| P / Esc | 暫停 |
| M | 聲音開關 |

| Key | Action |
| --- | --- |
| Mouse | Aim; the rock under the crosshair becomes your jump target |
| A / D | Cycle the target rock left / right on screen (the yellow one) |
| Space | Jump to the target rock |
| Left click | Fire (rifle: hold for auto-fire / gravity gun: hurl one rock per click) |
| Right click | Gravity gun: pull in small rocks (up to 5) |
| S | Switch weapon |
| R | Reload rifle |
| H | Toggle text hints (hidden by default) |
| P / Esc | Pause |
| M | Toggle sound |

## 玩法重點 / How it works

- **兩把武器**：光束步槍（50 發、1 秒換彈）負責弱點和飛彈；重力槍吸取隕石再砸向 Boss，能砸碎裝甲、累積破防。
- **Boss 招式**：飛彈群（只能用步槍擊落）、重力地雷（步槍打不掉，可吸過來丟回去）、橫掃光束（換到不同高度躲開）、隕石裝甲（打碎或搶走）。
- **血量**：你有 3 點血，被招式打中扣 1 點；但站在被擊碎的石塊上，或跳向被擊中的石塊，仍然一擊斃命。
- **破防**：丟隕石、丟回地雷、打破弱點會累積破防條，滿了 Boss 外裝甲散開 5 秒，步槍傷害大幅提高。
- **評價**：100 秒內通關且沒掉血拿 S。

- **Two weapons**: the beam rifle (50 rounds, 1 s reload) handles weak points and missiles; the gravity gun pulls in rocks and hurls them to smash armor and build stagger.
- **Boss moves**: missile swarm (rifle only), gravity mines (bullets pass through — pull them in and throw them back), sweep beam (change height to dodge), rock armor (smash it or steal it).
- **HP**: you have 3 HP; boss moves cost 1 each — but standing on a shattered rock, or jumping to a rock that gets hit, is instant death.
- **Stagger**: thrown rocks, returned mines and broken weak points fill the BREAK bar; when full the boss's armor opens for 5 s and rifle damage spikes.
- **Rank**: clear in under 100 s without taking damage for an S.

## 在本機執行 / Run locally

整個遊戲只有一個 `index.html`，Three.js 從 CDN 載入，所以需要網路。
建議用簡單的本機伺服器開啟：

```bash
python -m http.server 8000
# 然後打開 http://localhost:8000
```

## 測試模式 / Debug

在網址後面加上 `?debug`（例如 `index.html?debug`），戰鬥中右上角會出現「測試：直接勝利」按鈕。

## 技術 / Tech

- Three.js r170（importmap 從 jsDelivr 載入）
- 全部模型、材質、音樂與音效都是程式即時產生，沒有外部素材檔
