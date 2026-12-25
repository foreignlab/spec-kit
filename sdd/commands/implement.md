---
description: tasks.md のタスクをすべて処理し、実装計画を実行する。
---

## ユーザーの入力

```text
$ARGUMENTS
```

## 手順

1. `.specify/feature.json` を読み、feature のディレクトリのパスを得る。

2. **文脈を読み込む**: `.specify/memory/constitution.md`、`<feature_directory>/spec.md`、`<feature_directory>/plan.md`、`<feature_directory>/tasks.md`。

3. **タスクを順番に実行する**:
   - 1つのタスクを終えてから次に進む
   - 終えたタスクは、`<feature_directory>/tasks.md` の `- [ ]` を `- [x]` に変える
   - 失敗したら止め、問題を報告する

4. **検証する**: すべてのタスクが終わり、実装が仕様と一致していることを確かめる。
