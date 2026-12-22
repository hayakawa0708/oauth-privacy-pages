# oauth-privacy-pages

`important-mail-notifier`（重要メール通知）のGoogle OAuth同意画面に登録する、ホームページ兼プライバシーポリシーの静的ページです。

## 中身

- `index.html` — ページ本体（1ファイルだけ。外部のJSは読み込まない。文字の見た目のためにGoogle FontsのCSSとフォントだけを読み込む）

## 公開のしかた

- GitHub Pagesで公開しています。Googleの「承認済みドメイン」として使うため、**GitHubリポジトリは意図的にPUBLIC**です
- `main`へpushすると、数分で公開ページが更新されます。**pushは公開内容の変更**になるので、push前に内容を確認してください
- 秘密情報（APIキー・メールアドレス・トークン等）は絶対に書かないでください

## いつ直すか

- `important-mail-notifier`で取得するGmailの項目・保存のしかた・通知先を変えたとき（ポリシーの記載と実際の動作を一致させる。Google OAuthの審査で確認される）

## 別のPCで作業する場合

- 必要なのはGitとブラウザだけです（Python・Node.js等は不要）
- `git clone` して `index.html` をブラウザで開けば表示を確認できます
