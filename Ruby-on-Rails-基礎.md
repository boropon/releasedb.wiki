### １．Railsアプリケーションの作成
`> rails new アプリケーション名`
### ２．サーバー起動
`> rails server`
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