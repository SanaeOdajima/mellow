# Mellow 公式サイト

Mellowの公式紹介、サポート、プライバシーポリシー、利用規約を掲載するための静的Webサイトです。GitHub Pagesで公開できるよう、HTML・CSS・最小限のJavaScriptだけで構成しています。

アプリ本体の `C:\app` とは別のプロジェクトです。このフォルダ以外のファイルは公開対象にしません。

## ファイル構成

```text
Mellow-site/
├─ index.html                 # トップページ
├─ privacy-policy.html        # プライバシーポリシー
├─ terms.html                 # 利用規約
├─ support.html               # サポート・お問い合わせ
├─ styles.css                 # 共通デザイン
├─ script.js                  # 現在年の表示
├─ .nojekyll                  # GitHub Pages用
└─ assets/
   ├─ app-icon.png
   ├─ mellow-logo.png          # Mellowの正式ロゴ
   └─ screenshots/
      ├─ screenshot-01.png
      ├─ screenshot-02.png
      ├─ screenshot-03.png
      ├─ screenshot-04.png
      ├─ screenshot-05.png
      ├─ screenshot-06.png
      ├─ screenshot-07.png
      └─ screenshot-08.png
```

## ローカルで確認する方法

`index.html` をブラウザで直接開くか、このフォルダで次を実行します。

```powershell
python -m http.server 8000
```

ブラウザで `http://localhost:8000` を開いてください。確認後は、実行したターミナルで `Ctrl + C` を押してサーバーを停止します。

## GitHub Pagesで公開する方法

1. このフォルダの内容をGitHubリポジトリへアップロードします。
2. GitHubリポジトリの「Settings」から「Pages」を開きます。
3. 公開元として、アップロードしたブランチとルートフォルダを選びます。
4. 保存後、表示された公開URLを確認します。

画像・CSS・各ページへのリンクは相対パスを使っているため、リポジトリ名が `mellow` のプロジェクトサイトとして公開する場合も動作します。

## App Store公開後の対応

App Storeの公開URLが決まったら、`index.html` の `App Store 公開準備中` と表示している箇所を、実際のURLを持つApp Storeボタンへ差し替えてください。該当箇所にはHTMLコメントがあります。架空のURLや `#` は設定しないでください。

## ポリシー・規約の更新

- プライバシーポリシーを更新する場合は、内容を確認して `privacy-policy.html` を更新し、最終更新日も変更します。
- 利用規約を更新する場合は、内容を確認して `terms.html` を更新し、最終更新日・制定日を必要に応じて変更します。
- 更新後は、トップページ・サポートページからのリンクと、スマートフォン幅での表示を確認してください。

## 公開前の確認

- App Store URLが決まった後に、正しいURLへ差し替えること
- 利用規約・サポートページ・フッターの問い合わせ先が `support.mellow.app@gmail.com` で統一されていること
- GitHub Pagesの公開URLで、各ページと画像が正しく表示されること
