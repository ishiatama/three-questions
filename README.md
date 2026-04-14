# ３つの質問 — あなたの人生とお金について

人生とお金について考える３つの質問に答えると、AIが価値観を診断するWebアプリです。

## 機能

- ３つの質問への回答入力
- Anthropic APIを使ったAI診断
- キャンセルボタンで初期画面に戻る

## 使い方

1. `index.html` をブラウザで開く
2. Anthropic APIキーを入力（[取得はこちら](https://console.anthropic.com/)）
3. 質問に答えて「診断する」を押す

## GitHub Pages での公開

1. このリポジトリを `Settings > Pages` で有効化
2. Branch: `main` / Folder: `/ (root)` を選択して保存
3. `https://ishiatama.github.io/three-questions/` でアクセス可能になります

## ローカルでの実行

```bash
# Python 3 の場合
python -m http.server 8080
# → http://localhost:8080 でアクセス
```

## 注意事項

- APIキーはブラウザ内でのみ使用され、外部に送信・保存されません
- Anthropic APIの利用にはアカウントと料金が必要です
