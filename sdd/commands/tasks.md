---
description: 実装に必要なタスクを作り、tasks.md に保存する。
---

## ユーザーの入力

```text
$ARGUMENTS
```

## 手順

1. `.specify/feature.json` を読み、feature のディレクトリのパスを得る。

2. **文脈を読み込む**: `.specify/memory/constitution.md`、`<feature_directory>/spec.md`、`<feature_directory>/plan.md`。

3. 依存の順に並べた実装タスクを作り、`<feature_directory>/tasks.md` に保存する。
   - すべてのタスクをチェックリストの形式で書く: `- [ ] [TaskID] ファイルパスを含む説明`
   - 段階ごとにまとめる: 準備、土台、ユーザーストーリー（優先度順）、仕上げ
