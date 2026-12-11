# Links Policy

`links/` は、サイトのリンク集ページを置く場所です。リンクは Markdown の箇条書きで書きます。表示時に `assets/js/link-tiles.js` が箇条書きをタイルに変換します。

## Page Structure

`/links/` の1ページとして公開し、メニューバーには Links を1項目だけ置きます。ファイルの行数上限（200 行）に収めるため、`links/index.md` には H1・H2 見出しと導入文だけを置き、H2 ごとのリンク一覧（H3 と箇条書き）は `_includes/links/` の Markdown に分けて、`{% include links/section.html file="links/<name>.md" %}` で読み込みます。

| H2 | 本文のファイル |
| --- | --- |
| Research & Work | `_includes/links/research-work.md` |
| Development | `_includes/links/development.md` |
| Hobby & Life | `_includes/links/hobby-life.md` |
| Sendai | `_includes/links/sendai.md` |

`_includes/links/*.md` の frontmatter は doc-lint 用の `description` だけです。`section.html` が最初の閉じ `---` までを取り除くため、本文には出ません。H2 見出しは `index.md` に残すので、メニューの目次（`_includes/nav-link.html`）と `/links/#research--work` などのアンカーは変わりません。

H2 は次の順序とし、従来の分類（Seminars、Media、Transit など）はその下の H3 に置きます。

1. Research & Work
2. Development
3. Hobby & Life
4. Sendai

旧 URL `/links/research/`、`/links/other/`、`/links/sendai/` は、各 HTML のリダイレクトから統合ページの対応する H2 に移動します。リンク本文は重複して管理しません。

## Basic Policy

- メニュー表示と見出しは英語で統一します。
- 新しい分類（H3）は、該当する H2 の `_includes/links/*.md` に追加します。新しい H2 は `index.md` に見出しと導入文を足し、include 先のファイルを作ります。
- 本文幅は通常のページと同じにし、フロントマターの `link_tiles: true` を維持します。
- JavaScript が無効でも、通常のリンク付き箇条書きとして読めます。

## Link Format

小見出し（`###`）ごとにグループを作り、箇条書きでリンクを並べます。

~~~markdown
### Transit

* [表示名](https://example.com/): 短い補足（補足は省略可）
~~~

- 項目は `[タイトル](URL)` の形が必須です。補足は `: ` の後ろに書きます（全角コロンも可）。
- リンクを含まない項目が1つでもある箇条書きは、タイル化されず通常のリストのままになります。
- リンクは新しいタブで開きます（`link-tiles.js` が `target="_blank"` と `rel="noopener noreferrer"` を付けます）。
- JavaScript が無効の環境では、リンク付きの通常の箇条書きとして表示されます。
- 同じサイトに PC 用とスマホ用がある場合は、タイトルに `（PC）`、`（スマホ）` を付けて別項目にします。
