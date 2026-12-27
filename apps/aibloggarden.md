---
layout: product
title: AIBlogGarden
description: メモからブログ記事とイラストを用意し、noteへの投稿を支援するアプリ。
description_en: Turn notes into illustrated blog drafts and transfer them to the note.com editor.
category: windows
order: 4
permalink: /apps/aibloggarden/
repository: https://github.com/ruminar/AIBlogGarden
links:
- label: ダウンロード
  label_en: Download
  url: https://github.com/ruminar/AIBlogGarden/releases
---

## 主な機能

- メモから記事本文・タイトル・タグをAI生成
- イラスト案の提案・確認・生成と完成プレビュー
- タイトル・本文・画像・キャプションのnoteエディタへの一括反映
- 下書き記事のタイマー公開予約
- 投稿済み記事との類似チェック

noteへの転送後はnote側の記事を正本とし、公開前の仕上げや確認はnoteのエディタで行います。

## 導入方法

Windows 10 / 11（x64）向けです。[.NET 10 Windows Desktop Runtime（x64）](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0)とWebView2 Runtimeが必要です。GitHub ReleasesからポータブルZIPをダウンロードして、書き込み可能なフォルダへ展開し、最上位の `AIBlogGarden.exe` を実行してください。

標準のAI執筆・画像生成にはAntigravity CLIとGoogle AI Proの利用環境が必要です。投稿支援にはnoteのアカウントを使います。セットアップ方法はGitHubのREADMEを参照してください。note株式会社とは関係のない非公式ツールです。
