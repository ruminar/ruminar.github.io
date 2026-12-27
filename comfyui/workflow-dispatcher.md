---
layout: product
title: Workflow Dispatcher
description: 外部アプリの指示を受け取り、ComfyUIのワークフローでモデル・プロンプト・JPEGの保存先を切り替える。
description_en: Apply queued requests from external apps to switch the model, prompt, and JPEG output path in an existing ComfyUI workflow.
category: comfyui
order: 14
permalink: /comfyui/workflow-dispatcher/
repository: https://github.com/ruminar/ComfyUI-WorkflowDispatcher
links:
- label: Comfy Registry
  url: https://registry.comfy.org/nodes/workflow-dispatcher
---

## 主な機能

- ワークフローの実行ごとに、外部アプリが投入したJSONの指示を古い順に最大1件取り出す
- 指示に応じてLoRA適用前後のMODELとCLIPを選び、プロンプトを切り替える
- JPEGの保存先とファイル名を指示ごとに指定する
- 指示がなければ、既存の設定で通常どおり生成する

画像生成はComfyUI側で開始します。

## 導入方法

ComfyUI Managerで **Workflow Dispatcher**（`workflow-dispatcher`）を検索してください。手動で導入する場合は、リポジトリのフォルダーをComfyUIの `custom_nodes` に配置して再起動します。

JPEGの保存先を切り替えるには、フォルダー直下への保存に対応した [GM Image Saver]({{ '/comfyui/gm-image-saver/' | relative_url }}) または [Pillow Image Saver]({{ '/comfyui/pillow-image-saver/' | relative_url }}) に接続します。ノードの配線や外部アプリからの指示の送り方はGitHubのREADMEを参照してください。
