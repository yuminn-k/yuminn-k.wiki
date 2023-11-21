# 3-AD

`3-AD`は`Github Actions`を活用して個人技術ブログにあるポストを毎日3つずつランダムに選んでGithubのREADME.mdを更新してくれるプロジェクトです。

## 機能
- 毎日3つのブログポストをランダムに選定
- 選定されたブログポストをGithubのREADME.mdに更新

## 構造
<p align="center">
<img width="888" alt="스크린샷 2023-11-21 오전 11 32 12" src="https://github.com/yuminn-k/yuminn-k/assets/55650732/3623d25b-409a-4508-8411-077e69632e36">
</p>

## 使用方法
1. `.github/workflows/get_post.yml`を自分のリポジトリに追加します。
2. `blog_posts_scraper.py`と`update_readme.py`を自分のリポジトリに追加します。
3. `README_template.md`を使ってREADME.mdを作成します。
4. Github Actionsを有効にして、毎日スケジュールが実行されるように設定します。

## コード説明

### .github/workflows/get_post.yml
- 毎日15時（UTC）に実行するようにスケジュールが設定されています。
- まず、Pythonをインストールして、Git設定をします。
- `actions/checkout@v2`を使ってリポジトリをチェックアウトします。
- 必要な依存関係をインストールして、`blog_posts_scraper.py`を実行してブログポストをスクレイピングします。
- スクレイピングしたデータを基に `update_readme.py` を実行してREADME.mdを更新します。

### blog_posts_scraper.py
- ブログのURLとCSS Selectorを環境変数から取得します。
- BeautifulSoupを使ってそのURLからポストをスクレイピングします。
- スクレイピングしたポストの中からランダムに3つを選択してJSONファイルとして保存します。

### update_readme.py
- 保存したJSONファイルを読み込んでREADME.mdを更新します。
- ポストのタイトルをクリックすると、そのポストに移動できるようにリンクを設定します。

### README_template.md
- README.mdのテンプレートファイルです。
- `{posts}` の部分が `update_readme.py` によってランダムに選択されたポストに置き換えられます。

## 注意事項
- ブログの構造やCSS Selectorが変更された場合、スクレイピングが正常に動作しない場合があります。
- スクレイピング対象となるブログのアドレスとCSS Selectorは環境変数で設定する必要があります。

## 貢献
- 課題提出、プルリクエストなどによる貢献を歓迎します。