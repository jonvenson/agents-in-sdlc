---
title: "演習 1 - カスタム命令 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェント モード →][next-lesson]

生成 AI を使う際は、コンテキストが重要です。タスクを特定の方法で行う必要がある場合や、Copilot に伝えておくべき背景がある場合は、そのコンテキストを参照できるようにします。Copilot に特定のコンテキストを伝える方法はいくつかあります。中でも重要なのが、コード生成のガイダンスを提供する[命令ファイル][instruction-files]です。

この演習では、次の操作を行います。

- リポジトリのカスタム命令とパスに応じた命令ファイルを使い、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準を Copilot に伝える方法を確認します。
- 現在の命令のまま、絞り込み機能用の最初のデータ部分 (発行者ヘルパー) を作成します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。
- 同じプロンプトを再実行し、生成コードが新しい標準に沿う様子を確認します。
- 命令の更新と絞り込み機能の一部を `main` にコミットし、Copilot が次の演習で新しいガイダンスを使えるようにします。

> [!CAUTION]
> 生成コードが設定した標準の一部に従わないことがあります。Copilot は確率的に動作します。この演習では、命令を更新した後の動作の**傾向**を確認します。出力が文字単位で同じになることは期待しません。

## 命令ファイル

### シナリオ

Tailspin Toys には、開発に関するガイドラインと要件があります。たとえば、次のとおりです。

- データ レイヤーには必ずユニット テストを用意します。
- UI はダーク モードにし、現代的な見た目にします。
- コードには TSDoc のドキュメント コメントを追加します。
- 各ファイルの先頭に、ファイルの機能を説明するコメント ブロックを追加します。

命令ファイルを使い、Copilot がこれらの開発方針に沿ってタスクを実行できるようにします。

### カスタム命令

カスタム命令を使うと、コーディング スタイルや要件に関するコンテキストを Copilot に伝え、より適切な提案やコードを生成できるようにします。推奨するコーディング規則、ライブラリ、コードに含めるコメントなどを指定できます。リポジトリ全体、または特定のファイルやタスクに命令を設定できます。

命令ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に渡されます。Copilot Chat へのほとんどのリクエストに関係する、プロジェクト レベルの情報を記載します。技術スタック、プロジェクトの概要、ベスト プラクティス、全体に適用するガイダンスなどが含まれます。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別に命令を設定するために作成できます。TypeScript や Astro などの言語、UI コンポーネントの作成、ユニット テストの追加といったタスクに使えます。

> [!NOTE]
> IDE で命令ファイルが使われるのは Copilot Chat のコード生成であり、コード補完や次の編集候補ではありません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルの命令と `applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方をコード生成に使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準の命令ファイルにも対応しています。詳細は[カスタム命令のサポート][custom-instructions-support]を参照してください。

### 命令ファイルを管理するためのベスト プラクティス

命令ファイルの作成方法をすべて説明するには、この演習の範囲を超えます。ただし、このサンプル プロジェクトには代表的な構成が含まれています。基本的には、次の点を意識してください。

- `copilot-instructions.md` には、プロジェクトの概要、構成、全体に適用するコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` には、ユニット テスト、Astro コンポーネント、データ レイヤーなどのファイル種別や、特定のタスクに関する命令を記載します。
- 自然な言葉を使い、明確なガイダンスと、良いコード・避けるべきコードの例を示します。

