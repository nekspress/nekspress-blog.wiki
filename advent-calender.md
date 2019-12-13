# アドベントカレンダーに向けての作業手順


## やること
- git・Githubの基本的な操作、PR
- markdownで文章を書く

ブログはmasterブランチを自動でビルドして[公開](https://nekspress-blog.netlify.com/)する様にCIを組んであります

今回はOSSではオーソドックスで、事故っても他人に迷惑をかけにくいforkとPR方式でやります


# How to

説明内の`$`で始まる部分はターミナルで実行するコマンドです

1. リポジトリをフォーク

    [Blog repository](https://github.com/nekspress/nekspress-blog)を開き、右上の`fork`を行う
    ![1](https://user-images.githubusercontent.com/7902223/70370394-2b987300-190a-11ea-9d8f-490297dd5a48.png)


1. forkしたgitリポジトリをクローンする

    開いたページからリポジトリのアドレスをコピーする
 　　![2](https://user-images.githubusercontent.com/7902223/70370392-2b987300-190a-11ea-80ec-b085eb698eec.png)
    こういうやつ
    ```
    https://github.com/magcho/nekspress-blog.git
      OR
    git@github.com:magcho/nekspress-blog.git
    ```

1. 自分のPCにクローンする


    ```bash
    $ git clone {コピーしたgitリポジトリのアドレス}
    
    (例) $ git clone git@github.com:magcho/nekspress-blog.git
    ```


1. 自分の作業ディレクトリを作る

    `nekspress-blog/src/pages/articles/`下に自分のユーザ名のディレクトリを作成する

1. 作業ディレクトリに記事をかくmarkdownファイルを作成する

    ファイル名はなんでもいいです。拡張子は`.md`

    テンプレがあるのでコピペして、必要事項を書き換えてから記事を書いていく

    画像を入れたい場合はコミットに含めて相対パスで指定すればOK
	

	以下テンプレ
	```
	---
	title: 開発環境のお話【1日目】
	path: /開発環境のお話【1日目】/
	date: 2019-12-01
	category: "magcho"
	tags:
	  - アドベントカレンダー
	draft: false
	description: "" 
	layout: post
    ---

	//////////////////////////ここ以下は好きに書いていいところ、参考用に1日目のを書いときます

    # 突然！私の開発環境

    ## マシン周り
    - PC
      - MacBook Pro 13.3-inch 4 port
    - OS
      - MacOS(Mojave)
    - キーボード
      - MBP標準(us)
      - Lily58
    - マウス
      - なし
     
     
    ## エディタ周り
    - エディタ **emacs**
      - 起動時間が短い
      - vimのようなモードの概念がない
      - ESCを触らなくても使える
      - 設定、カスタマイズ、パッケージ開発のしやすさ
      - 入力補完, lint, formatter連携
     
    - 今のエディタにたどり着いた遍歴
      サクラエディタ -> atom -> VSCode -> emacs
      

     
    ## ターミナル周り
    - ターミナル **iTerm2**
      - どんな時でも呼び出せる
    - shell: **zsh**
      - プラグインで入力補完や曖昧検索ができる
      - gitのブランチ名を表示できる
    - その他
      - tmux
      - dotz
    - フォント **SF MonoSquare(カスタム)**
      - 搭載されているグリフ(絵文字)の多さ
      - スクリプトで生成されているのでフォントをカスタマイズしやすい
      
  
    ## まとめ
	```



1. コミットを作成する

	```bash
	 git add -A
	 git commit
	 git push
	```

	プッシュ先が指定されていない〜みたいなエラーが出たら、エラーメッセージに出ているコマンドをコピペすれば多分大丈夫
	
	```bash
	# こんなの↓
	$ git push --set-upstream origin master
	```

1. プルリクエストを作る

    本番サーバーに送るためにPR（プルリクエスト）を作る。マージ権はmagchoが持ってるから何かやらかしても大丈夫。
    ![3](https://user-images.githubusercontent.com/7902223/70370391-2affdc80-190a-11ea-89f1-9e09fefa09a0.png)
    ![4](https://user-images.githubusercontent.com/7902223/70370395-2c310980-190a-11ea-9294-839a155f9787.png)

	PRコメントを適当に書いてPRを発行するとCIが勝手に走る。
	
	![5](https://user-images.githubusercontent.com/7902223/70370396-2c310980-190a-11ea-88e6-bdf3f6298eec.png)
        ![6](https://user-images.githubusercontent.com/7902223/70370393-2b987300-190a-11ea-8731-50bd4526d198.png)

	緑のチェックがついたらビルド終わり、`deploy/netlify`の横の`Details`をクリックするとプレビューが出るので確認
	
	修正したかったら`*.md`を修正してcommit->pushすると勝手にPRの画面に追加されて、同じ様にビルド->プレビューができる。
	
1. PRのレビューを依頼

	修正し終わり公開できる様になったらmagchoに知らせてPRをマージしてもらう
	
	これで勝手にブログが公開されておしまい🍣





## メモ

  - Nekspressのslackのblogチャンネルにbotが情報を流しているのでビルド状況を確認できる
