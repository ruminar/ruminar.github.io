---
layout: product
title: HandpickerStudio
description: 複数のComfyUI環境で生成した画像を、モデルやフォルダごとに閲覧・評価・整理。
description_en: Browse and organize images by checkpoint or folder, and manage checkpoint ratings across multiple ComfyUI installations.
category: windows
order: 1
permalink: /apps/handpickerstudio/
repository: https://github.com/ruminar/HandpickerStudio
links:
- label: ダウンロード
  label_en: Download
  url: https://github.com/ruminar/HandpickerStudio/releases
---

![HandpickerStudioの画面](https://github.com/user-attachments/assets/c8669421-c99f-45c5-9ef6-b212adc893b4)

## 主な機能

- Checkpointやフォルダ単位で画像を閲覧・選別
- 複数のComfyUI環境・プロジェクトを管理
- Checkpoint Handpicker Suiteと連携して評価を変更・取り込み
- 画像の整理、アーカイブ化、モデルの廃棄候補管理

## 導入方法

Windows 11（x64）向けです。[.NET 10 Windows Desktop Runtime（x64）](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0)を用意し、GitHub ReleasesからポータブルZIPをダウンロードして、書き込み可能なフォルダへ展開してください。展開先の `HandpickerStudio.exe` を実行します。

評価の変更・取り込みやCheckpointの廃棄には、対応する [Checkpoint Handpicker Suite]({{ '/comfyui/handpickersuite/' | relative_url }}) が必要です。対応バージョンと接続方法はGitHubのREADMEを参照してください。
