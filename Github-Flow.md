# Github Flow導入までの参考サイト

以下が、git, github, Github Flowのための参考サイトです。実践を交えつつ導入していければと思っていますが、ザクっと目を通してもらえるとよいと思います。

## gitについて

- gitは分散型のバージョン管理システムです。Subversionとことなり、自分のローカルレポジトリとサーバー(github)上の共有レポジトリの2つのレポジトリが存在します。それぞれの開発者が開発したものをgithub上の共有レポジトリに統合していくことで同時多発に開発とバージョン管理ができるようになります。

- [イラストでわかる！git入門の入門](http://blog.asial.co.jp/894)
  - Subversionとの違いもわかりやすいです

- [もっと早く知りたかった！ Gitが鬼のようにわかるスライド厳選7選](http://www.find-job.net/startup/7-git-slides)
  - とりあえず見ておくと良さそう

- [サルでもわかるgit入門](http://www.backlog.jp/git-guide/)
  - 悩んだらココ！

## Git クライアント
- ターミナルをつかう
- SourceTree (無料) http://www.sourcetreeapp.com/
- Tower (有料) http://www.git-tower.com/

## Github Flow

Github Flowとはgithubを使ってコードを管理するための更新フローのことです。githubにはRull Request（通称PR、プルリク）という機能があり、masterにマージする前にコードをレビューすることができます。PRをうまく使うことで、未然にソースコードの衝突を避けたり、並列に開発作業をしやすくなります。

- [GitHub Flowとは？](https://gist.github.com/Gab-km/3705015)
- [GitHub Flow入門](http://www.atmarkit.co.jp/ait/articles/1401/21/news042.html)


## その他、参考URL

- branchをmasterにマージする際はPullRequestsをつかう
  - [pull request を利用した開発ワークフロー](http://sssslide.com/speakerdeck.com/hotchpotch/pull-request-woli-yong-sitakai-fa-wakuhuro)

- 大きな修正作業を行うブランチはWIP-PRを使って、常にmasterとの差分を見ながら作業をおこなう
  - [Wip prをやってみた](http://www.slideshare.net/asuenami/wip-pr)


---

# 例：github flowをつかった本プロジェクトの作業のススメ方

何か新しい作業を始める場合、以下のような手順でfeatureブランチを作成し、そこで作業を行ってください。作業が完了したらmasterへむけてPull Requestをだし、レビューを受けてからmasterへマージするようにお願いします。
わからない場合はissueかhipchatで相談してください。

1. SourceTreeでローカルリポジトリのブランチのmasterを選ぶ（チェックアウトする）
2. リモートレポジトリから最新のファイルを Pull してくる
3. SourceTreeのブランチボタンをクリックし作業用のブランチをつくる
4. ブランチの名前は `feature/{:id}-test-branch` とする
  - `feature/`は作業ブランチをあらわすディレクトリ名
  - `{:id}` はこの作業に該当するissueの番号を任意に入れてください
  - `test-branch` は作業内容を簡潔にあらわす名称をつけてください
5. 作業を行う
6. 保存のために、適切な粒度でcommitする
  - コミットメッセージは `〇〇を修正 #10` などとしIssue番号を加える
7. きりの良い所でリモート（github上）にPushする
8. 作業が終わったらgithub上でPull Requestでつくる
  - https://github.com/dezaiso/jisakujien/pulls
9. Pull Requestでは `feature/{:id}-test-branch`ブランチ を `master`ブランチへマージするように設定をする
11. PRの本文には {:id} 番目のIssueの作業が終了した旨を書く（Issue番号を本文に書く）
12. 変更点をレビューを依頼する。大きな変更がある場合は **独断でマージしない**
13. OKの場合はPRを受け付けmasterへとマージする
  - 問題がある場合は 5.〜7. の作業をまた進める