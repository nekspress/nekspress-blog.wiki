# アドベントカレンダーに向けての作業手順


## やること
- git・Githubの基本的な操作、PR
- markdownで文章を書くこと

1. リポジトリの共同開発権限を取得する

[権限取得](https://github.com/magcho/nekspress-blog/invitations)をクリックして権限を取得する。

2. gitリポジトリをクローンする
```
git clone git@github.com:magcho/nekspress-blog.git
```

3. 


## 読んでほしいこと

- origin/masterブランチに変更があるとClが走って本番環境にデプロイされます。
- ブランチモデル等の指定はありませんが必ずorigin/masterへはマージではなくPRを利用してください。
- PRが発行されるとClが走りプレビュー用のURLとPR発行通知がNekspress slackの#blogに飛びます、そこで記事の筆者以外の人からのレビューを受け、筆者以外の人にPRをマージしてもらってください。
- このリポジトリをforkせずに利用する場合は`origin/{username}/〇〇`のようにユーザー名下のブランチで行なってください。


# Nekspress blogの書き方の一例

1. このリポジトリをcloneする
    ```
    git clone https://gitlab.com/nekspress/blog.git
    ```
1. 自分用の作業ブランチを作る
    ```
    git checkout -b {username}/{好きな名前}
    ```
2. `/blog/src/src/pages/articles/`に自分の名前のディレクトリを作る

    *※ディレクトリ名は英数字で、大文字小文字の区別はありません。*


    このディレクトリが個人用のファイルなどを置く場所になります、このディレクトリ内では好きにファイルやディレクトリを作成することができます。

3. 記事を書くMarkdownファイルを用意します。

    - ファイル名を好きに設定することができます。`{fileName}.md`
    - ファイルの先頭にYAML FrontMatter記法でブログの詳細を記載してください

4. 記事を書き終えたら変更をリモートに送信

    この時他の人がすでにリモートのmasterにコミットしているかもしれないので先にプルをすることをオススメします

    ```bash
    git add -A
    git commit
    git pull
    git push
    ```


## YAML FrontMatter記法について

markdownにメタ情報を記載するためのフォーマットです。Nekspress blogでは以下の情報が必須です、この記法にエラーがあるとデプロイに失敗します。

記法の例です。適宜書き換えてください。
*冗長でごめんなさい、そのうち改修します。*
```
---
title: Nekspress blogをつくった
path: /Nekspress blogをつくった/
date: 2018-11-23
category: "magcho"
tags:
 - gatsbyjs
 - web
draft: false
description: "" 
layout: post
---
```


### 記法の意味

- title: 記事名
- path: 公開されるURI
- date: 書いた日付。`YYYY-MM-DD`のフォーマットで記述してください
- category: 自分の名前(カテゴリーってなってるけど気にせずauthor nameを書いてね)
- tags: タグをリスト形式で書くところ、タグは好きにつけてください。
- draft: trueにしておくと非公開にできます。公開時はfalseです。
- description: 記事の概要を書くところ、任意です。書いとくとトップページに表示されます、書かないときは`description: ""`としておいてください。
- layout: ここはそのままにしておいてください。`layout: post`