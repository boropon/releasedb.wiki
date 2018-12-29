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