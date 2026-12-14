---
title: "レッスン 4 - カスタム命令で Copilot をガイドする"
description: "リポジトリの命令を確認し、ドキュメントの標準を追加して、絞り込み機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使う際は、コンテキストが重要です。特定の方法でタスクを実行する必要があるなら、その指針を Copilot が利用できるようにします。[命令ファイル][instruction-files]では、必要なコードだけでなく、その構造も指定できます。絞り込み機能を実装したので、Copilot が参照した命令を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次の操作を行います。

- リポジトリの命令とパスに応じた命令ファイルがエージェントに読み込まれる方法を確認します。
- コーディング標準が守られるよう、命令ファイルを更新します。
- 命令ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys には、開発に関するガイドラインと要件があります。たとえば、次のとおりです。

- コメントでは、コードの言い換えではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` のエクスポート関数には、目的、パラメーター、戻り値を TSDoc/JSDoc で記載します。`db` 引数を注入できる場合は、その引数についても記載します。
- 再利用可能な Astro コンポーネントでは `Props` の契約を説明し、関連コードが変わったときはコメントも更新します。
- 既存のフォーマットと lint のガイダンスを維持します。

命令ファイルを使い、Copilot がこれらの開発方針に沿ってタスクを実行できるようにします。

## 命令ファイル

カスタム命令を使うと、コーディング スタイルや要件を Copilot に伝え、より適切な提案やコードを生成できるようにします。推奨する規則、ライブラリ、コードに含めるコメントなどを指定できます。リポジトリ全体、または特定のファイルやタスクに命令を設定できます。

命令ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへのすべてのリクエストで Copilot に渡されます。Copilot CLI へのほとんどのリクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル種別、タスクに関するガイドラインを記載します。

> [!NOTE]
> ほかの命令形式とそのサポート状況は、環境によって異なります。形式に依存する前に、[カスタム命令のサポートに関するリファレンス][custom-instructions-support]を確認してください。

## このプロジェクトの命令ファイルを確認する

スターター プロジェクトには、すでに命令ファイルが用意されています。変更を加える前に、現在の内容とその影響を確認しましょう。

1. Codespace に戻ります。
2. Codespaces のエディターで (ターミナルではなく) `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディング ガイダンスを確認します。これらの命令は、このリポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの命令が含まれています。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、命令の適用対象となるファイルを決める glob を指定しています。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの命令ファイルやプロジェクト内のファイルへのリンクを確認します。大きな命令セットを再利用可能な小さなファイルに分け、Copilot に参考例を示せます。

## チームの方針に合わせて命令ファイルを更新する

既存のファイルはよい出発点ですが、追加のルールが必要です。コアの `copilot-instructions.md` を変更し、新しく生成される TypeScript に TSDoc コメントが追加されるようにします。

1. `.github/copilot-instructions.md` で、**Code formatting guidance** というセクションを探します。35 行目付近にあります。
2. 最後の箇条書きとして、次の内容を追加します。

   ```markdown
   - 新しい TypeScript コードには、ドキュメントとして TSDoc コメントを記述してください。
   ```

変更は自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話の開始時にリポジトリの命令を読み込みます。更新した命令を保存したら、絞り込み機能のコンテキストを保ったまま、新しいガイダンスが読み込まれるよう会話を終了して再開します。

1. 絞り込み機能の会話が開いている場合は、`/exit` を入力して終了します。Copilot CLI が会話を自動的に保存します。
2. `game-filters-cli` ブランチで、リポジトリのルートから保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   選択を求められた場合は、絞り込み機能の会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 更新したガイダンスを適用するよう Copilot に依頼します。

   ```plaintext
   命令とコードのガイダンスを更新しました。生成したコードをガイダンスに合わせて更新してください。
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントが追加され、その説明がコードの内容と一致することを確認します。

## まとめと次のステップ

Copilot CLI が命令ファイルからコンテキストを読み込む方法を確認し、新しい標準を機能に適用しました。具体的には、次の操作を行いました。

- リポジトリの命令とパスに応じた命令ファイルがエージェントに読み込まれる方法を確認しました。
- コーディング標準が守られるよう、命令ファイルを更新しました。
- 命令ファイルがコードに与える影響を確認しました。

次は、再利用可能な quality-checks スキルを[カスタマイズして実行し][next-lesson]、lint とテストを一貫して実行する方法を学びます。

## リソース

- [Copilot CLI にカスタム命令を追加する][instruction-files]
- [カスタム命令のサポート][custom-instructions-support]
- [カスタム命令を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
