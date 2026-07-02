<div align="center">

<img src="assets/hero.svg" alt="Projection Mapping Master — 光雕投影大師" width="100%" />

# 光雕投影大師 Projection Mapping Master

**一套「教學 × 實作」的教練型 AI skill，從零基礎一步一步帶你完成一支真正能投影的光雕作品。**

[English](README.md) · **🌐 繁體中文**

[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-3b82f6.svg)](CONTRIBUTING.md)
[![Claude Skill](https://img.shields.io/badge/Claude-Agent%20Skill-8b5cf6.svg)](#-安裝)
[![Docs: EN + 繁中](https://img.shields.io/badge/docs-EN%20%2B%20繁中-0ea5e9.svg)](README.md)
[![Topic: Projection Mapping](https://img.shields.io/badge/topic-projection%20mapping-f59e0b.svg)](#)

[總覽](#-總覽) · [快速開始](#-安裝) · [實作流程](#-五步實作) · [參與貢獻](#-參與貢獻)

</div>

---

## ✨ 總覽

**光雕投影大師** 是一套給 AI 代理（Claude / Cowork）使用的教練型 skill。它不「代工」，而是像耐心的導師一樣**教會你**：先建立觀念、再學現場硬體工程、最後親手做出成品——一支純黑背景、只含光效、可直接投影對位到實體物件的影片。

它把一門看似高深的技藝拆成**任何人都跟得上的小步驟**：懂光雕是什麼、為什麼成立；學會投影機怎麼算、怎麼架；做出可投影的光效影片——一次一小步、先懂「為什麼」再動手，每步都有理解確認。

---

## 📑 目錄

- [為什麼需要它](#-為什麼需要它)
- [課程地圖](#-課程地圖)
- [三大鐵律](#-三大鐵律)
- [五步實作](#-五步實作)
- [安裝](#-安裝)
- [使用方式](#-使用方式)
- [檔案結構](#-檔案結構)
- [適配工具](#-適配工具)
- [經典案例](#-經典案例)
- [參與貢獻](#-參與貢獻)
- [授權](#-授權)

---

## 🤔 為什麼需要它

多數教學只教你做出「好看的影片」。但光雕影片有幾條硬限制，少了就會做出「好看卻根本投不出去」的東西：鏡頭不能動、效果只能在物件輪廓內、最終輸出必須是純黑底只有光。本 skill 從第一堂課就圍繞這些限制設計。

---

## 🎓 課程地圖

```
①  觀念課              →   ②  硬體前置工程         →   ③  五步實作
─────────────              ─────────────                ─────────────
什麼是光雕                  光路計算 / 投射比             光雕底圖
三要素                      投影區計算                   定調
三鐵律的原理                流明估算                     關鍵幀
應用與流程                  裝機 · 佈線 · 佈光           形成動態
新手誤區                                                清除物件、純黑輸出
```

最後以**現場投影對位**（warping + masking）收尾，把成品投回真實物件。

---

## ⚖️ 三大鐵律

這不是死規定，而是投影機運作的**物理必然**。skill 教「為什麼」，讓學員會推理而非死背。

| # | 鐵律 | 原理 |
|---|---|---|
| 1 | **鏡頭絕對固定** | 素材是物件的「貼皮」，鏡頭一動就歪。 |
| 2 | **效果只在輪廓內** | 光錐固定，溢出物件的光＝廢光。 |
| 3 | **純黑底、只有光效** | 投影機投黑＝不發光；真實物件已在現場，只需「加光」，不能疊圖。 |

---

## 🛠️ 五步實作

| 步驟 | 做什麼 | 交付 |
|---|---|---|
| **① 光雕底圖** | 從投影機機位拍照 → 去背、純黑 `#000000`、描邊 | 純黑底＋物件＋輪廓的「光雕底圖」 |
| **② 定調** | 風格 / 主題 / 分景 / 關鍵詞 + 抓投影面長寬比 | 創意概念 + 分景表 |
| **③ 關鍵幀** | 用底圖生成各段「定裝照」（鏡頭固定、去噪） | 每段一張關鍵幀 |
| **④ 形成動態** | 讓元素沿輪廓流動（線條流動玩法） | 會動的光效片段 |
| **⑤ 清除目標物件** | 生成端保黑 + 後製 luma key 去底 | 最終可投影的光雕影片 |

每一步都給**可直接複製的 prompt**（內建鏡頭固定、去噪、輪廓內限制），並逐句解釋。另附一頁 [速查表](references/cheatsheet.md) 快速複習整套流程。

---

## 🚀 安裝

這是一套給 Claude / Cowork 用的 **Agent Skill**。

**方式 A — 安裝打包檔**
1. 下載 [`dist/projection-mapping-master.skill`](dist/projection-mapping-master.skill)。
2. 在 Claude 桌面版（Cowork）開啟該檔，點 **Save skill**；或到 **設定 → Capabilities** 加入。

**方式 B — 直接使用原始碼**
把 `SKILL.md` 與 `references/` 資料夾放進你的 agent skills 目錄即可。

---

## 💬 使用方式

安裝後，只要出現以下意圖，skill 就會自動接手開始帶課：

> 「教我光雕」「我想學光雕投影」「什麼是光雕」
> 「把這張照片做成投影特效」「光雕底圖怎麼做」

甚至只丟一張目標物件照片說「幫我做成會動的」也會觸發。

---

## 📂 檔案結構

```
projection-mapping-master/
├── README.md                    ← English
├── README.zh-TW.md              ← 你在這（繁體中文）
├── LICENSE                      ← MIT
├── CONTRIBUTING.md
├── CHANGELOG.md
├── assets/
│   └── hero.svg
├── SKILL.md                     ← 主流程：教學法 + 觀念 + 工程 + 五步
├── references/
│   ├── foundations.md           ← 七堂觀念迷你課
│   ├── setup-engineering.md     ← 六堂工程課（含公式）
│   ├── prompt-templates.md      ← 底圖 / 關鍵幀 / 動態三類 prompt
│   ├── effect-library.md        ← 特效目錄（★ 貼線型效果）
│   ├── loop-specs.md            ← 純黑光效輸出、無縫循環、對位規格
│   └── cheatsheet.md            ← 一頁速查表
└── dist/
    └── projection-mapping-master.skill   ← 可安裝打包檔
```

採**漸進式揭露**：`SKILL.md` 是教學主幹，參考教材需要時才載入。

---

## 🧰 適配工具

**AI 影片 / 影像** — Kling 可靈 · Runway · Google Veo · Hailuo / MiniMax · Pika · Flux Kontext · Gemini 影像編輯
**對位 / 播放** — MadMapper · Resolume · Watchout
**後製** — After Effects · DaVinci Resolve（luma key、ProRes 4444 alpha）

---

## 🏛️ 經典案例

教學中引用業界教科書級案例，幫學員培養「看光的眼睛」：

- **555 Kubik** — 德國漢堡，2009，Urbanscreen — 立面解構開山作
- **The 600 Years** — 布拉格天文鐘，2010，The Macula — 古蹟光雕
- **Ralph Lauren 4D Experience** — 紐約 / 倫敦，2010 — 品牌立面
- **iMapp Bucharest** — 羅馬尼亞國會宮 — 全世界最大的光雕投影競賽
- **Vivid Sydney**、**東京車站光雕** — 地標級公共大型案

---

## 🤝 參與貢獻

歡迎貢獻——新的特效配方、prompt 改進、翻譯、案例研究或修正。詳見 [CONTRIBUTING.md](CONTRIBUTING.md)。

---

## 📄 授權

採 [MIT 授權](LICENSE) 釋出，可自由使用、修改、分享，歡迎標註出處。

---

<div align="center">

由 **David Ni · 天衍互動 Tianyan Interactive** 用心打造
*練一雙看光的眼，馴一束會說故事的光。*

⭐ 覺得有用的話，給顆 star 鼓勵一下。

</div>
