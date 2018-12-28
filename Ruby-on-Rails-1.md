### １．Railsアプリケーションの作成
`> rails new アプリケーション名`
### ２．サーバー起動
`> rails server`
### ３．トップページの生成
`> rails generate controller home top`  
* app/views/home/top.html.erbが生成される。（ビュー）  
* app/controllers/home_controller.rbが生成される。（コントローラ）
* config/routes.rbにURLとコントローラ名#アクションが記載される。（ルーティング）
### ４．Railsでページを表示するのに必要なもの
ページが表示されるまでに、ルーティング→コントローラ→ビューの順で処理される。
***
|要素|説明|
|:----|:----| 
|ビュー|ページの「見た目」を作るためのHTMLファイル<br>viewsフォルダの中に置かれる|
|コントローラ|ブラウザにビューを返す<br>controllersフォルダの中に置かれる<br>controller.rbのメソッドをアクションと呼ぶ<br>アクションと同じ名前のビューファイルをブラウザに返す|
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
  get "about" => "home#about"
end
```