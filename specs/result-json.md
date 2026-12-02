# result.json 仕様（単一スキーマ）

状態: **確定**（2026-12-02）
方針: 形式は1つだけ。全教材の grader がこの形式で出力し、platform はこの形式だけを受け付ける。
旧形式（shell 式 v1 / httpd 式 v1）への変換・アダプタは作らない。既存教材は grader 側を直して合わせる。
この文書が result.json 形式の唯一の正。変更はこの文書の改訂として行う。

## 1. 基本

- ファイル名: `result.json`（教材リポジトリのルート、`make test` で生成）
- エンコーディング: UTF-8 の JSON
- バージョン: `schema_version` は **2** で固定。この文書が唯一の正
- 終了コード: 全テスト合格（`summary.status == "pass"`）なら 0、それ以外は 1

## 2. 形式

```json
{
  "schema_version": 2,
  "project": "build-your-own-shell",
  "run": {
    "environment": "local",
    "commit": null,
    "graded_at": "2026-12-02T00:00:00Z",
    "grader_version": "2.0"
  },
  "build": {
    "status": "pass",
    "reason": null,
    "duration_seconds": 0.123
  },
  "summary": {
    "status": "pass",
    "passed": 20,
    "total": 20
  },
  "stages": [
    {
      "id": "1",
      "title": "外部コマンドの実行",
      "status": "pass",
      "passed": 4,
      "total": 4,
      "tests": [
        {
          "name": "run_echo",
          "status": "pass",
          "reason": null,
          "expected": null,
          "actual": null,
          "duration_seconds": 0.012
        }
      ],
      "duration_seconds": 0.05
    }
  ],
  "duration_seconds": 0.2
}
```

## 3. フィールド定義

### ルート

| フィールド | 型 | 必須 | 内容 |
| --- | --- | --- | --- |
| `schema_version` | int | ✓ | `2` 固定 |
| `project` | string | ✓ | 教材 ID（course.yaml の `project` と一致。例: `build-your-own-shell`） |
| `run` | object | ✓ | 実行情報（下記） |
| `build` | object | ✓ | ビルド結果 |
| `summary` | object | ✓ | 全体集計 |
| `stages` | array | ✓ | 教材順のステージ結果。ビルド失敗時も全ステージを予定どおり列挙する |
| `duration_seconds` | number | ✓ | ビルド込みの総所要時間 |

### run

| フィールド | 型 | 必須 | 内容 |
| --- | --- | --- | --- |
| `environment` | string | ✓ | `local` / `github-actions` / `other-ci`。grader が環境変数等から判定できる範囲で書く（不明なら `local`） |
| `commit` | string \| null |  | 採点対象の commit SHA。取得できなければ `null` |
| `graded_at` | string | ✓ | 採点時刻（ISO 8601, UTC） |
| `grader_version` | string | ✓ | grader のバージョン（教材 repo 側で管理） |

補足: Actions の run URL 等は platform が取り込み時に別カラムで保持する。result.json 自体には書かない。

### build

| フィールド | 型 | 必須 | 内容 |
| --- | --- | --- | --- |
| `status` | string | ✓ | `pass` / `error` |
| `reason` | string \| null | ✓ | 成功時 `null`、失敗時は診断文字列 |
| `duration_seconds` | number | ✓ | ビルド所要時間 |

### summary

| フィールド | 型 | 必須 | 内容 |
| --- | --- | --- | --- |
| `status` | string | ✓ | `pass` / `fail` / `build_error` |
| `passed` | int | ✓ | 全ステージ合計の合格テスト数 |
| `total` | int | ✓ | 全ステージ合計のテスト数 |

### stages[]

| フィールド | 型 | 必須 | 内容 |
| --- | --- | --- | --- |
| `id` | string | ✓ | course.yaml のステージ ID と一致（例: `"1"`, `"01-tcp-listen"`） |
| `title` | string | ✓ | 表示名 |
| `status` | string | ✓ | `pass` / `fail` / `build_error` |
| `passed` | int | ✓ | ステージ内の合格テスト数 |
| `total` | int | ✓ | ステージ内のテスト数 |
| `tests` | array | ✓ | テスト結果 |
| `duration_seconds` | number | ✓ | ステージ所要時間 |

