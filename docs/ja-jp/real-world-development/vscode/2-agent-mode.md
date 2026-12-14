---
title: "演習 2 - Copilot Agent Mode で新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの簡単な更新でも、複数のファイルを変更し、テストを実行する必要があります。開発者は、関連ファイルを探し、変更を行い、テストを実行し、問題をデバッグして、変更漏れがあればさらに修正します。この作業は続いていきます。

ここで役立つのが Copilot Agent Mode です。

Copilot Agent Mode は IDE 内でより自律的に作業します。プロジェクトの構造を調査し、必要な変更を行い、テストなどのタスクを実行し、問題が見つかれば自動的に修正します。Agent Mode を使ってサイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、エージェント モードと cloud agent は異なる体験を提供します。エージェント モードは IDE 内で作業し、素早くフィードバックを得ながら対話できます。cloud agent はチーム メンバーのように非同期で作業し、Issue とプル リクエストを通じてやり取りします。

この演習では、次の操作を行います。

- Copilot Agent Mode でプロジェクトを調査し、関連ファイルを特定して、複数のファイルを連携して変更します。
- UI とデータ レイヤーにまたがる新機能を実装します。
- Copilot Agent Mode が生成した変更とテストをレビューしてから、コードベースにマージします。

## シナリオ

ゲームの一覧が増えてきたため、カテゴリと発行者で絞り込めるようにします。前の演習では発行者ヘルパーを追加しました。残りのデータ レイヤー、UI、テストの作業を Copilot Agent Mode で完了します。

## Tailspin Toys の Web サイトを起動する

変更を加える前に、Tailspin Toys の現在の機能を確認します。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディング プラットフォームです。ゲームを一覧表示し、その詳細を表示します。サイトは Astro アプリケーション 1 つで構成され、ビルド時に静的 HTML を生成します。ページは frontmatter 内で Drizzle ORM を使ってローカルの SQLite データベースを直接検索します。別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータ アクセス ヘルパーは `src/lib/` に置き、インタラクティブな機能は標準の DOM API を使う小さな Astro `<script>` で追加します。

### Web サイトを起動する

`npm run dev` タスクを使うと、Astro の開発サーバーを起動できます。GitHub Codespace で次の手順を実行します。

1. Codespace に戻ります。前の演習の後なので、`main` に戻っているはずです。
2. Codespace 内で <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 絞り込み機能用の新しいブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行し、Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro の開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルで <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら Astro サーバーのアドレス `http://localhost:4321` を選択し、Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost の URL を選択すると、自動的に `https://<your-codespace-name>-4321.app.github.dev/` にリダイレクトされます。これは Web サーバーを実行している Codespace へのプライベート トンネルです。

### Web サイトを確認する

Web サイトを起動したら、機能を確認します。

- **ホーム ページ**: ボードゲームの一覧、タイトル、画像、説明を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、そのタイトル、説明、発行者、カテゴリなどの詳細を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、Codespace に戻って Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な箇所では各手順で説明します。

Web サイトの初期実装は動作しますが、新しい機能を追加して改善しましょう。まず、テンプレートからプロジェクトを作成したときに自動で作成されたバックログの Issue を Copilot に表示させます。

1. Chat ビューのエージェント選択ドロップダウンから **Agent** を選びます。Agent は複数のファイルをまたぐ変更を計画・実装し、ターミナル コマンドを実行してツールを使います。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者が特定のモデルを推奨しているわけではありません。ワークショップの開発時に Claude Sonnet 4.5 を使ったため、比較的一貫した体験になることを期待して手順に含めています。ただし、LLM は確率的に動作するため、説明と異なる提案が表示されることがあります。これは通常の動作です。

> [!NOTE]
> 確率的な動作のため、Copilot が別の MCP コマンドを使うことがありますが、タスクは同様に完了できます。

3. 次のプロンプトを Copilot に送信して、バックログの Issue を表示します。

   ```plaintext
   GitHub リポジトリのバックログを表示してください。ユーザーに最も役立つと思われる項目を優先して、優先順位を付けるのを手伝ってください。
   ```

4. **Continue** を選択し、すべての Issue を一覧表示するコマンドを実行します。
5. 生成された Issue の一覧を確認します。

