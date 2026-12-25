---
description: 計画を作り、plan.md に保存する。
---

## ユーザーの入力

```text
$ARGUMENTS
```

## 手順

1. `.specify/feature.json` を読み、feature のディレクトリのパスを得る。

2. **文脈を読み込む**: `.specify/memory/constitution.md` と `<feature_directory>/spec.md`。

3. 実装計画を作り、`<feature_directory>/plan.md` に保存する。
   - 技術的な前提: 技術スタック、依存、プロジェクトの構成
   - 設計の決定、アーキテクチャ、ファイル構成
