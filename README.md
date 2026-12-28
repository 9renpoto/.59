# .59

A GitHub repository template with CI, coverage reporting, and release workflows.

The Japanese reading of .59 is **テンゴク**.

## Install

Create a private repository from this template with the GitHub CLI. Replace `my-project` with your repository name.

```sh
gh repo create my-project --private --template 9renpoto/.59 --clone
```

## Usage

Replace this README with your project's own [Standard Readme](https://github.com/RichardLitt/standard-readme/blob/main/spec.md). Put the English project name first and use katakana to show how to read it in Japanese. Update the description, usage, contribution instructions, and license information for your project.

Use the latest stable Node.js release to run the template's TypeScript files directly with built-in type stripping.

```sh
node --test .github/scripts/*.test.ts
```

Open a CI run in **Actions** and select **Summary** to view coverage from a push or pull request.

Dependency Review runs on pull requests in public repositories and is skipped in private repositories.

## Contributing

Ask questions in **Issues** and submit changes as pull requests. Run the tests above before submitting a pull request.

## License

[MIT](LICENSE). See the license file for the copyright notice.

<details>
<summary>日本語</summary>

# .59

CI・カバレッジレポート・リリース用ワークフローを備えた GitHub リポジトリテンプレートです。

.59 の読みは **テンゴク** です。

## インストール

GitHub CLI で、このテンプレートからプライベートリポジトリを作成します。`my-project` は作成するリポジトリ名に置き換えてください。

```sh
gh repo create my-project --private --template 9renpoto/.59 --clone
```

## 使い方

この README は、作成したプロジェクトの [Standard Readme](https://github.com/RichardLitt/standard-readme/blob/main/spec.md) に差し替えてください。英語のプロジェクト名を先に書き、日本語での読み方をカタカナで併記します。説明、使い方、コントリビューションの手順、ライセンス情報は、プロジェクトに合わせて更新してください。

最新の安定版 Node.js に組み込まれている型除去機能で、テンプレートの TypeScript ファイルを直接実行できます。

```sh
node --test .github/scripts/*.test.ts
```

**Actions** で CI の実行を開き、**Summary** を選択すると、push やプルリクエストのカバレッジを確認できます。

公開リポジトリではプルリクエストで Dependency Review を実行し、プライベートリポジトリではスキップします。

## コントリビューション

質問は **Issues** に投稿し、変更はプルリクエストで送ってください。プルリクエストを送る前に、上記のテストを実行してください。

## ライセンス

[MIT](LICENSE)。著作権表示はライセンスファイルを参照してください。

</details>
