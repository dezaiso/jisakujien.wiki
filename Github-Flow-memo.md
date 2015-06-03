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
