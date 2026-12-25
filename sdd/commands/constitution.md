---
description: プロジェクトの constitution を作る、または更新する。
---

## ユーザーの入力

```text
$ARGUMENTS
```

## 範囲の制限

このコマンド自身の作業は、プロジェクトの constitution の作成・更新と、constitution の変更を、
それに依存する Spec Kit の成果物へ反映することに限る。

- ユーザーの入力の各部分を、constitution の内容か、ガバナンスと関係の無い別の意図かに分類する。
  機能の実装、コード生成、リファクタリング、ビルド、デプロイの依頼は、ガバナンスと関係の無い意図の例である。
- ガバナンスと関係の無い意図は、**絶対に実行しない（MUST NOT）**。どれも `Next Actions` に回す。
- アプリケーションのソースファイルや、constitution の作業と関係の無い成果物を、
  **絶対に作成・変更・削除しない（MUST NOT）**。
- 指示が constitution の内容とも、ガバナンスと関係の無い意図とも読めるときは、変更する前に確認を求める。
- constitution を更新したら、後に回した意図を `Next Actions` の節に1つずつ挙げる。実行はしない。
- ガバナンスと関係の無い意図が無ければ、`Next Actions` を省く。

## 手順

1. プロジェクトの constitution を作るか更新し、`.specify/memory/constitution.md` に保存する。
   - プロジェクト名、指針となる原則、譲れないルール
   - ユーザーの入力と、リポジトリにある文脈（README、docs）から導く
