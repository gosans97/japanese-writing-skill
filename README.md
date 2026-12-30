# Japanese Writing Skill

**AIが生成する短文の羅列を、自然な流れのある日本語に。**

一文ずつ読めばおかしくない。それなのに、続けて読むと「なぜここでこの話が出てくるのか」と引っかかる。そんな日本語を推敲するためのCodexスキルです。

`$japanese-writing` は、前の文で何を伝え、次の文で何を加えるのかを確かめます。書き手の語り口を保ちながら、離れた説明を近づけたり、段落の順番を入れ替えたりして、話の流れを整えます。

[English quick start](#english-quick-start) · [スキルの内容](skills/japanese-writing/SKILL.md) · [MIT License](LICENSE)

## 推敲の例

**修正前**

> 講演後に質問が届きました。次の講演でも同じ図を使います。図の読み方でつまずいた方が何人もいました。今度は順を追って説明するつもりです。

**修正後**

> 講演後に届いた質問を読むと、一つの図の読み方でつまずいた方が何人もいました。そこで、次の講演でもその図を取り上げ、今度は順を追って説明するつもりです。

「何人も同じ図でつまずいた」と先に分かれば、次の講演でその図を取り上げる理由が伝わります。

### 短い文を生かす場面

「来ない。まだ来ない。」という二文には、待ちくたびれた人の気持ちが表れています。こうした反復や意図的な間は残します。

「案内文を変えた。翌月、問い合わせが減った。」という二文も、因果関係が分からないまま「その結果」でつなぐと意味が変わります。理由を説明するための材料が足りない場合は、書き手に確認します。

[段落のつなぎ方や曖昧な指示語の修正例を見る](skills/japanese-writing/references/flow-examples.md)

## 使い方

次のように依頼し、続けて原稿を貼り付けてください。

> `$japanese-writing` 短文が続いて話が飛ぶところを直してください。私の語り口を残し、推敲後の本文だけを返してください。

| 目的 | 依頼例 |
|---|---|
| 段落の推敲 | `$japanese-writing` 第2段落から第3段落への流れを整えてください。冒頭の一文は残してください。 |
| 指摘のみ | `$japanese-writing` 読者が話を見失いそうな箇所と理由だけを教えてください。本文は変更しないでください。 |
| 初稿の作成 | `$japanese-writing` このメモから、なぜ試行が必要かが伝わる短い提案メールを書いてください。 |

記事、エッセー、報告書、提案書、メールなどに使えます。読み手や字数、残したい一節があれば、依頼に添えてください。

## Codexへの導入

[このリポジトリのZIP](https://github.com/gosans97/japanese-writing-skill/archive/refs/tags/v0.1.0.zip)をダウンロードして展開するか、リポジトリをクローンします。macOSやLinuxでは、展開したフォルダの直下で次のコマンドを実行してください。

```sh
(
  set -eu
  src=skills/japanese-writing
  base="$HOME/.agents/skills"
  dest="$base/japanese-writing"
  test -f "$src/SKILL.md"
  for path_to_check in "$dest" "${CODEX_HOME:-$HOME/.codex}/skills/japanese-writing"
  do
    if [ -e "$path_to_check" ] || [ -L "$path_to_check" ]; then
      printf 'Already installed at %s\n' "$path_to_check" >&2
      exit 1
    fi
  done
  mkdir -p "$base"
  mkdir "$dest"
  cp -R "$src/." "$dest/"
)
```

[Codexのユーザー用スキル](https://developers.openai.com/codex/skills/)としてインストールします。同名のフォルダやリンクが上記の確認先にある場合は上書きせずに停止します。導入後は `$japanese-writing` を指定して使います。一覧に表示されない場合はCodexを再起動してください。

## 原稿と修正履歴の扱い

スキル本体は文章の判断基準をまとめたものです。原稿を別のサービスに送るスクリプトや、修正履歴を自動で収集する機能は含みません。入力する情報は、利用するAIサービスの設定や所属先のルールに合わせてください。

今回の修正を次の原稿にも生かすには、[著者の好みと修正の記録](skills/japanese-writing/references/author-preferences.md)を参照してください。例文はすべて架空です。

## English quick start

Japanese Writing Skill helps Codex revise Japanese prose when each sentence reads well on its own but the ideas feel disconnected. It preserves the writer’s voice, keeps intentional pauses, and flags gaps that would require inventing an explanation.

Download and extract the ZIP linked above, then run the shell block from the repository root on macOS or Linux. It stops if it finds an existing installation in either of the directories it checks. Restart Codex if the skill does not appear.

Paste your Japanese draft after a request like this one.

> `$japanese-writing` Improve the flow between sentences and paragraphs. Preserve my tone and any uncertainty in the original. Return only the revised Japanese text.

For feedback only, ask Codex to identify where the argument becomes hard to follow and leave the draft unchanged. The instructions and worked examples are in Japanese.

## License

[MIT License](LICENSE) · Copyright © 2026 gosans97
