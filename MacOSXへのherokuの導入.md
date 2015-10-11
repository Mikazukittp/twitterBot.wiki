MacOSXへのherokuの導入

## 概要
macにherokuのコマンドラインクライアントであるheroku-toolbeltをセットアップする

## 前提・実行環境
- MacBook Pro
- OS X Yosemite 10.10.5


## 手順
### heroku-toolbeltのインストール
[ダウンロードページ](https://toolbelt.heroku.com/)からheroku-toolbeltを導入

```
$ heroku version
heroku-toolbelt/3.42.17 (x86_64-darwin10.8.0) ruby/1.9.3
heroku-cli/4.25.2-beb750a (amd64-darwin) go1.5.1
=== Installed Plugins
heroku-apps@0.3.0
heroku-cli-addons@0.0.2
heroku-fork@4.0.0
heroku-git@2.4.1
heroku-local@4.1.4
heroku-run@2.7.1
heroku-status@1.2.2
```

### herokuアカウントの作成
すでにherokuアカウントをお持ちの方は読み飛ばしてください

[アカウント登録ページ](https://signup.heroku.com/dc)からアカウントを登録する。


### heroku上にProjectを作成する方法

#### 1. Localに既存のプロジェクトがある場合
```
$ heroku login
$ cd my-project/
$ heroku create
$ git push heroku master
```



これでheroku上に適当な名前のプロジェクトが作成されているので、[APp一覧](https://dashboard.heroku.com/apps)画面で確認する。

アプリ名は、アプリ詳細 > Settingで変更できる

#### 2. herokuのGUI上で空のプロジェクトを作成する

[New App](https://dashboard.heroku.com/new)画面から、新しいプロジェクト(App)を作成する。
 

作成したプロジェクトをLocalのプロジェクトと紐づける際は、
https://dashboard.heroku.com/apps/YOUR_PROJECT_NAME/deploy/heroku-git
の下部に書いてある通り、

```
$ heroku login
$ cd my-project/
$ git init
$ heroku git:remote -a YOUR_PROJECT_NAME
$ git add .
$ git commit -am "make it better"
$ git push heroku master
```
として、heroku上にdeployする。
