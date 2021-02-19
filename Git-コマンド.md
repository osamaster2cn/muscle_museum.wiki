```
# git configで設定
# systemセットアップと呼ばれ、コンピュータ1台につき1回だけ
git config --global user.name "Name"
git config --global user.email XXX@XXX.com

# ステージングの状態を知る
git status

# インデックスにあげる
git add -A

# リポジトリに反映(コミット)
git commit -m "コミットメッセージ”

# コミットメッセージの履歴参照
git log

#  Bitbucketリポジトリへの追加とリポジトリへのプッシュ
git remote add origin URL
git push -u origin —all

# GitHubのリモートブランチにpushする (HEADはカレントブランチ名を指す)
git push origin HEAD

# originの削除
git remote rm origin 

# 登録しているリポジトリを表示
git remote -v

# 現在使用中のブランチ一覧を表示
git branch

# ブランチを削除する
git branch -d ブランチ名

# ブランチの移動
git checkout ブランチ名

# ブランチのマージ
git merge マージするブランチ名

# 編集内容を全て取り消す
git checkout .
```