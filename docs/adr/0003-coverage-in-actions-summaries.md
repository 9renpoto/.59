# Coverage in GitHub Actions Summaries

This decision replaces the template's GitHub Pages coverage badge.

Publish the Octocov coverage report in the GitHub Actions run summary on pushes and pull requests. Keep Node.js's built-in LCOV reporter and Octocov's default coverage file discovery.

A repository created from the template can report coverage with its existing GitHub Actions access and read-only repository permissions. Removing the Pages deployment also removes the README badge. Evaluate any future coverage badge separately based on how readers of a private repository can access it.

<details>
<summary>日本語</summary>

# GitHub Actions のサマリーでのカバレッジ表示

この決定は、テンプレートの GitHub Pages によるカバレッジバッジ公開を置き換える。

push とプルリクエストで、Octocov のカバレッジレポートを GitHub Actions の実行サマリーに表示する。Node.js 組み込みの LCOV レポーターと Octocov の既定のカバレッジファイル検出を引き続き使う。

テンプレートから作成したリポジトリは、既存の GitHub Actions アクセスとリポジトリの読み取り権限でカバレッジを報告できる。Pages へのデプロイの廃止に伴い、README のバッジも削除する。将来カバレッジバッジを導入する場合は、プライベートリポジトリの閲覧者がアクセスできる方法を別途検討する。

</details>
