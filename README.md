# byox

Build Your Own X 形式の学習教材シリーズ（byoxp）のメタリポジトリ。
教材カタログの index と、教材・採点・プラットフォームに共通する契約仕様を置く場所で、コードは持たない。

## 教材カタログ

- index: [courses.yaml](courses.yaml)（並び順 = カタログの表示順）
- 各教材のメタデータは、その教材 repo のルートにある `course.yaml` が正

| 教材 | repo |
| --- | --- |
| Build Your Own Shell | [byoxp/shell](https://github.com/byoxp/shell) |
| Build Your Own HTTP Server | [byoxp/httpd](https://github.com/byoxp/httpd) |

## 契約仕様（specs/）

| 仕様 | 内容 |
| --- | --- |
| [specs/result-json.md](specs/result-json.md) | 採点結果 result.json の単一形式（schema_version=2）。全教材の grader がこれで出力する |
| [specs/course-yaml.md](specs/course-yaml.md) | courses.yaml（index）と course.yaml（教材メタデータ）の形式 |
| [specs/workflow.md](specs/workflow.md) | GitHub Actions での採点ワークフローの共通契約（Artifact 名 `result` など） |

仕様の変更はこの repo への PR で行い、影響する教材・プラットフォームが追随する。
