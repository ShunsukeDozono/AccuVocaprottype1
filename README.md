# AccuVoca — Matte版

GitHub Pagesにデプロイして動かすための1ファイル構成です。

## デプロイ手順(3ステップ)

1. リポジトリのルートに **`index.html` 1枚だけ** 置く
2. Settings → Pages → Source: `Deploy from a branch` / Branch: `main` / `/ (root)` → Save
3. 1〜2分後に `https://<ユーザー名>.github.io/<リポ名>/` にアクセス

## 前のMatte.htmlが動かなかった原因

Claude Designsが生成した `AccuVoca_Matte.html` には、致命的なバグが3つありました。

1. **`integrity` 属性のハッシュ値が間違っていた**
   - `react.development.js` に対して、production版の古いハッシュを流用していた
   - SRI(Subresource Integrity)検証に失敗してReactがロードされず、画面真っ白の原因になる
2. **ReactDOM / Babel も同様に integrity が壊れていた**
3. **`matte/mascot.jsx` `matte/screens.jsx` とサブフォルダを参照していた**
   - リポジトリにサブフォルダが無いと 404 になる

## この `index.html` で直したポイント

- `integrity` 属性を全部削除(SRI検証不要、普通にCDN読み込み)
- `mascot.jsx` / `screens.jsx` を外部ファイル参照ではなく、インラインの `<script type="text/babel">` に統合
- CDNを development 版から **production.min** 版に変更(数倍速い)
- CDN 読み込み失敗時に赤いエラーメッセージが表示されるフォールバックを追加

## 構文チェック

Node.js の Babel(`@babel/preset-react`)で、3ブロックすべて構文エラーなしを確認済み:

- `Mascot` コンポーネント: 3,510 → 5,462 chars 変換OK
- `Screens`(全画面コンポーネント): 29,003 → 40,418 chars 変換OK
- `App`(画面遷移ルーター): 1,394 → 1,658 chars 変換OK

## トラブルシューティング

### 画面が真っ白

F12 → Console タブでエラー確認。よくある原因:

| エラー | 原因 | 対処 |
|---|---|---|
| `Failed to load resource (unpkg.com)` | 広告ブロッカーがunpkgをブロック | 例外設定に追加 |
| 何も出ないが真っ白 | Babel が変換中 | 数秒待つ(初回ロードは2〜3秒) |

ページ上部に赤いCDNエラーボックスが出たら、unpkgに繋げてない状態。

### GitHub Pagesで404

- ファイル名が `index.html` になっているか
- リポジトリのルート(サブフォルダ禁止)に置かれているか
- Settings → Pages で `main / (root)` が選択されているか

### ローカルで試す

```bash
python3 -m http.server 8000
# → http://localhost:8000/ にアクセス
```
