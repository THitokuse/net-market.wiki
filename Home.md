# mentor Q&A
## Github
* fork時の作業フローが分からない
## Database design
### association
* 親子関係の判断がつかない
* 自己結合モデル(user,seller,buyer)の実装
* sizeは何とどう関係しているのか
### categories
* 大カテゴリ、中カテゴリ、小カテゴリを表現するにはどのような設計があるのか
* 隣接リストモデルによる実装、なぜアンチパターンとされているのか
* 経路列挙モデルによる実装
* 入れ子集合モデルによる実装
### other
* enumとは何か、実装方法
* ActiveHashとは何か、実装方法
## Deploy
### first deploy
* スクラムマスター(fork元)とデプロイ担当が違う場合の作業フローについて
* デプロイ担当のS3のキーを共有しないとローカルで画像が投稿できない問題の解決法
* nginx,unicornなどの今後よく見るべき設定ファイル、ログや使うコマンド
* serets.yml及びcredential.ymlの扱い方
### ssl(https)
* なぜ必要なのか、どのような方法があるのか
* 全てAWSを利用する場合の実装
* 全て無料で済ませる場合の実装
### other
* ローカルでは表示される画像が本番環境で表示されない
* rails sを行うことができない
## login & signup

## selling