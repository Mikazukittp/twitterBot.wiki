heroku上で動作するtwitter botの作り方

## 概要
heroku上で動作するtwitter botの作り方。言語にはNode.jsを用いる

## 前提・実行環境
- MacBook Pro
- OS X Yosemite 10.10.5
- Node.jsのインストールは終わっているものとする
- Node.js v0.10.34
- heroku toolbeltのインストールも終わっているものとする
- heroku-toolbelt/3.42.17
- 簡単なExpressのサンプルがheroku上で動いていること


## 手順
### 必要なライブラリをインストールする

```
$ cd myproject
$ npm install cron twit moment --save
```


### Twitterの認証情報を取得する
1. https://apps.twitter.com/ に今回つぶやかせるtwitterアカウントでログインし、「Create New App」から新しくアプリを登録する

1. 登録したアプリの「Permissions」で権限がRead and Writeになっていることを確認する

1. 「Keys and Access Tokens」に記載されている、Consumer KeyとConsumer Secretをメモしておく
1. 「Keys and Access Tokens」の下部の「Create My Access Token」でAccess Tokenを新しく発行し、発行されたAccess TokenとAccess Token Secretをメモしておく

### bot機能部分作成
以下の2ファイルを作成

```
$ vim app.js
$ mkdir bin
$ vim bin/index.js
```

#### app.js

Express まわりの基本的なロジック


```app.js
var express = require('express');
var app = express();

// 環境変数から Twitter アプリケーションのキー等を取得
var options = {
  key: process.env.TWIBOT_TWITTER_KEY,
  secret: process.env.TWIBOT_TWITTER_SECRET,
  token: process.env.TWIBOT_TWITTER_TOKEN,
  token_secret: process.env.TWIBOT_TWITTER_TOKEN_SECRET
};
app.set('options', options);

app.set('port', (process.env.PORT || 5000));
app.use(express.static(__dirname + '/public'));

app.get('/', function(request, response) {
  response.send('This is Twitter-bot application.')
});

app.listen(app.get('port'), function() {
  console.log("Node app is running at localhost:" + app.get('port'))
});

module.exports = app;
```

#### bin/index.js

Twitter ボットの本体。
tweetする関数と、cronによる関数の定期的実行を設定する関数を用意した。

```bin/index.js
var app = require('../app');
var Twit = require('twit');
var CronJob = require("cron").CronJob;
var moment = require('moment');

// 認証情報の設定
var T = new Twit({
  consumer_key: app.get('options').key,
  consumer_secret: app.get('options').secret,
  access_token: app.get('options').token,
  access_token_secret: app.get('options').token_secret
});


cron('0 0 * * * *', function(){
  var message = moment().utc().add(9, 'h').format("MM/DD HH:mmなう");
  tweet(message)
});


/**
 * tweetをする関数
 *
 * @param {String} message tweetの内容
 */
function tweet(message){
  T.post('statuses/update', { status: message }, function(err, data, response) {
    console.log(message);
  });
}

/**
 * 関数の定期実行を設定する
 * Twitterの仕様上、同じこと一定間隔以内で2回続けて呟くことができないので注意
 *
 * @param {String} cronJobSetting cronの設定 ex.)平日の毎時30分'0 30 * * * 1-5'
 * @param {function} cb 定期実行される関数
 */
function cron(cronJobSetting, cb) {
  return new CronJob({
    cronTime: cronJobSetting,
    onTick: function () { cb();},
    start: true
  });
}
```

### スクリプト起動用の設定
package.jsonにstartスクリプトを登録

``` package.json
  ~
  "scripts": {
    "start": "node bin/index",
  },
  ~
```

ローカルでデバッグ用のshell

```
$ vim local_run.sh
$ chmod +x local_run.sh
```

```local_run.sh
#!/bin/sh

export TWIBOT_TWITTER_KEY="控えていた情報"
export TWIBOT_TWITTER_SECRET="控えていた情報"
export TWIBOT_TWITTER_TOKEN="控えていた情報"
export TWIBOT_TWITTER_TOKEN_SECRET="控えていた情報"

npm start
```

local_run.shはgitにpushされないように `$vim .gitignore`

``` .gitignore
local_run.sh
```


### Heroku へデプロイ

Procfileを修正 `$vim Procfile`

```Procfile
web: npm start
```

herokuへpush

```
$ git add .
$ git commit -m "適当なコメント"
$ git push heroku master
```

herokuへ環境変数を追加

```
$ heroku config:add TWIBOT_TWITTER_KEY=控えていた情報
$ heroku config:add TWIBOT_TWITTER_SECRET=控えていた情報
$ heroku config:add TWIBOT_TWITTER_TOKEN=控えていた情報
$ heroku config:add TWIBOT_TWITTER_TOKEN_SECRET=控えていた情報
```



## 参考
- [Node.js(Express) と Heroku で Twitter ボットを作る - Qiita](http://qiita.com/hkusu/items/75404aefdb5f89be6b6e)
	- これもほぼこの記事のまんま
- https://github.com/ttezel/twit
