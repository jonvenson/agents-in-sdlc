---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプル リクエスト、再利用できるカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys で一連の作業を行いました。次の操作を行いました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトを確認し、絞り込み機能の Issue を見つけました。
- 星評価を追加し、転送したブラウザーで結果を確認して、最初のプル リクエスト (PR) を手動でマージしました。
- 絞り込み機能の Issue から始め、Plan モードでアプローチを決め、Autopilot モードで実装し、Interactive モードでレビューしました。
- カスタム命令でエージェントをガイドし、既存の `quality-checks` スキルをカスタマイズして、ユニット テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーで絞り込み機能を試しました。
- 品質保証 (QA) カスタム エージェントを作成・選択し、要件、テスト範囲、スキルの結果、ブラウザーでの検証結果を評価しました。
- 絞り込み機能の変更全体をレビューし、Agent Merge による絞り込み PR のマージを承認しました。
- コンテキスト、モデル、共有、省略可能なクラウドへの委任に使うスラッシュ コマンドを確認しました。

## 作成したもの

このワークショップでは、更新済みの `main` からそれぞれ個別のブランチを作り、2 つの PR を作成しました。

1. **星評価:** 既存の `starRating` と未評価状態をゲーム カードに表示します。
2. **絞り込みと品質確認のワークフロー:** 絞り込み機能を実装し、命令を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルを作成して、関連するテストを追加します。

絞り込み機能の計画から PR の作成まで、同じ会話とブランチを使いました。ワークショップを簡潔に進めるため、これらの作業を 1 つの PR にまとめています。

## さまざまな検証方法

自動テスト、自分でのブラウザー確認、MCP を使った Copilot のブラウザー確認など、複数の方法でコードを確認しました。`quality-checks` スキルは、ユニット テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA エージェントは、要件とテスト範囲を確認し、それらの結果をまとめました。

追加したテストで実際の不足が解消される必要があります。QA の実行で新しいテストが不要と判断される場合もあります。マージを承認する前に、コードと検証の証拠を確認し、変更後は関連する証拠を更新してください。

## ベスト プラクティス

Copilot に与えるコンテキストとツールが、作業の結果を左右します。このワークショップでは、命令を更新し、スキルをカスタマイズして、QA プロファイルを作成し、MCP サーバーを設定しました。これらのカスタマイズは会話をまたいで再利用し、チームのニーズに合わせて調整できます。命令は標準を設定し、スキルは繰り返し実行するタスクを記述し、カスタム エージェントは専門的な役割を定義し、MCP サーバーは外部ツールと接続します。エージェントの概要だけでなく、実際の変更とツールの結果を確認してください。

タスクに合った**モードとモデル**を選びます。**Plan** は実装前の検討、**Interactive** は範囲を絞った変更を確認しながら進める場合、**Autopilot** は範囲が明確なタスクに使います。定型的な編集には高速なモデルを、複雑な作業には高性能なモデルを選びます。

インフラストラクチャと同じように、コンテキストも重要です。実装してほしい内容、その理由、方法を明確に伝えると、生成結果が大きく変わります。

## さらに試す

主要なワークフローを学びました。Copilot CLI には、ほかにも試せる機能があります。

- `/review` でコード レビュー エージェントに変更を分析させます。
- `/rubber-duck` で問題を整理し、別の視点を得ます。
- `/fleet` で独立したサブタスクを並行して処理します。
- `/worktree` で別のタスクを分離します。
- `/delegate` で Copilot cloud agent にタスクを送信します。

## 次のステップ

ツールの使い方を身につける一番の方法は、使い続けることです。本番コード、趣味のコード、長年作ろうと思っていた小さなアプリなどで活用してください。チームと学んだことを共有し、ほかの人からも学びましょう。ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys を拡張する場合は、省略可能な [Foundry Backer Concierge シリーズ][foundry]に進んでください。別の作業環境を試すには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプル リクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
