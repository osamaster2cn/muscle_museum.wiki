```
# railsアプリケーションを作成する
rails バージョン new アプリケーション名

# railsサーバーを実行する
rails server
rails s

# railsサーバープロセスを落とす
$ ps aux | grep puma
ec2-user 12293  0.3 12.2 950784 123988 ?       Sl   08:00   0:01 puma: cluster worker 0: 4140 [sample_app]   

$ kill -9 PID
$ kill -9 <出てきたプロセス番号>

# rubyのverを確認する
ruby -v

# Railsアプリケーションを対話的に操作することができる便利なツール
rails console

# コントローラを生成する
rails g controller <コントローラ名> <アクション名>

# 生成したコントローラを元に戻す
rails d controller <コントローラ名> <アクション名>

# database.ymlの設定内容に従ってデータベースを作成する
rails db:create

# production環境(本番環境)のDB作成コマンド
RAILS_ENV=production rails db:create db:migrate

# データベースを削除する
rails db:drop

# モデルを生成する
rails g model <モデル名>

# DBにmigrateする
rails db:migrate

# DBの内容をリセットする(環境によってはWebサーバの再起動が必要な場合も)
rails db:migrate:reset

# 既存テーブルにカラムを追加するマイグレーションファイルの作成例
rails generate migration AddNameToUsers name:string

# 1つ前の状態に戻す
rails db:rollback

# 最初の状態に戻す
rails db:migrate VERSION=0

# seed.rbファイルに定義したデータをDBに作成する
rails db:seed

# DBのリセット、データ投入を一度に行う
rails db:reset db:seed

# DBのリセット、マイグレート、データ投入を一度に行う
rails db:migrate:reset db:seed

# テストの実行
rails test
rails t

# 指定したファイルのテストだけ実行
rails test <テストファイル名>

# コンソールを開く
rails console

# コンソールをサンドボックスモード(終了時にロールバックされるモード)で開く
rails console —sandbox

# ルーター一覧の確認 => viewのhtmlファイルにリンクのパス記載する時に使用する
rails routes

# ミドルウェア一覧の確認
rails middleware

# メイラーの生成
ails generate mailer UserMailer

* railsのコマンドラインツール
    * https://railsguides.jp/command_line.html


# Gemfile：必要となるgemを記述
# Gemfile.lock：現在使用しているgemのバージョンおよび、特定のgemを使うためにインストールする必要のあるgemの一覧が管理

# Gemfileに更新があれば、未インストールのgemがインストールされ、Gemfile.lockが更新される。
# 更新がなければGemfile.lockに従ってgemの更新を行う。
# Gemfile.lockが存在しない場合はGemfileに従ってgemの更新を行い、Gemfile.lockを作成する。
bundle install

# Gemfileに従ってgemの更新を行い、Gemfile.lockを上書きする。
# 本番環境ではバージョンのズレやクラッシュが発生する可能性があるので、むやみに実行しない。
bundle update

# bundle execのエイリアス
bashを使用している場合
~./bash.rcにalias be='bundle exec'という記述をする
bundle exec railsをbe railsと省略して書けて便利。
```