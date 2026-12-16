# ASSISTANTS.md 仕様

[English](README.md)

人が通読するマニュアルを作らず、利用者の AI アシスタントに、製品のリポジトリの資料を読ませて答えさせる方式があります。この方式を「ASSISTANTS.md 方式」と呼びます。利用者は、AI アシスタントに、入口のファイル `ASSISTANTS.md` の URL、使っているバージョン、したいことを渡します。AI アシスタントは、入口の案内に従って、そのバージョンの資料とソースを読んで答えます。

このリポジトリは、製品がこの方式を採るときに満たす要件を定めた「ASSISTANTS.md 仕様」を公開しています。仕様が定めるのは資料の側の条件で、AI が正しく答えることは要件にしていません。

HanaLima の実例と、資料の関係を示す図は、[紹介ページ](https://izawa.github.io/assistants.md/index.ja.html)にあります。

- 仕様の本文: [SPEC.ja.md](SPEC.ja.md)（英語の翻訳は [SPEC.md](SPEC.md)）
- 入口のひな型: [templates/ASSISTANTS.ja.md](templates/ASSISTANTS.ja.md)
- 自己確認の確認表: [templates/self-check.ja.md](templates/self-check.ja.md)
- 準拠を宣言した製品: [PRODUCTS.md](PRODUCTS.md)
- バージョンごとに変えた点: [CHANGELOG.ja.md](CHANGELOG.ja.md)

いまのバージョンは 1.1 です。

## 自分の製品で採る手順

1. [SPEC.ja.md](SPEC.ja.md) の 2 章（必須の要件 M1〜M6）を読みます。
2. [templates/ASSISTANTS.ja.md](templates/ASSISTANTS.ja.md) を、製品のリポジトリの直下に `ASSISTANTS.md` として写し、`<…>` を埋めます。
3. README に、入口の URL と、利用者が AI アシスタントに渡すものを書きます。
4. [templates/self-check.ja.md](templates/self-check.ja.md) を写し、仕様の 7 章の手順で確かめて、結果を公開します。
5. README に準拠の宣言を書きます。仕様は、タグかコミットに固定した URL で指します。1.1 のタグの URL は `https://github.com/izawa/assistants.md/blob/v1.1/SPEC.ja.md` です。

ひな型と確認表は、Raw の表示から写してください。GitHub の整形した表示では、`<…>` の一部が消えます。

準拠は作者の自己申告です。このリポジトリも、ほかの誰も、製品を審査したり認めたりしません。

## バージョンとタグ

- タグは `v1.0` の形で、公開したタグは付け替えません。1.0 より前は草案（0.1〜0.3）でした。
- 要件か判定の方法を変えたために、以前のバージョンに準拠した製品が、入口や資料を直さなければ準拠できなくなる変更では、1.0 から 2.0 のように、最初の数を上げます。仕様のバージョンの書き換えと、自己確認のやり直しだけで済む変更は、これに当たりません。
- それ以外の変更では、1.0 から 1.1 のように、2 番目の数を上げます。推奨の要件を足す、説明を補う、ひな型と確認表を直す変更が、これに当たります。
- 誤字と事実の誤りは `main` で直し、変更履歴に書いて、次のバージョンに入れます。
- 以前のバージョンや草案への準拠の宣言は、そのまま有効です。草案 0.3 は、このリポジトリに移す前、HanaLima のリポジトリで公開していました。以前の URL は [CHANGELOG.ja.md](CHANGELOG.ja.md) にあります。

## 言語

日本語の文書が元で、英語の文書はその翻訳です。食い違うときは、日本語の文書に従います。

## 背景と評価

方式は、macOS アプリの [HanaLima](https://github.com/izawa/HanaLima) で始まりました。考え方と、AI に答えさせた評価の記録は、[HanaLima の docs/23](https://github.com/izawa/HanaLima/blob/v0.24.1/docs/23-ai-readable-manual.md) にあります。評価から言えることと言えないことは、[HanaLima の docs/25 の 9 章](https://github.com/izawa/HanaLima/blob/v0.24.1/docs/25-ai-guide-spec.md)にまとめてあります。群を分けて比べる評価をしたのは HanaLima だけで、CLI ツールとライブラリでは評価していません。

## 意見と変更

意見は、このリポジトリの Issue で受け付けます。要件について書くときは、要件の ID（M2、R8 など）、困った製品と操作、いまの記述では判定できない理由を書いてください。採るかどうかは作者が決め、理由を Issue に書きます。採った変更は CHANGELOG に記録します。

準拠を宣言した製品を [PRODUCTS.md](PRODUCTS.md) に載せたいときも、Issue かプルリクエストで知らせてください。載せることは、準拠の条件ではありません。

## ライセンス

仕様の文章（このリポジトリのうち `templates/` の外のファイル）は [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) で公開します。`templates/` の中のひな型と確認表は [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) で公開するので、表示なしに写して書き換えられます。
