# ruminar Software Library

GitHub Pages向けのJekyllサイトです。製品紹介を日本語のMarkdownで管理し、ブラウザの翻訳機能を案内する英語のTranslation Guideを用意しています。

旧ポートフォリオは `archive/portfolio.html` に保存しています。`archive/` はJekyllの出力に含めません。

## 編集方法

- トップページ：`index.md`
- 翻訳案内：`translation.md`
- Windowsアプリ：`apps/*.md`
- ブラウザ拡張：`extensions/*.md`
- ComfyUI：`comfyui/*.md`
- デザイン：`assets/css/site.css`
- HTMLテンプレート：`_layouts/` と `_includes/`

製品を追加する場合は既存の製品Markdownを複製し、title、description、category、order、permalink、repository、linksを変更してください。`category` は windows / extensions / comfyui のいずれかです。トップページの一覧は自動生成されます。スクリーンショットは `assets/images/` に保存し、本文から参照できます。

製品の機能や動作条件は各リポジトリの公開READMEと照合します。配布先を追加する際は、GitHub Releasesの配布ファイルや、ストア・レジストリの製品ページを確認してください。

## ローカルプレビュー

Ruby 3.4系とBundlerを使います。Windowsではネイティブ拡張のビルドに備え、[RubyInstallerのRuby+Devkit](https://rubyinstaller.org/downloads/)を使用してMSYS2の開発ツールチェーンをセットアップしてください。以下はリポジトリのルートで実行します。

```sh
bundle install
bundle exec jekyll build
bundle exec jekyll serve --host 127.0.0.1
```

[http://127.0.0.1:4000/](http://127.0.0.1:4000/) で確認します。ビルド結果は `_site/` に生成されます。依存関係にはGitHub Pages公式の `github-pages` Gemを使用しています。
