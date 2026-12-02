# grade ワークフロー契約

状態: 仮決定（2026-12-02）。GitHub Actions での採点の共通形を定める。
採点そのものの契約は「教材 repo で単一コマンド（通常 `make test`）を実行すると `result.json` が生成される」ことであり、この契約は Actions に依存しない。Actions は実行場所の1つにすぎない。

## 1. 教材 repo 側（呼び出し側）

各教材 repo は `.github/workflows/grade.yml` を置く:

```yaml
name: Grade <Course>
on:
  push:
  workflow_dispatch:
jobs:
  grade:
    uses: byoxp/grader-workflow/.github/workflows/grade.yml@v1
```

- ファイル名は `grade.yml` で統一する（platform がワークフローを特定するキー）。
- ワークフロー名は教材ごとに付けてよい（例: `Grade Shell`）。
- トリガは `push` と `workflow_dispatch`。

## 2. reusable workflow 本体（byoxp/grader-workflow）

以下の順序で行う:

1. 対象 commit を checkout する。
2. 教材の採点コマンド（`make test`）を実行する。終了コードはジョブの成否に使わない（成否は result.json の `summary.status` が持つ）。
3. result.json を Job Summary に描画する（ステージ表: status / passed / total、失敗テストの reason）。
4. result.json を Artifact としてアップロードする。**Artifact 名は `result` で全教材統一**（中身はルートに result.json）。
5. result.json が存在しない、または result.json 仕様（specs/result-json.md）の形でない場合はジョブを失敗させ、Summary に理由を書く。

## 3. platform 側の前提

- platform は学習者の Fork について、`grade.yml` の最新完了 run から Artifact `result` を取得する。
- Artifact の保持期間は GitHub の既定に従う。期限切れの場合は platform が手動アップロードへ誘導する。
- Artifact 名やファイル名を教材ごとに変えてはいけない。変える場合はこの契約自体を改訂する。