命令ファイルの唯一の正解や、AI の唯一の使い方はありません。プロジェクトで試しながら、最適な方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、十分な命令ファイルを用意してください。このプロジェクトには [UI の更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けのファイルがあります。
>
> Copilot に命令ファイルを生成させることもできます。VS Code の **Configure Chat → Generate Agent Instructions** や Copilot CLI の `/init` など、各環境で方法が異なります。必要な場合は、利用中の環境に合わせたレッスンを参照してください。
>
> テンプレートやひな形を探している場合は、命令ファイル、カスタム エージェントなどが集まった [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム命令ファイルを確認する

このリポジトリには、コアの `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開いて確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には **GitHub Actions Workflows** のガイダンスもあります。これらの命令は、Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開き、内容を確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの命令があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、リポジトリのルートからの glob を指定し、命令を適用するファイルを決めています。たとえば `**/*.test.ts` に一致する TypeScript のテスト ファイルが対象です。
5. このプロジェクトでユニット テストを作成する際の命令を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` などの別の命令ファイルや、プロジェクト内のファイルへのリンクを確認します。大きな命令を再利用できる小さなファイルに分け、コード生成の参考例を示せます。ここに記載されたパスは、リポジトリのルートではなく命令ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションではコーディング標準を説明していますが、コード内のドキュメントはまだ必須ではありません。次の手順で、TSDoc のドキュメント コメントとファイル ヘッダーのルールを追加します。

## 変更用ブランチを作成する

ベスト プラクティスに従って、変更用ブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 命令を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、Codespace に戻って Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な箇所では各手順で説明します。

カスタム命令の影響を確認するため、まず現在の命令ファイルのままでプロンプトを送ります。その後、命令を更新して同じプロンプトを再送信し、違いを確認します。

1. 前の演習で開いたエディター タブを閉じ、Copilot が必要なコンテキストだけを使うようにします。
2. `src/lib/publishers.ts` を開き、ヘルパーの配置場所を Copilot に伝えます。
3. Chat ビューのエージェント選択ドロップダウンから **Agent** を選択し、Copilot がファイルを変更できるようにします。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   src/lib/publishers.ts を作成または更新して、すべての発行者の名前と ID を返すデータ アクセス ヘルパーを追加してください。ファイルを変更してください。
   ```

5. Copilot はプロジェクトを調査し、ヘルパー ファイルとテストなどのコードを更新します。
6. 提案されたヘルパーが、最初の引数に `db` クライアントを受け取り、型付きの発行者配列を返す関数であることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ レイヤー規約に基づいています。
7. 提案されたコードに TSDoc コメントとファイル レベルのコメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくてもドキュメント コメントが追加される場合があります。その場合も問題ありません。命令を更新した後に動作の一貫性が改善されることがこの演習の目的です。

## リポジトリ全体に適用する標準を追加する

`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を伝えるファイルです。コード提案を改善するため、リポジトリのコーディング標準を記載します。

1. `.github/copilot-instructions.md` を開き直します。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。コーディング標準が記載されていますが、コード内のドキュメントに関するルールがありません。そのため、生成されたヘルパーにドキュメント コメントがありませんでした。
3. 既存の標準のすぐ下に、次の内容を追加します。

   ```markdown
   - エクスポートする関数には、目的、パラメーター、戻り値を説明する TSDoc コメントを記述してください。
   - import 文やコードより前に、ファイルの目的を説明するコメント ブロックを追加してください。
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリ全体に適用する命令は `.github/copilot-instructions.md` に、言語やファイル種別、タスクに応じた命令は `*.instructions.md` に追加できます。ここで追加したドキュメント コメントのルールのように、プロジェクト全体に適用する標準にはリポジトリ レベルのファイルが適しています。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話を新しくします。
2. Copilot が適切なファイルに注目するよう、もう一度 `src/lib/publishers.ts` を選択します。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   src/lib/publishers.ts を作成または更新して、すべての発行者の名前と ID を返すデータ アクセス ヘルパーを追加してください。ファイルを変更してください。
   ```

4. 提案されたファイルの先頭に、次のようなコメント ブロックが追加されていることを確認します。

   ```typescript
   /**
    * Tailspin Toys Crowd Funding プラットフォームの発行者データ アクセス ヘルパー。
    * データベースから発行者情報を取得する関数を提供します。
    */
   ```

5. 提案された関数に、次のような TSDoc コメントが含まれていることを確認します。

   ```typescript
   /**
    * ID と名前を含むすべての発行者の一覧を返します。
    *
    * @param db - Drizzle データベース クライアント。
    * @returns 発行者オブジェクトの配列に解決される Promise。
    */
   ```

新しいプロジェクト標準に従うよう Copilot をガイドし、次の演習で利用する実際のコードに適用しました。

## 命令をコミットしてブランチをプッシュする

命令ファイルもリポジトリ内のほかのファイルと同じように、ソース管理で管理します。命令の更新とブランチをコミットしてプッシュしましょう。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押し、新しいターミナルを開きます。
2. ターミナルで `git status` を実行し、命令の更新とヘルパーの変更があることを確認します。
3. 命令の更新と、Copilot がヘルパーの基盤用に変更したすべてのファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にほかの関連ファイル (テストなど) が表示される場合は、それらも追加します
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プル リクエストを作成してマージする

ブランチをプッシュしたら、バックログにあるドキュメント標準の Issue に関連付けてプル リクエストを作成します。手動で行うこともできますが、すでに接続されている GitHub ツールを Copilot に使わせます。該当の Issue を検索し、Issue を完了する PR を作成して、マージを依頼します。

> [!NOTE]
> Copilot に GitHub 上の操作を依頼するのは、この演習が初めてです。プロジェクト テンプレートでは GitHub のツールがあらかじめワークスペースに設定されているため、追加のセットアップは不要です。Copilot がツールを初めて使うときに、VS Code で GitHub へのサインインを求められることがあります。画面の指示に従って許可してください。後の演習では、この接続に使われる Model Context Protocol について学びます。

1. Codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント選択で **Agent** が選択されていることを確認します。
3. 命令ファイルの更新に関する Issue を探し、現在のブランチから PR を作成するよう Copilot に依頼します。命令の更新と、絞り込み機能で使う発行者ヘルパーの基盤の両方を説明に含めます。

   ```plaintext
   命令ファイルの更新に関する Issue を探してください。現在のブランチから新しい PR を作成し、その Issue を完了することを説明してください。また、今後の絞り込み機能の作業に向けて発行者ヘルパーの基盤も追加したことを記載してください。
   ```

4. Copilot が Issue を探して PR を作成します。
5. Copilot に代わって GitHub の操作を実行する許可を求められた場合は、コマンドを確認し、問題がなければ **Allow** を選択します。
6. PR が作成されたら、次のプロンプトでマージし、ブランチを `main` に戻すよう Copilot に依頼します。

   ```plaintext
   PR を main にマージしてください。その後、ローカルで main に戻り、最新のコードを pull して更新してください。
   ```

7. Copilot に代わって GitHub の操作とシェル コマンドを実行する許可を求められた場合は、コマンドを確認し、問題がなければ **Allow** を選択します。

GitHub Copilot の支援を使って、プル リクエストを作成してマージできました。

## まとめと次のステップ

Copilot が命令ファイルからコンテキストを取得する方法を確認し、VS Code の Copilot Chat を使って次の操作を行いました。

- 既存の命令のままでコード生成プロンプトを送信し、Copilot の出力を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加しました。
- 同じプロンプトを再実行し、生成コードが新しい標準に沿う様子を確認しました。
- 命令の更新とヘルパーの基盤を `main` にコミットし、次の演習で使えるようにしました。

次は、Copilot がコードベース全体に新機能を追加するときに、[エージェント モード][next-lesson]で命令を活用します。

## リソース

- [GitHub Copilot のカスタマイズ用命令ファイル][instruction-files]
- [カスタム命令を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム命令を改善する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム命令][personal-instructions]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
