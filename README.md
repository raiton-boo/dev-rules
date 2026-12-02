# 開発ルール (Development Rules)

開発に関する共通の規約をまとめたリポジトリ。共通の最低ラインを定めたもので、プロジェクト側のルールと食い違う場合は、プロジェクト側を優先する。まずは下記の一覧から、該当する規約を確認する。

## 規約一覧

| ファイル | 概要 |
| :-- | :-- |
| [ISSUE.md](./ISSUE.md) | Issueの書き方、テンプレート、`gh` での作成例、ラベルの付け方 |
| [BRANCHING.md](./BRANCHING.md) | ブランチの命名と削除、Gitコマンドの使い分け |
| [COMMIT-MESSAGE.md](./COMMIT-MESSAGE.md) | コミットメッセージの書式、type の一覧 |
| [PR.md](./PR.md) | PRの書き方、テンプレート、マージ方式、大きな変更の分け方、hotfix |
| [CODING-STYLE.md](./CODING-STYLE.md) | フォーマット、命名、実装、コメント、エラーハンドリング、型安全性、セキュリティ |
| [AI-GUIDELINES.md](./AI-GUIDELINES.md) | AIアシスタントに許可する操作の範囲と、作業の進め方 |

## 基本フローの例

プロジェクトの運用に合わせて、省略・変更してよい。

1. **Issue を作成する（推奨）** → [ISSUE.md](./ISSUE.md)
2. **作業ブランチを切る** → [BRANCHING.md](./BRANCHING.md)
3. **コーディングする** → [CODING-STYLE.md](./CODING-STYLE.md)
   - AIアシスタントを使う場合は [AI-GUIDELINES.md](./AI-GUIDELINES.md) に従う
4. **コミットする** → [COMMIT-MESSAGE.md](./COMMIT-MESSAGE.md)
5. **PR を作成してレビュー・マージする** → [PR.md](./PR.md)
   - デフォルトブランチにマージされるPRの本文には `Closes #Issue番号`、それ以外は `Refs #Issue番号` と書く（[書き方](./PR.md#関連issueの書き方)）。
   - 大きな変更は、小さなPRに分けて出せる（[PR.md](./PR.md#4-大きな変更を分けて出す)）。
   - 本番の緊急バグ修正は、[hotfix の手順](./PR.md#5-hotfix本番の緊急バグ修正)に従う。
6. **作業ブランチを削除する** → [BRANCHING.md](./BRANCHING.md)
