### １．Railsアプリケーションの作成
```
> rails new アプリケーション名
```
Railsコマンド：http://railsdoc.com/rails
### ２．サーバー起動
```
> ip a
> rails server -b IPアドレス -d
```
停止する場合はkillコマンドを使う。  
```
> ps aux | grep puma
> kill -9 プロセス番号
```
ログはlog/development.logに出る。
### ３．scaffold（雛形作成）
```
> rails g scaffold Memo title:string body:text
> rails db:migrate
```
### ４．フォルダ構成
```
app
    assets
        config
        images
        stylesheets
    controllers  モデルとビューを繋ぐ
    models       データ
    views        画面
config
db
```
### ５．モデルの作成
```
rails g model Post title:string body:text
rails db:migrate
```
### ３．トップページの生成
`> rails generate controller home top`  
* app/views/home/top.html.erbが生成される。（ビュー）  
* app/controllers/home_controller.rbが生成される。（コントローラ）
* config/routes.rbにURLとコントローラ名#アクションが記載される。（ルーティング）
* app/assets/stylesheets/home.scssが生成される。（CSS）
### ４．Railsでページを表示するのに必要なもの
ページが表示されるまでに、ルーティング→コントローラ→ビューの順で処理される。
***
|要素|説明|
|:----|:----| 
|ビュー|ページの「見た目」を作るためのHTMLファイル<br>viewsフォルダの中に置かれる|
|コントローラ|ブラウザにビューを返す<br>controllersフォルダの中に置かれる<br>controller.rbのメソッドをアクションと呼ぶ<br>アクションと同じ名前のビューファイルをブラウザに返す<br>目的ごとにコントローラは分ける|
|ルーティング|ブラウザとコントローラをつなぐ<br>URLとコントローラ、アクションを関連付ける<br>config/routes.rbに記載される|
***
ビュー
```html
<div class="about-main">
  <h2>TweetAppとは</h2>
  <p>
    SNSサービスです。
    近況やつぶやきを投稿し、他のユーザーと楽しくコミュニケーションできます。
  </p>
</div>
```
コントローラ
```ruby
class HomeController < ApplicationController
  def top
  end
  def about
  end
end
```
ルーティング
```ruby
Rails.application.routes.draw do
  get "top" => "home#top"
  get "/" => "home#top"　　←後ろに/〇〇がないURLに対応するルーティング
  get "about" => "home#about"
end
```
### ５．CSS
app/assets/stylesheetsフォルダに入っている。  
```css
* {
  box-sizing: border-box;
}

html {
  font: 100%/1.5 'Avenir Next', 'Hiragino Sans', sans-serif;
  line-height: 1.7;
  letter-spacing: 1px;
}
・
・
・
```
### ５．画像の表示
publicフォルダに置くと、画像名だけで画像を表示できる。  
ファイル名の前にスラッシュが必要。
```css
.top-main {
  padding: 200px 0 100px;
  text-align: center;
  position: absolute;
  top: 0;
  width: 100%;
  height: auto;
  min-height: 100%;
  color: white;
  background-color: #3ecdc6;
  background-repeat: no-repeat;
  background-position: center 50%;
  background-size: cover;
  background-image: url("/top.jpg");　　←スラッシュが必須
}
```
```html
<header>
  <div class="header-logo">
    TweetApp
  </div>
  <ul class="header-menus">
    <li>TweetAppとは</li>
  </ul>
</header>
<div class="about-main">
  <h2>TweetAppとは</h2>
  <p>
    SNSサービスです。
    近況やつぶやきを投稿し、他のユーザーと楽しくコミュニケーションできます。
  </p>
  <!--画像のコードを貼り付けてください-->
  <img class="about-img" src="/tweets.png">　　←スラッシュが必須
</div>
```
### ５．リンクの作り方
<a>タグでテキストを囲み、href=""の中にURL部分を記載する。
```html
<header>
  <div class="header-logo">
    <a href="/">TweetApp</a>
  </div>
  <ul class="header-menus">
    <li>
      <a href="/about">TweetAppとは</a>
    </li>
  </ul>
</header>
```
### ６．変数定義
viewでの変数定義は<% %>で囲む。  
変数の値表示は<%= %>で囲む。
```html
<% post1 = "今日からProgateでRailsの勉強するよー！" %>
<div class="main posts-index">
  <div class="container">
    <div class="posts-index-item">
      <%= post1 %>
    </div>
  </div>
</div>
```
each文も使える。
```html
<%
  posts = [
    "aaa",
    "bbb"
  ]
%>
<% posts.each do |post| %>
  <div class = "posts-index-item">
    <%= post %>
  </div>
<% end %>
```
アクションでの変数定義する場合は、インスタンス変数として定義する。  
参照するview側も、インスタンス変数として参照する。
```ruby
class PostsController < ApplicationController
  def index
    # viewで定義していた配列postsを@postsという変数名で定義してください
    @posts = [
      "今日からProgateでRailsの勉強するよー！",
      "投稿一覧ページ作成中！"
    ]
  end
end
```
```html
    <% @posts.each do |post| %>
      <div class="posts-index-item">
        <%= post %>
      </div>
    <% end %>
```
### ７．rails console
以下のコマンドで起動できる、irbみたいな感じ。
```
rails console
```

### ８．レイアウト
共通のHTMLを書いておく。  
views/layoutsフォルダにある。
```html
<html>
  <head>
    <title>TweetApp</title>
    <%= csrf_meta_tags %>

    <%= stylesheet_link_tag    'application', media: 'all', 'data-turbolinks-track': 'reload' %>
    <%= javascript_include_tag 'application', 'data-turbolinks-track': 'reload' %>
  </head>

  <body>
    <!-- ここにヘッダーを書いてください -->
    <header>
      <div class="header-logo">
        <a href="/">TweetApp</a>
      </div>
      <ul class="header-menus">
        <li>
         <a href="/about">TweetAppとは</a>
        </li>
      </ul>
    </header>
    <!-- 各ビューファイルは以下のyieldに代入され、application.html.erbの一部となる -->
    <%= yield %>
  </body>
</html>
```
### ９．link_toメソッド
<a>タグの代わりに、link_toでリンクの挿入が可能。
```html
<%= link_to("TweetAppとは", "/about") %>
```