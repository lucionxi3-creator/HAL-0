# HAL-0

ブラウザの中でリアルタイムに合成されるミニマル・デトロイトテクノ6曲と、指でなぞって遊べるDJエフェクト（Filter / Echo / Roll / Gate）付きのミュージックプレイヤー。PWA対応で、ホーム画面に追加するとアプリとして起動し、オフラインでも動きます。

## GitHub Pages で公開する

1. GitHub で新しいリポジトリを作る（例: `hal0`）。
2. このフォルダの中身をすべてリポジトリのルートに置いて push する。
   ```sh
   git init
   git add .
   git commit -m "HAL-0"
   git branch -M main
   git remote add origin https://github.com/<ユーザー名>/hal0.git
   git push -u origin main
   ```
3. リポジトリの **Settings → Pages** で、Source を「Deploy from a branch」、Branch を `main` / `/(root)` にして Save。
4. 数分後に `https://<ユーザー名>.github.io/hal0/` で開けます。

すべてのパスは相対パスなので、リポジトリ名やサブフォルダが変わってもそのまま動きます。

## ホーム画面に追加

- **iPhone（Safari）**: 共有ボタン →「ホーム画面に追加」
- **Android（Chrome）**: メニュー →「アプリをインストール」

## 更新するとき

ファイルを変更したら `sw.js` の `VERSION`（例: `hal0-v1` → `hal0-v2`）を必ず書き換えてください。これを変えないと、インストール済みのアプリが古いキャッシュを使い続けます。

## ファイル構成

フォルダを使わず、すべてのファイルを同じ階層に置く構成です（スマホからでもアップロードしやすいように）。

| ファイル | 役割 |
| --- | --- |
| `index.html` | アプリ本体（音源合成・ビジュアライザー・UI） |
| `manifest.webmanifest` | PWA の名前・アイコン・表示設定 |
| `sw.js` | オフライン用のサービスワーカー |
| `three.min.js` | three.js r128（MIT License, `three-LICENSE.txt`） |
| `montserrat-300.woff2` / `montserrat-400.woff2` | Montserrat（SIL Open Font License, `montserrat-OFL.txt`） |
| `icon-192.png` / `icon-512.png` / `maskable-512.png` / `apple-touch-icon.png` | アプリアイコン |

## メモ

- 読み込んだ音声ファイルは端末内でのみ処理され、どこにも送信されません。ページを再読み込みすると消えます。
- 曲はブラウザ内でリアルタイムに合成しているため、アプリをバックグラウンドにすると（特に iPhone では）再生が止まることがあります。
