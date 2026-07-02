# 速查表 Cheat Sheet

一頁看完光雕製作的骨架。教學時可用它幫學員複習、收尾內化；製作時當快速檢查清單。
A one-page skeleton of the whole workflow — for review, and as a production checklist.

---

## 三大鐵律 The Three Iron Rules
1. **鏡頭絕對固定** · Lock the camera（no pan / zoom / rotation / parallax）
2. **效果只在輪廓內** · Effects stay inside the object's outline
3. **純黑底、只有光效** · Pure-black `#000000`, effects-only（清除目標物件）

## 五步 The 5 Steps
1. **光雕底圖 Base Image** — 投影機機位拍照 → 去背全黑 + 描邊
2. **定調 Style & Concept** — 風格 / 主題 / 分景 / 關鍵詞 + 長寬比
3. **關鍵幀 Keyframes** — 用底圖生成各段定裝（鏡頭固定、去噪）
4. **形成動態 Motion** — 沿輪廓流動（線條流動玩法）
5. **清除目標物件 Effects-Only** — 建築壓黑 + luma key → 可投影光雕影片
→ 收尾 **投影對位 Mapping**（warping + masking）

## Prompt 前置設定 Prompt Presets（每條都要有）
`鏡頭完全固定 static locked camera` · `去噪 denoise / no grain` · `純黑背景 #000000` · `效果限制在輪廓內 inside outline` · 負面詞：`camera movement, effects outside outline, non-black background, distorted object, noise, watermark, text`

## 硬體前置工程 Setup Engineering
- **投射比 Throw Ratio**：`TR = 投射距離 D ÷ 影像寬 W`（反推機位）
- **投影區 Projection Area**：丈量投影面 → 定畫布比例與解析度；多機重疊 10–20%
- **流明 Lumens**：面積 ×環境光 ×表面材質；玻璃 / 深色面要加碼
- **裝機 Rigging**：架穩防震、對位後不可動、標記機位
- **佈線 Cabling**：HDMI ≤10m，更長用 HDBaseT/SDI/光纖；電力算總瓦、走專迴路
- **佈光 Light**：控環境光、天黑後施放

## 逐步檢查點 Checkpoints
- **底圖**：背景真的是 `#000000`？描邊清楚？物件沒變形？
- **關鍵幀**：仍純黑？效果沒溢出輪廓？視覺方向對？
- **動態**：鏡頭沒動？效果在輪廓內？節奏對？
- **成品**：只剩光？物件圖面消失？逐幀純黑？

## 常見雷 Pitfalls
鏡頭偷偷運鏡 · 光溢出輪廓 · 背景深灰不夠黑 · 白天投 · 沒做 warping · 流明不足
