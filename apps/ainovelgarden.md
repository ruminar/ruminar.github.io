---
layout: product
title: AINovelGarden
description: 物語のアイデアを育て、人間とAIが協力して長編・連載小説を書き上げる制作環境。
description_en: Plan and write long-form fiction with story notes, AI-assisted drafting, and Ollama-powered batch writing.
category: windows
order: 3
permalink: /apps/ainovelgarden/
repository: https://github.com/ruminar/AINovelGarden
links:
- label: ダウンロード
  label_en: Download
  url: https://github.com/ruminar/AINovelGarden/releases
---

## 主な機能

- 作品・章・話の階層管理と設定資料
- AIによる本文生成、続きの執筆、部分修正
- 人間が決めた構成を基にOllamaで複数話を連続執筆
- 設定との矛盾や文章の冗長性・校正チェック
- 挿絵案の管理と青空文庫形式などへの出力

書きたいところは人間が書き、面倒な部分はAIに任せる。物語を一緒に育てるためのアプリです。

## 導入方法

Windows 10 / 11（x64）向けです。[.NET 10 Windows Desktop Runtime（x64）](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0)とWebView2 Runtimeが必要です。GitHub ReleasesからポータブルZIPをダウンロードして、書き込み可能なフォルダへ展開し、最上位の `AINovelGarden.exe` を実行してください。

文章生成にはGoogle AI Proの利用枠で動くAntigravity CLI、またはローカル・LAN内のOllamaを設定します。連続バッチ執筆はOllamaを使用します。セットアップ方法はGitHubのREADMEを参照してください。