Copilot がユーザーにとって役立つと思われる項目を優先順位付けしたことを確認してください。

## 命令ファイルを確認する

コードの生成を始める前に、Copilot にコンテキストを与える命令ファイルを確認します。Web サイトに機能を追加する方法を説明する [user interface (UI) 命令ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使います。

1. Codespace で `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加の方針に関するガイダンスを確認します。次の内容が含まれています。
   - アーキテクチャの概要
   - コンポーネントの設計、テスト可能性、アクセシビリティの原則
   - Astro、Tailwind CSS、Drizzle など、ファイル種別に応じた命令へのリンク

> [!TIP]
> 命令ファイルから別の命令ファイルやプロジェクト内のファイルを参照できます。パスは命令ファイルからの相対パスです。命令を再利用し、複雑な内容を管理しやすい単位に分け、例やテンプレートを示せます。

## 絞り込み機能を実装する

絞り込み機能を追加するには、少なくとも次の 3 つの変更が必要です。

- データ レイヤー (`src/lib/`) に残りの絞り込みロジックを追加または調整します。
- 絞り込み動作のテストを追加または更新します。
- ゲーム一覧ページに絞り込み UI を追加します。

コードベースにマージする前にテストを実行し、成功させる必要があります。Copilot Agent Mode にこれらのタスクを依頼しましょう。

1. Copilot との現在の会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** の順に選択し、命令ファイルを追加します。

   ![UI 命令ファイルを選択する例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント選択ドロップダウンで、引き続き **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルが **Claude Sonnet 4.5** のままであることを確認します。
5. バックログの関連 Issue に基づいて機能を実装するよう、次のプロンプトを Copilot に送ります。

   ```plaintext
   関連する GitHub Issue の要件に基づいて、サイトに発行者とカテゴリによる絞り込みを追加してください。前の演習で追加した発行者ヘルパーを維持し、必要に応じて改善しながら、残りのデータ レイヤー、UI、テストの作業を完了してください。完了前にすべてのテストが成功することを確認してください。サーバーはすでに実行中なので、起動する必要はありません。
   ```

6. Copilot がプロジェクトを調べて、機能に関連するファイルを探す様子を確認します。データ レイヤー ヘルパー、UI、テストを特定し、ファイルを変更してテストを実行します。

   ![Copilot がプロジェクト ファイルを調査しているスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイル変更、テスト実行などを行うため、タスクの複雑さやコードベースによって数分かかることがあります。作業中はコード エディターに **Keep** と **Undo** が表示される場合があります。完了後はすべての変更に **Keep** または **Undo** が表示されるため、作業中に選択する必要はありません。

7. Copilot に求められたら **Continue** を選択し、テストを実行します。

   ![Copilot Chat ペインにテスト実行を確認するダイアログが表示されたスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、テストが失敗したりすることがあります。Copilot はタスクが完了し、エラーが見つからなくなるまで、コード生成とテストを繰り返します。

   ![Copilot Agent Mode の完了した Chat セッションを示すスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot やほかの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを起動したブラウザーに戻り、新しい機能を確認します。
11. 動作とコードのレビューが完了したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

Copilot Agent Mode を使って Tailspin Toys の Web サイトに機能を追加する方法を確認しました。この演習では、次の操作を行いました。

- UI とデータ レイヤーにまたがる新機能を実装しました。
- プロジェクトを調査し、関連ファイルを特定して、複数のファイルを連携して変更しました。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューしました。

次は、Playwright MCP サーバーで機能を[テストし、プル リクエストを作成します][next-lesson]。

### 追加の演習 — ページ分割を実装する

ゲーム一覧が増えるとページ分割が必要になります。この演習で学んだ方法を使い、Copilot にページ分割の実装を依頼してみましょう。次の点を検討してください。

- 既存の命令ファイルを使うなど、ベスト プラクティスに従います。
- 利用者がページ サイズを選べるようにするか、値を固定するかを決めます。
- 希望する実装に必要なガイダンスをプロンプトに含めます。
- Copilot に変更やコンテキストを伝え、反復して改善する必要がある場合があります。これは Copilot を使う通常のワークフローです。

## リソース

- [Copilot の ask、edit、agent モード: 機能と使い分け][choose-mode]
- [VS Code のエージェント モード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
