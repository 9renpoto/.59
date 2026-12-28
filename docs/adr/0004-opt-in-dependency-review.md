# Opt-in Dependency Review

Dependency Review requires GitHub's dependency graph and, for private repositories, GitHub Code Security or GitHub Advanced Security. A repository created from this template can run CI before it enables those features.

Run the Dependency Review job on pull requests only when the Actions variable `ENABLE_DEPENDENCY_REVIEW` is set to `true`. An explicit setting works for both public and private repositories. When enabled, the job still fails for vulnerabilities of moderate severity or higher and surfaces errors if GitHub's prerequisites are missing.

<details>
<summary>日本語</summary>

# Dependency Review の明示的な有効化

Dependency Review には GitHub の Dependency graph が必要で、プライベートリポジトリでは GitHub Code Security または GitHub Advanced Security も必要となる。このテンプレートから作成したリポジトリでは、これらの機能を有効にする前から CI を実行できる。

Actions 変数 `ENABLE_DEPENDENCY_REVIEW` が `true` の場合に限り、プルリクエストで Dependency Review ジョブを実行する。公開・非公開どちらのリポジトリでも同じ方法で有効化できる。有効化したジョブは、深刻度が moderate 以上の脆弱性を検出した場合に失敗し、GitHub 側の前提条件を満たしていない場合はエラーを報告する。

</details>
