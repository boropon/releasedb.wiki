### １．変数定義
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
### ２．データベース
データベースに変更を指示するためのファイルをマイグレーションファイルという。  
マイグレーションファイルを作成するコマンドは以下の通り。
```
rails g model Post content:text
```
db/migrate/xxxx.rbが作成される。　　
マイグレーションファイルに記載された通りにテーブルを作成する。
```
rails db:migrate
```