---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前のいくつかの演習では、ユーザー体験を改善して機能を追加する 3 つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。GitHub.com の[エージェント ページ][agents-page]もその 1 つです。この mission control では、開いているプル リクエスト (PR) があるすべてのエージェント タスクを確認できます。実行された操作を調べたり、進行中のセッションを誘導したりできます。

このレッスンでは、次の操作を行います。

- エージェント ページで cloud agent のタスクを監視します。
- 進行中のセッションに追加の機能を依頼します。

## シナリオ

高コントラスト モードの作成をエージェントに依頼した後、チームはライト モードも追加するとよいと考えました。サイトのスタイル更新と切り替え機能の実装がすでに進んでいるため、ライト モードも含めるのが合理的です。エージェントに高コントラストに加えてライト モードも実装するよう、作業を誘導します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左ペインのタスク一覧を確認します。割り当てたタスクとして、コードベースのドキュメント更新、ゲームを変更する API の生成、Web サイトへの高コントラスト モードの追加などが表示されます。
3. 実行中のタスクを 1 つ選択し、Copilot が実行した操作を確認します。たとえば、リポジトリのチェックアウト、作業環境の作成、MCP サーバーの設定、タスクを完了するための各手順などです。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用したアプローチによって異なります。

4. 右側に表示されるプル リクエスト (PR) ペインも確認します。PR と変更されたファイルを確認して、作業をさらに監視できます。

## cloud agent を誘導する

実行中のタスクを確認したので、高コントラスト モードの作業中にライト モードも追加するよう Copilot に依頼します。

1. 高コントラスト モードの追加に関連するセッションを選択します。正確なタイトルは Copilot が付けた名前や作業状況によって異なります。

   ![mission control に表示されたアクセシビリティのセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが終わり、作業を始めるまで数分待ちます。以下のようなメッセージが表示されたら、作業が始まっています。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   高コントラスト モードを作成していますが、ライト モードも追加してください。ユーザーが表示モードを選べるように、ライト モード用のスイッチも追加してください。
   ```

   ![エージェント ページに表示された cloud agent のタスクと、作業中のセッションを誘導するダイアログ](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業計画に追加することを確認します。

## Copilot に作業を続けさせる

前と同じように、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行している手順が終わった後、新しい依頼を作業の流れに追加します。

作業には数分かかります。その間に、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

Copilot cloud agent のタスクを監視・誘導する中心的な場所である Copilot agents ページを確認しました。この mission control では、進行中および完了したタスクを追跡し、実行中の作業をレビューし、進行中のタスクに追加のガイダンスを与えられます。

このレッスンでは、次の操作を行いました。

- mission control とエージェント ページで cloud agent のタスクを監視しました。
- 進行中のセッションに追加の機能を依頼しました。

Copilot がアクセシビリティ機能を作成している間に、Copilot が作成したプル リクエストを[反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
