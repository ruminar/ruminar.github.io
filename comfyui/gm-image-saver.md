---
layout: product
title: GM Image Saver
description: GraphicsMagickで画像テンソルから直接JPEGを保存する出力専用ノード。
description_en: Save ComfyUI image tensors directly as JPEGs with GraphicsMagick, without an intermediate PNG.
category: comfyui
order: 10
permalink: /comfyui/gm-image-saver/
repository: https://github.com/ruminar/ComfyUI-GMImageSaver
links: []
---

## 主な機能

- 中間PNGファイルを作らず直接JPEGを保存
- JPEG品質、クロマサブサンプリング、プログレッシブ形式を設定
- ファイル名・ディレクトリにラベルを利用

## 導入方法

GraphicsMagickを導入し、ComfyUIを起動する環境で `gm version` が実行できるようにします。GitHubのREADMEに従い、ComfyUIの `custom_nodes` にリポジトリを配置してからComfyUIを再起動してください。

Pillowを利用する [Pillow Image Saver](../pillow-image-saver/) も公開しています。
