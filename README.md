# karica-legal

iOS アプリ **KARICA** の公開ページ（利用規約・プライバシーポリシー・お問い合わせ・よくある質問）。

## ⚠️ ここを直接編集しない

本文の出どころは KARICA 本体の `src/domain/legal/` にある。
アプリ内の表示と Web を別々に書くと、必ず片方だけ古くなる。

```bash
# KARICA 本体で
npm run legal:pages
# dist/legal/ の中身をこのリポジトリへ反映する
```

## URL

| ページ | URL |
|---|---|
| お問い合わせ（App Store の Support URL） | https://kaedoit.github.io/karica-legal/support.html |
| プライバシーポリシー | https://kaedoit.github.io/karica-legal/privacy-policy.html |
| 利用規約 | https://kaedoit.github.io/karica-legal/terms.html |
| よくある質問 | https://kaedoit.github.io/karica-legal/faq.html |

⚠️ App Store Connect へ登録した URL は、あとから変えると差し替えが要る。
ファイル名を変えない。
