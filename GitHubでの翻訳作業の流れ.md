GitHubとGitHub Issueを使って作業をします。  
Issueはwaffle.ioを使ってかんばん表示もしています。

- [GitHub - DjangoGirlsJapan/tutorialJP](https://github.com/DjangoGirlsJapan/tutorialJP/)
- [waffle.io - DjangoGirlsJapan/tutorialJP](https://waffle.io/DjangoGirlsJapan/tutorialJP)

作業にはGitHubのアカウントが必要となりますので、GitHubにアカウントの登録を事前にすませておいてください。

- [GitHub- Sign up](https://github.com/)

##### 練習用(Sandbox)
- [GitHub -  - 練習用(Sandbox)](https://github.com/DjangoGirlsJapan/sandbox)
- [waffle.io - 練習用(Sandbox)](https://waffle.io/DjangoGirlsJapan/sandbox)

### Django Girl

- [Django Girls](https://github.com/DjangoGirls)
- [Django Girls Tutorial](http://tutorial.djangogirls.org/)

### 翻訳する対象を決める
翻訳対象のタスクは、GitHub Issueで管理しています。 

1. 誰もアサインされていないオープンIssue(Backlog)から翻訳する対象を選択します
2. Issueのアサインを自分にします。
3. アサインしたIssueは#In Progressのラベルをつけます
4. waffle.ioのかんばんの場合は「In Progressに移動させてください

### 作業の準備をする

#### ターミナルからのコマンドを使う場合

GitHubからファイルを取得します (一番最初の時のみ行ってください)

	$ git clone https://github.com/DjangoGirlsJapan/tutorialJP.git

作業ディレクトリに移動する

	$ cd ~/<作業ディレクトリ>/tutorialJP

ブランチをmasterに切り替える

	$ git checkout master

masterにいることを確認する

	$ git branch

コードを最新にする

	$ git pull

masterブランチから、作業用のブランチを作成する()ブランチ名の例：issue1_test)

	$ git checkout -b issue1_test 
	※ issue1番について作業しているつもり

issueで選択したファイルを翻訳します

### 翻訳の編集が終了した

(任意) どのファイルが変更されているかを一覧表示する

	$ git status 

(任意) どのファイルがどう変更されているか(差分)を表示する

	$ git diff

編集したファイルをコミット対象にする

	$ git add <編集したファイル名>
		または
	$ git add .    <-- 変更したファイル全てが追加されるので注意する

コメントをつけてファイルをコミットする

	$ git commit -m "refs #1 hogehoge"
	※ コミットメッセージにrefs #XXXXと書いてIsuue番号とと紐付ける

コミットメッセージにキーワードを含めることで GitHub 上の Issue を自動的に閉じることができます

	close #xxx
	closes #xxx
	closed #xxx
	fix #xxx
	fixes #xxx
	fixed #xxx
	resolve #xxx
	resolves #xxx
	resolved #xxx

- [Closing issues via commit messages](https://help.github.com/articles/closing-issues-via-commit-messages/)
- [githubのIssuesをcloseするコミットメッセージいろいろ](http://tipshare.info/view/4eb4f72f4b2122e92a000000)
- [Git のコミットメッセージから GitHub 上の Issue を閉じる](http://blog.snowcait.info/2014/09/22/closing-issues-via-commit-messages-on-github/)
- [Gitのコミットメッセージの書き方](http://qiita.com/itosho/items/9565c6ad2ffc24c09364/)

ブランチをリモートリポジトリにPushする

	$ git push -u origin issue1_test

### プルリクエストを作成する

[GitHub](https://github.com/DjangoGirlsJapan/tutorialJP/pulls)にアクセスしてプルリクエストを作成する

GitHubでのプルリクエストの作成方法は下記を参照ください

- [Using pull requests](https://help.github.com/articles/using-pull-requests/)
- [GitHub初心者はForkしない方のPull Requestから入門しよう](http://blog.qnyp.com/2013/05/28/pull-request-for-github-beginners/)

### プルリクエストがマージされたら

* Issueが閉じて無かったら、Issueを閉じる
* waffle.ioのかんばんの場合は「Done」に移動させてください
* 作業してたブランチは消去する

	$ git branch -d <branchname>

-----------


### 参考：プルリクエストについて

- [Closing Issues via Pull Requests](https://github.com/blog/1506-closing-issues-via-pull-requests)


### 参考:Gitについて

- [Pull Requestベースの開発で最低限必要なGit操作チートシート](http://qiita.com/kyproject/items/09402980b496ea5c4d02)
- [現場で使うGitのテクニック](http://qiita.com/treby/items/9184251b545d9ebc3198#%E3%82%88%E3%81%8F%E4%BD%BF%E3%81%86%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF%E3%81%82%E3%82%8C%E3%81%93%E3%82%8C)
- [プロジェクトGit運用手順まとめ - Qiita](http://qiita.com/Sanche/items/9b2b50f065c9042414f0)


### GitHub用のアプリ

- [GitHub for Windows](https://windows.github.com/)
- [GitHub for Mac](https://mac.github.com/)

