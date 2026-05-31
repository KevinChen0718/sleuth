# 🔍 Sleuth · 雲端偵探事務所

> Give an AI a street photo. Watch it investigate, reason, guess wrong, and crack the case anyway.
>
> 丟一張街景照給 AI，看它自己上網查證、推理、被假線索騙到、再回頭自我修正——最後破案。

[![Status](https://img.shields.io/badge/status-building%20in%20public-D87C56)](#)
[![Stack](https://img.shields.io/badge/stack-TypeScript%20%C2%B7%20Next.js%20%C2%B7%20Vercel%20AI%20SDK-2D5F4E)](#)

---

## 這是什麼

**Sleuth** 是一個會自己動手辦案的 AI 偵探。

你上傳一張街景照，它不會只回你一句「這看起來像里斯本」就結束。它會像真的偵探一樣：

1. **觀察線索** — 從照片裡抓出電車車號、磁磚花色、路面材質這類細節
2. **大膽假設** — 先給一個猜測（而且常常先猜錯）
3. **出動查證** — 自己上網搜尋、交叉比對，發現線索對不上就推翻自己
4. **自我修正** — 「等等，我被騙了」，回頭找出真正的指紋
5. **結案** — 把整段推理過程做成一張精美的破案圖卡

重點不是「猜對地點」，而是**把 AI 推理、犯錯、自我修正的完整過程攤開來給你看**——一個會被假線索騙到、又能自己抓回來的偵探，比一個永遠正確的黑盒子有趣得多。

## 目前進度

正在 **build in public（公開蓋樓）**。

- ✅ 視覺稿 / 成品長相 — [`mockup/index.html`](mockup/index.html)（直接用瀏覽器打開即可預覽）
- ⬜ ReAct 推理引擎（tool calling loop）
- ⬜ 影像線索擷取
- ⬜ 破案圖卡產生器
- ⬜ 部署上線

## 預計技術主線

| 用途 | 技術 |
|:---|:---|
| 推理主框架 | TypeScript + [Vercel AI SDK](https://sdk.vercel.ai)（ReAct loop + tool calling） |
| 線上查證工具 | Firecrawl（搜尋 / 爬取） |
| 前端 / 部署 | Next.js + Vercel |

## 預覽 mockup

```bash
# 直接用瀏覽器打開
open mockup/index.html
```

---

<sub>Building in public by [@KevinChen0718](https://github.com/KevinChen0718) · 一個工程師之外的人，學著讓 AI 自己動手。</sub>
