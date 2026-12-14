---
title: "レッスン 5 - quality-checks スキルをカスタマイズして使う"
description: "既存の quality-checks スキルを確認し、レポート形式をカスタマイズして、絞り込み機能の検証に使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くこと以外にも、確認することがあります。これまではコードが動作することを手動で検証し、命令ファイルを使って標準に沿うようにしてきました。テスト、lint、継続的インテグレーション (CI) のほかの作業はどうでしょうか。

このようなタスクには、**エージェント スキル**が適しています。スキルを使うと、こうした作業を適切に実行する方法を Copilot に伝えられます。

このレッスンでは、次の操作を行います。

- 既存の `quality-checks` スキルを確認します。
- 結果の形式をカスタマイズします。
- スキルを再読み込みして実行します。

## シナリオ

Tailspin Toys は、ユニット テスト、lint、型チェックに `quality-checks` スキルを使っています。チームでは、結果を読みやすくするため、レポートを改善したいと考えています。

## 命令、スクリプト、リソース

エージェント スキルには、再利用可能なタスクの命令、実行可能なスクリプト、補助リソースをまとめます。基本的には、スキルと同じ名前のフォルダーにある `SKILL.md` ファイルで構成されます。Markdown ファイルには、スキル名と説明を定義する frontmatter、機能の概要、呼び出すタイミングのガイダンスを記載します。スキルで使うスクリプトなどのリソースを、サブフォルダーに追加することもできます。

> [!NOTE]
> スキルに追加のフォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` スキルは、プロジェクトにある既存のコマンドを使うため、`SKILL.md` だけで構成されています。

スキルは、チームで共有・再利用するためにプロジェクトの `.github/skills` フォルダーに置くことも、ユーザーのスキル フォルダー `~/.copilot/skills` に置くこともできます。

## スキルを確認する

Tailspin Toys のチームがユニット テスト、lint、型チェックを実行するために用意した `quality-checks` スキルを確認します。

1. Codespace に戻り、Codespaces のエディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭の `name` と `description` を読みます。説明を使って Copilot はスキルを呼び出すタイミングを判断します。
3. 命令を読み、Copilot がテストと lint を実行する際の手順を確認します。
4. まだ **Results output formatting** セクションがないことを確認します。

## 変更を加える前にスキルを実行する

Copilot CLI から直接、または自然言語を使ってスキルを実行できます。Copilot に 3 種類のチェックを実行するよう依頼します。

1. Interactive モードで絞り込み機能の会話に戻ります。
2. 次のプロンプトを使います。

   ```plaintext
   quality-checks スキルを実行して、ユニット テスト、lint、型チェックを行ってください。
   ```

3. 完了時のレポートを確認します。

## レポートをカスタマイズする

何を実行したか、成功したか、ツールがどのような結果を報告したかが分かるレポートにしましょう。スキルを更新します。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. ファイルの末尾に次のセクションを追加します。

   ```markdown
   ## Results output formatting

   完了したら、実行した各コマンドと、その結果が成功、失敗、ブロックのいずれかを報告してください。テスト数、所要時間、エラー、警告、その他の指標は、ツールが報告した場合にのみ含めてください。失敗やブロックに対する次のアクションを示し、スキップまたは未完了のチェックを成功として説明しないでください。
   ```

3. ファイルは自動的に保存されます。

## 更新したスキルを実行する

変更を加えたので、スキルを実行してみましょう。Copilot CLI は、会話を再起動せずに編集済みのスキルを再読み込みできます。

1. 次のコマンドを入力します。

   ```plaintext
   /skills reload
   ```

2. 前とまったく同じプロンプトを使います。

   ```plaintext
   quality-checks スキルを実行して、ユニット テスト、lint、型チェックを行ってください。
   ```

3. 完了時のレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存のエージェント スキルをカスタマイズして使いました。このレッスンでは、次の操作を行いました。

- ユニット テスト、lint、型チェック用の `quality-checks` スキルを確認しました。
- 結果の形式をカスタマイズしました。
- スキルを再読み込みして実行しました。

この変更は、絞り込み機能の PR に含まれます。次は、[Playwright MCP サーバーを使って Copilot にサイトを操作させます][next-lesson]。

## スキルの例

次のコミュニティの例は参考資料であり、追加のタスクではありません。

- [Agent Skills 仕様][skill-spec]
- [コントリビューション ワークフロー: `make-repo-contribution`][contribution-example]
- [要件ドキュメント: `prd`][prd-example]
- [図とエクスポート スクリプト: `drawio`][drawio-example]
- [ブラウザー テスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
