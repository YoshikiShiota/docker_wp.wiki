# やりたいこと
下記記事のようにWPを記事の入稿機能だけをもったバックエンドサーバーとして用意して、Viewをvue.jsで作成する  
[React SSR＋WordPress REST APIをDocker Composeで試す](https://qiita.com/KeitaMoromizato/items/37a732831ed21a9ef318)

## wsl2導入方法
[WSL2導入｜WinアップデートからWSL2を既定にするまでのスクショ](https://qiita.com/tomokei5634/items/27504849bb4353d8fef8)

## wsl2 + docker 環境構築
[Windows 10 Home で WSL 2 + Docker を使う](https://qiita.com/KoKeCross/items/a6365af2594a102a817b)

## docker-compose で wp 構築
[docker-composeでWordpressの構築 (Windows)](https://qiita.com/pochopocho13/items/b13462d2606cda34c02f)

![docker_wp](https://user-images.githubusercontent.com/31162999/89733080-f55d5580-da8d-11ea-8f05-040b63eaffb9.JPG)

## docker コンテナ
シャットダウンするとコンテナ停止するので使用する際は起動  
[Dockerコンテナの作成、起動〜停止まで](https://qiita.com/kooohei/items/0e788a2ce8c30f9dba53)

## カスタム投稿タイプの追加
`functions.php` から

## WP REST API プラグイン追加
[公式ドキュメント](https://ja.wp-api.org/)  
※設定 > パーマリンク設定 > 共通設定を投稿名 に変更しないとプラグインが動かない

ローカル環境での記事取得  
http://localhost:8001/wp-json/wp/v2/news


