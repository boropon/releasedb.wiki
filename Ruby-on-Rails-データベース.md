### １．マイグレーションファイルの作成
データベースに変更を指示するためのファイルをマイグレーションファイルという。  
マイグレーションファイルを作成するコマンドは以下の通り。
```
rails g model Post content:text
```
db/migrate/xxxx.rbが作成される。（マイグレーションファイル）  
app/models/xxxx.rbが作成される。（モデル定義）  
### ２．テーブルの作成
以下のコマンドでマイグレーションファイルに記載された通りにテーブルを作成する。
```
rails db:migrate
```
### ３．モデル
アプリケーションクラスを継承したクラス。  
インスタンスを使って、データベースを操作できる。  

データの保存
```
tweet_app $ rails console
post1 = Post.new(content: "今日からProgateでRailsの勉強するよー！")
post1.save
または
Post.create(content: "今日からProgateでRailsの勉強するよー！")
```

先頭データの取り出し
```
tweet_app $ rails console
post = Post.first
post.content
```

全データの取り出し
```
tweet_app $ rails console
posts = Post.all
posts[0].content
```

### ４．データベースへのアクセス
```
rails db                   # データーベースへの接続
.tables                    # テーブル一覧表示
select * from テーブル名    # テーブルの中身を確認
.quit                      # 終了
```
### ５．初期データの設定
初期データはdb/seeds.rbに記載する。
```ruby
例えば
5.times do |i|
  Post.create(title: "title #{i}", body: "body #{i}")
end
```
### ６．データベースの作り直し
```
rails db:migrate:reset
```
初期データのDBへの入力
```
rails db:seed
```