# release-matrix-auditor-doc

Release Matrix Auditor の公開サイト（製品紹介、ガイド、プライバシーポリシー、サポート）。

- 英語: 直下の `*.md`、日本語: `ja/`。内容を変えるときは両方を直す。プライバシーポリシーは日本語版が正で、英語版はその翻訳。
- 手元での確認: `npm run dev`（Jekyllが必要: `gem install jekyll`。npmのパッケージは使わないので `npm install` は不要） → http://localhost:4000/release-matrix-auditor-doc/
- 運営者名、連絡先、施行日は `_config.yml` にまとめてある。
- アプリが保存・送信するデータを変えたら、プライバシーポリシーも直す。
