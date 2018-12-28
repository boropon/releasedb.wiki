### １．Railsアプリケーションの作成
`> rails new アプリケーション名`
### ２．サーバー起動
`> rails server`
### ３．トップページの生成
`> rails generate controller home top`  
app/views/home/top.html.erbが生成される。（ビュー）  
app/controllers/home_controller.rbが生成される。（コントローラ）
config/routes.rbにURLとコントローラ名#アクションが記載される。（ルーティング）
### ４．Railsでページを表示するのに必要なもの
ページが表示されるまでに、ルーティング→コントローラ→ビューの順で処理される。
***
|要素|説明|
|:----|:----| 
|ビュー|ページの「見た目」を作るためのHTMLファイル<br>viewsフォルダの中に置かれる|
|コントローラ|ブラウザにビューを返す<br>controllersフォルダの中に置かれる<br>controller.rbのメソッドをアクションと呼ぶ<br>アクションと同じ名前のビューファイルをブラウザに返す|
|ルーティング|ブラウザとコントローラをつなぐ<br>URLとコントローラ、アクションを関連付ける<br>config/routes.rbに記載される|
