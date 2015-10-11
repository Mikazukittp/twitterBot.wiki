heroku上で動くExpress(Node.js)の雛形の作り方

## 概要
Express(Node.js)の簡単なサンプルをheroku上で動かすやり方

## 前提・実行環境
- MacBook Pro
- OS X Yosemite 10.10.5
- Node.jsのインストールは終わっているものとする
- Node.js v0.10.34
- heroku toolbeltのインストールも終わっているものとする
- heroku-toolbelt/3.42.17


## 手順
### Expressの新規プロジェクト作成

```
$ # package.jsonを作成
$ # 質問がいくつか出るので適当に答える
$ npm init
$ vim package.json
$ npm install express --save
$ mkdir public
$ touch public/.gitkeep
$ vim index.js
```

```index.js
var express = require('express');
var app = express();

app.set('port', (process.env.PORT || 5000));
app.use(express.static(__dirname + '/public'));

app.get('/', function(request, response) {
  response.send('Hello World!')
});

app.listen(app.get('port'), function() {
  console.log("Node app is running at localhost:" + app.get('port'))
});
```

動作確認

```
$ node index
```
これでブラウザで`http://localhost:5000/`にアクセスして、
Hello World!
と表示されれば成功


### Herokuへの登録
heroku-toolbeltのインストールが終わっていない場合は[こちら]()を参照

```
$ heroku create
$ git push heroku master
$ heroku open
```
として、ブラウザにHello World!と表示されることを確認。


## 参考
- [Node.js(Express) と Heroku で Twitter ボットを作る - Qiita](http://qiita.com/hkusu/items/75404aefdb5f89be6b6e)
	- この記事はほとんどこれを参考にしています
- [Getting Started with Node.js on Heroku | Heroku Dev Center](https://devcenter.heroku.com/articles/getting-started-with-nodejs#introduction)
