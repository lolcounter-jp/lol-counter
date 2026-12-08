# LoLカウンター検索（GitHub Pages用サイト一式）

全173チャンピオンの個別ページ・画像・サイトマップまで入った、公開中のサイトそのまま一式です。
リンクはすべて相対パスで作られているので、置き場所を変えてもそのまま動きます。

## 想定の公開先

- GitHubアカウント: totoworks
- リポジトリ名: lol-counter（Public）
- 公開URL: https://lolcounter-jp.github.io/lol-counter/

※リポジトリ名を変えた場合は、index.html・各チャンピオンページの og:image、
sitemap.xml、robots.txt に書かれている `https://lolcounter-jp.github.io/lol-counter/`
の部分を新しいURLに置き換えてください（ページ同士のリンクは相対パスなので置き換え不要です）。

## GitHubへの上げ方

1. GitHubで新しいリポジトリ「lol-counter」を Public で作成（README等は追加しない）
2. このZIPを解凍し、中身をすべてリポジトリ直下にアップロード
   （index.html がリポジトリ直下に来る形。フォルダごと入れないこと）
3. リポジトリの Settings → Pages → Build and deployment で
   Source: Deploy from a branch / Branch: main / フォルダ: / (root) を選んで Save
4. 数分後に https://lolcounter-jp.github.io/lol-counter/ で公開されます

## Google Search Console（公開後）

1. Search Consoleで「URLプレフィックス」プロパティを新規追加し、
   https://lolcounter-jp.github.io/lol-counter/ を入力
2. 所有権の確認は「HTMLタグ」方式を選択。発行された確認タグ（metaタグ）を
   index.html の <head> 内に入れて再アップロードする
   ※現在 index.html に入っている確認タグは旧muse.ai公開用のものなので、
   新しいプロパティ用に差し替え／追加が必要です
3. 確認できたら「サイトマップ」で sitemap.xml を送信
4. トップページと主要チャンピオンページを「URL検査 → インデックス登録をリクエスト」

## 中身

- index.html … トップページ（検索・一覧）
- icon.webp … サイトアイコン
- assets/champion/*.html … チャンピオン別ページ（173ページ）
- assets/champions/*.png … チャンピオン画像（173枚、ブランドは差し替え済みのスプラッシュアート切り抜き）
- assets/hero-bg.webp … トップの背景画像
- sitemap.xml / robots.txt … ルート版（Search Console用）と assets版の両方入り
- .nojekyll … GitHub Pagesでそのまま配信するための空ファイル

## 免責文について

各ページのフッターにRiot Games公式の免責文（日英）が入っています。
本サイトはRiot Gamesの公式サイトではなく、ファンサイトです。
