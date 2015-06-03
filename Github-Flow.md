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