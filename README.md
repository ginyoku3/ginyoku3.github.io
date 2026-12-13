# ぎんよく公式サイト

ゲーム配信の視聴先と、運営者専用の分析ツール GIN YOKU Stream Analytics の案内をまとめた静的サイトです。公開元は GitHub Pages の main ブランチ /docs を想定しています。サイトでの認証、API呼び出し、アクセス解析、JavaScript、独自ビルドはありません。

## ローカル確認

リポジトリのルートで Python 3 を使って次を実行します。

```powershell
py -3 -m http.server 8000 --bind 127.0.0.1 --directory docs
```

ブラウザで [トップ](http://127.0.0.1:8000/) を開き、終了時は Ctrl+C で停止します。macOS・Linux は py -3 を python3 に置き換えます。ルート相対リンクを使うため docs 内のHTMLを直接開かず、サーバー経由で確認してください。

## 更新する場所

| 対象 | ファイル |
|---|---|
| 配信先・プロフィール・ゲーム | docs/index.html |
| アプリ紹介 | docs/youtube-analytics/index.html |
| 個人情報とデータの取り扱い | docs/youtube-analytics/privacy/index.html |
| 利用規約 | docs/youtube-analytics/terms/index.html |
| 共通デザイン・画像 | docs/assets/ |
| URL一覧とエラー画面 | docs/sitemap.xml、docs/404.html |

[設計と更新手順](design/maintenance.md) と [変更ルール](AGENTS.md) を参照してください。ロゴ、イラスト、写真等の素材について、公開によって再利用を許諾するものではありません。

