---
layout: product
title: Checkpoint Thumbnail Exporter
description: Checkpointごとに生成された画像からOGN-ModelManager用の不足サムネイルを作成。
description_en: Create missing checkpoint thumbnails for OGN-ModelManager from images generated with each checkpoint.
category: comfyui
order: 15
permalink: /comfyui/checkpoint-thumbnail-exporter/
repository: https://github.com/ruminar/ComfyUI-CheckpointThumbnailExporter
links: []
---

## 主な機能

- Checkpointに対応した画像フォルダから代表画像を選択
- 未作成のOGN-ModelManager用サムネイルを出力
- OGN-ModelManagerの内部APIやキャッシュに直接介入しない

## 導入方法

Pillowが入ったComfyUI環境で、GitHubのREADMEに従ってリポジトリのフォルダを `custom_nodes` に配置し、ComfyUIを再起動してください。

実際の画像フォルダやサムネイル保存先の設定はREADMEを参照してください。
