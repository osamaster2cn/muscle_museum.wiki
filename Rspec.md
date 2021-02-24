# コマンド
```
# テストの実行
bundle exec rspec

# モデルspecの生成
bin/rails g rspec:model モデル名

# コントローラspecの生成
bin/rails g rspec:controller コントローラ名

# factoriesの生成
bin/rails g factory_bot:model モデル名
```

# 構文
```
# 基本
# RSpec.describe・・・テストのグループ化
# it...do end・・・テストをexampleという単位にまとめる

RSpec.describe '四則演算' do
  it '1 + 1 は 2 になること' do
    expect(1 + 1).to eq 2
  end
end

# FactoryBot
# FactoryBot.create => テスト用データベースにオブジェクトを永続化(DBに保存)
FactoryBot.create(:user, email: "aaron@example.com")

# 画像データはcreateで作成してDBに保存しないと反映されない。
FactoryBot.create(:user, profile_photo: profile_photo) 

# FactoryBot.build => テスト用オブジェクトをメモリ内に保存(DBに保存されない)
user = FactoryBot.build(:user, email: "aaron@example.com")


```
# 設定
```
# 必要なGem
group :development, :test do
  gem 'rspec-rails' # Rspec
  gem 'spring-commands-rspec' # テストの起動を高速化
  gem 'factory_bot_rails' # テストデータの作成
  gem 'database_cleaner-active_record' # テストデータの削除
end

# .rspecファイル
--require spec_helper
--format documentation

```

# メモ

* テストコードを書く順番
 1. describe(テスト内容の主題、大枠)、context(テスト内容の状態、状況)でテストケースを整理
 2. it(テスト実行部分で)でテストコードを記載
 3. before(前提条件)、let(共通変数)、shared_exampleなどで共通化、DRYに。

# コントローラテスト
* 手順
1. コントローラ各アクションの認証マトリクスを作成
2. コントローラテストファイルをジェネレート
3. rails_helper.rbにDeviseのテストヘルパー設定を追加
4. FactoryBotでテストデータ作成
5. 認証マトリクスをベースに各アクションのテストコードを記載