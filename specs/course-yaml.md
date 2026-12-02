# course.yaml / courses.yaml 仕様

状態: 仮決定（2026-12-02）。教材メタデータの正はこの文書。

## 1. 役割分担

- `courses.yaml`（この repo のルート）: カタログの index。教材の並び順と repo の対応だけを持つ。
- `course.yaml`（各教材 repo のルート）: 教材1件のメタデータの正。表示情報はここだけに書く（index へ重複させない）。

## 2. courses.yaml

```yaml
# 並び順 = カタログの表示順
- id: shell
  repo: byoxp/shell
- id: httpd
  repo: byoxp/httpd
```

| フィールド | 型 | 必須 | 内容 |
| --- | --- | --- | --- |
| `id` | string | ✓ | 教材のスラッグ。course.yaml の `id` と一致。URL に使う |
| `repo` | string | ✓ | `owner/repo` 形式 |

教材の追加・削除・並び替えはこのファイルへの PR で行う。管理画面は無い。

## 3. course.yaml

```yaml
id: shell                          # URL スラッグ、courses.yaml と一致
project: build-your-own-shell      # result.json の project と一致
title: Build Your Own Shell
description: C11 と POSIX API で小さなシェルを作る
repo: byoxp/shell
language: C
topics: [systems, process, parsing]
difficulty: beginner               # beginner | intermediate | advanced のみ
prerequisites: C の基本（変数・ポインタ・関数）、Linux コマンドの初歩
estimated_hours: 6
stages:
  - id: "1"
    title: 外部コマンドの実行
    doc: docs/01-execution.md      # repo 相対パス
  - id: "2"
    title: 引数と引用符の解析
    doc: docs/02-arguments.md
grader:
  command: make test
  result_file: result.json
  result_schema: 2
```

| フィールド | 型 | 必須 | 内容 |
| --- | --- | --- | --- |
| `id` | string | ✓ | スラッグ（英小文字・数字・ハイフン） |
| `project` | string | ✓ | result.json の `project` と一致させる識別子 |
| `title` | string | ✓ | 表示名 |
| `description` | string | ✓ | カタログと詳細に出す1〜2文 |
| `repo` | string | ✓ | `owner/repo`。courses.yaml と一致 |
| `language` | string | ✓ | 主言語の表示名（当面は自由文字列） |
| `topics` | string[] | | 絞り込み用タグ（当面は自由文字列） |
| `difficulty` | string | ✓ | `beginner` / `intermediate` / `advanced` のいずれか |
| `prerequisites` | string | | 前提知識（自由文） |
| `estimated_hours` | number | | 想定所要時間 |
| `stages` | array | ✓ | 教材順のステージ定義 |
| `stages[].id` | string | ✓ | result.json の stages[].id と一致。教材内で一意 |
| `stages[].title` | string | ✓ | 表示名 |
| `stages[].doc` | string | ✓ | 教材本文への repo 相対パス |
| `grader.command` | string | ✓ | 採点の単一コマンド（通常 `make test`） |
| `grader.result_file` | string | ✓ | 生成される結果ファイル名（通常 `result.json`） |
| `grader.result_schema` | int | ✓ | 対応する result.json の schema_version（現在は 2） |

## 4. platform 側の扱い

- platform は courses.yaml を取得し、各 repo の course.yaml を取得してカタログを構築する。
- 検証で落ちた教材（必須フィールド欠落、difficulty の列挙外、stages の id 重複など）はカタログから落とし、理由をログに残す。他の教材の表示は止めない。
- `id` と `project` は別物として扱う: URL と内部キーは `id`、result.json の照合は `project`。
