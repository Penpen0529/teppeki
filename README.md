# 鉄壁 単語アプリ — 公開手順

このフォルダの**中身5つ**をそのままアップロードするだけです。フォルダごとではなく、中のファイルをリポジトリの直下に置いてください。

```
index.html            アプリ本体
sw.js                 オフライン用
manifest.webmanifest  ホーム画面アプリの設定
icon-192.png
icon-512.png
```

## 手順

1. **アカウント作成** — [github.com](https://github.com) で登録（無料）

2. **リポジトリ作成** — 右上の「+」→ **New repository**
   - Repository name: `tetsubeki`（何でも可）
   - **Public** を選ぶ
   - **Create repository**

3. **アップロード** — 作成直後の画面にある **uploading an existing file** のリンク
（または **Add file → Upload files**）から、上の5ファイルをまとめてドラッグ&ドロップ
   - 下の **Commit changes** を押す

4. **Pages を有効化** — 上部タブの **Settings** → 左メニューの **Pages**
   - Source: **Deploy from a branch**
   - Branch: **main** / **/ (root)** → **Save**

5. **2〜3分待つ** — Settings → Pages を再読み込みすると URL が表示されます

   `https://<ユーザー名>.github.io/tetsubeki/`

6. **iPhone で開く** — Safari でその URL を開く → 下の共有ボタン → **ホーム画面に追加**

これで完了です。以降はホーム画面のアイコンから起動し、機内モードでも動きます。

## 更新するとき

単語データやアプリを直したら `python3 build.py` を実行し、できた `site/index.html` を
GitHub 上で置き換えてください（同名でアップロードすれば上書きされます）。

`sw.js` はビルドごとにキャッシュ名が変わるので、**index.html と sw.js の両方**を
差し替えると、次回起動時に新しい版へ切り替わります。

## 補足

- **進捗の保存先** — iPhone 本体（localStorage）です。GitHub には送信されません。
  端末を変えると引き継がれない点に注意してください。
- **リポジトリを Private にした場合** — 無料アカウントでも Pages は公開できますが、
  公開されるサイト自体は URL を知っていれば誰でも見られます。
- **オフライン** — 初回だけ通信が必要です。一度開けば端末にキャッシュされます。
