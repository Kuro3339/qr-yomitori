# QR読みとり

QRコード画像をドラッグ&ドロップするだけで、中のURL（テキスト）を読み取ってコピーできるWebアプリです。

## 特長

- **HTMLファイル1枚** で完結（インストール不要）
- ドラッグ&ドロップ / クリックでファイル選択 / `Ctrl+V` で画像貼り付けに対応
- 読み取った値はワンクリックでコピー、URLならそのまま開ける
- 画像はすべてブラウザ内で処理され、外部に送信されません

## 使い方

1. `index.html` をブラウザ（Chrome / Edge など）でダブルクリックして開く
2. QRコードの画像をドロップ、または貼り付け
3. 表示されたURLを「コピー」または「開く」

## 仕組み

- QRコードの解析は [jsQR](https://github.com/cozmo/jsQR) をCDN経由で利用
- ライブラリ読み込みのため、初回はインターネット接続が必要です

## オフラインで使いたい場合

`jsQR.js` をローカルに保存し、`index.html` の以下の行を差し替えてください。

```html
<script src="https://cdn.jsdelivr.net/npm/jsqr@1.4.0/dist/jsQR.js"></script>
```
↓
```html
<script src="./jsQR.js"></script>
```