### stages[].tests[]

| フィールド | 型 | 必須 | 内容 |
| --- | --- | --- | --- |
| `name` | string | ✓ | テスト名 |
| `status` | string | ✓ | `pass` / `fail` / `build_error` |
| `reason` | string \| null | ✓ | 合格時 `null`、失敗時は理由。人が読む診断であり、プログラムは `status` で分岐する |
| `expected` | string \| null | ✓ | 期待した振る舞い（教材が持たない場合は `null`） |
| `actual` | string \| null | ✓ | 実際に観測した振る舞い（同上） |
| `duration_seconds` | number | ✓ | テスト所要時間。ビルド失敗で未実行なら `0` |

## 4. 規約

- 時間はすべて非負の秒数、小数第3位まで丸める。丸めのため合計が内訳の和と一致しないことがある（shell v1 の規約を継承）。
- ビルド失敗時: `build.status = "error"`、`summary.status = "build_error"`、全ステージ・全テストを `status = "build_error"`, `passed = 0` で列挙する（shell v1 の規約を継承）。
- ステージの `status` は配下テストから決める: 全合格なら `pass`、ビルド失敗なら `build_error`、それ以外は `fail`。`summary` も同様。
- 未知の追加フィールドは許容する（読み手は無視する）。必須フィールドの削除・型変更は `schema_version` を上げて行う。

## 5. platform 側の扱い

- 受け付けるのは `schema_version == 2` のみ。検証（必須フィールド・型・status の列挙値）を通らなければ取り込まない。
- 手動アップロードで旧形式が来たら、変換せず「最新の教材で再採点してください」と返して弾く。
- 部分採点（`--stage` 等）では `stages` が全ステージの部分集合になってよい。その場合 `summary` は含まれるステージ範囲での集計とする。platform は含まれるステージだけを進捗へ反映する（U4 仮決定）。フル採点では従来どおり全ステージを列挙する。
- Actions 取り込みでも同じ検証を通す。教材側が古い Fork のままだと取り込めないため、教材詳細ページに「進捗が反映されない場合は Fork を最新化」を案内する。

## 6. 教材別 移行チェックリスト

### byoxp/shell（現行 v1: status 方式 → 差分は小さい）

- [ ] `run` ブロックを追加（environment 判定、graded_at、grader_version）
- [ ] tests[] に `expected` / `actual`（値が無ければ `null`）を追加
- [ ] `schema_version` を 2 に
- [ ] 終了コードを「summary.status == pass のとき 0、それ以外 1」に統一
- [ ] `docs/result-json.md` を本仕様への参照 + 教材固有事項（project 名、ステージ ID）に差し替え

### byoxp/httpd（現行 v1: boolean 方式 → 差分は大きい）

- [ ] `passed` boolean 群を廃止し、`status`（pass / fail / build_error）に置換（summary / stages / tests / build）
- [ ] `build` を `{status, reason, duration_seconds}` 形式に（現行の `passed` / `command` / `error` は廃止。command が必要なら未知フィールドとして追加は可）
- [ ] `summary` を `{status, passed, total}`（テスト数ベース）に変更（現行の total_stages 等は廃止）
- [ ] `project` フィールドを追加（`build-your-own-http-server`）
- [ ] `run` ブロックを追加
- [ ] stages[] に `passed` / `total` / `duration_seconds`、tests[] に `reason`（現行 `message` から改名）と `duration_seconds` を追加（`expected` / `actual` は既存をそのまま使える）
- [ ] `schema_version` を 2 に
- [ ] `docs/result-json.md` を差し替え（shell と同様）

### 新規教材

- course-template の grade.py 骨格が本仕様で出力する。仕様変更はこの文書の改訂 + template 反映 + 既存教材の追随がセット。

## 7. 置き場所

- 正はこのファイル（`byoxp/byox` の `specs/result-json.md`）。各教材の `docs/result-json.md` はこの文書へのリンクと教材固有事項（project 名、ステージ ID）だけにする。
