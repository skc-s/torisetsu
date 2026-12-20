# 自分の取扱説明書（PWA配布フォルダ）

このフォルダ（`pwa/`）の中身を、そのまま静的ホスティングに置けば公開できます。
サーバー側の処理・データベース・外部APIは **一切不要** です。

## ファイル
| ファイル | 役割 |
|---|---|
| `index.html` | アプリ本体（HTML/CSS/JS/イラスト32枚をすべて内蔵した1ファイル） |
| `manifest.webmanifest` | PWAの定義（名前・色・アイコン・standalone表示） |
| `sw.js` | Service Worker（オフライン対応・キャッシュ） |
| `icon-192.png` / `icon-512.png` | 通常アイコン |
| `icon-maskable-512.png` | Android用マスカブルアイコン（安全領域に収めてある） |
| `apple-touch-icon.png` | iOSホーム画面アイコン（180px） |
| `favicon.png` | ブラウザのタブ用 |

## 公開の条件・手順
1. **HTTPSで配信すること**（Service Worker / インストールに必須。`localhost` は例外でOK）。
2. フォルダ内のファイルを同じ階層に置く。パスはすべて相対指定なので、
   サブディレクトリ（例: `https://example.com/torisetsu/`）に置いてもそのまま動く。
3. `.webmanifest` が `application/manifest+json`（または `application/json`）で配信されることを確認。
   GitHub Pages / Netlify / Vercel / Cloudflare Pages / Firebase Hosting は標準で対応。

## 動作確認（手元）
```
cd pwa
python3 -m http.server 8000
# → http://localhost:8000/ を Chrome で開く
# DevTools > Application で Manifest / Service Workers を確認
# 「Offline」にチェックして再読み込みしても動けばOK
```

## 更新するとき
- `index.html` などを差し替えたら、`sw.js` の `const CACHE = "torisetsu-v1"` の **番号を上げる**
  （v2, v3…）。上げないと、利用者の端末が古い版を使い続けることがある。
- 元ソース（`../index.src.html`）を直した場合は `python3 ../build.py pwa` で `index.html` を作り直せる。

## 公開前に決めてほしいこと
- **OGP画像**: リンクを投稿したときのプレビュー画像は未設定。
  `index.html` の `<head>` に `<meta property="og:image" content="https://（公開URL）/ogp.png">` を追加する
  （絶対URL・1200×630推奨）。`og:url` も公開URLに合わせて追加すると良い。
- **アプリ名・色**: `manifest.webmanifest`（`name` / `short_name` / `theme_color`）。
- **イラストの権利**: 32枚のイラストの作成元と利用条件（商用利用・公開可否）を確認し、
  必要ならサイト内に制作クレジットを入れる。
- 広告・課金・アクセス解析を入れる場合は、プライバシーポリシーなどを別途用意する。
  現状、名前や回答は端末の外に送らず、保存もしない。

## 仕様メモ
- 共有リンクは URL の `#`（ハッシュ）に結果を埋め込む方式。サーバー側の設定は不要。
- 画像保存は、端末が対応していれば「共有・写真に保存」ボタン（Web Share）も出る。
- iOS Safari はインストール案内を画面内に表示（共有 → ホーム画面に追加）。
  Android / PC の Chrome・Edge は「アプリとしてホーム画面に追加」ボタンが出る。
