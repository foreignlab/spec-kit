---
description: 仕様を作り、spec.md に保存する。
---

## ユーザーの入力

```text
$ARGUMENTS
```

## 手順

1. feature のディレクトリのパス（例: `specs/my-feature`）を**ユーザーに尋ねる**。パスを受け取るまで先に進まない。

2. ディレクトリを作り、`.specify/feature.json` を書く:
   ```json
   { "feature_directory": "<feature_directory>" }
   ```

3. ユーザーの入力から仕様を作り、`<feature_directory>/spec.md` に保存する。
   - 概要、機能要件、ユーザーシナリオ、成功基準を書く
   - すべての要件を、テストできる形で書く
   - 指定の無い詳細は、根拠のある既定値で補う
   - [NEEDS CLARIFICATION: 具体的な問い] を付けるのは、次のときだけ:
     - その選択が、機能の範囲かユーザー体験を大きく変える
     - 妥当な解釈が複数あり、どれを採るかで結果が変わる
     - 妥当な既定値が無い
   - **上限: [NEEDS CLARIFICATION] は全体で最大3個**
   - 確認する点は、影響の大きい順に優先する: 範囲 > セキュリティ・プライバシー > ユーザー体験 > 技術的な詳細
