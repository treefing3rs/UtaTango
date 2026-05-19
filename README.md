# UtaTango

**Live Demo:** [https://treefing3rs.github.io/UtaTango/](https://treefing3rs.github.io/UtaTango/)

**UtaTango** 是一个面向日语学习者的交互式歌词与词汇画廊。围绕ヨルシカ（Yorushika）专辑《だから僕は音楽を辞めた》，为每首歌定制了独立的排版视觉，将日语振假名（Furigana）、点击查词释义卡片与浏览器语音朗读融进沉浸式歌词阅读体验中。

---

## Features

- **交互式振假名与点词释义**：点击歌词中的高亮词条即可弹出词义、读音与例句卡片，移动端支持自适应定位与轻触收起。
- **Web Speech API 发音朗读**：在释义卡片中一键朗读日语词汇。
- **一歌一景定制排版**：按专辑与曲目组织路由，每首单曲独立设计视觉风格与阅读动线（横卷排版、褪色信笺、纵排胶片）。
- **静态零后端部署**：纯前端构建，通过 GitHub Actions 自动发布至 GitHub Pages。

## Included Songs

专辑：**だから僕は音楽を辞めた** — ヨルシカ (Yorushika, 2019)

| Track | Level | Visual Style | Vocab |
| :--- | :---: | :--- | :---: |
| 詩書きとコーヒー | N3 | 横卷排版艺术 | 12 |
| だから僕は音楽を辞めた | N1 | 夏日遗憾 · 褪色的信笺 | 14 |
| ヒッチコック | N2 | 电影放映室 · 纵排胶片 | 13 |

## Tech Stack

- **Frontend:** React 18, React Router 6, Vite 5
- **Deployment:** GitHub Actions + GitHub Pages (`base: '/UtaTango/'`)

## Local Development

```bash
npm install
npm run dev
```

Build for production:

```bash
npm run build
npm run preview
```

## License

MIT License. Copyright (c) 2026 Moonn (`treefing3rs`).
