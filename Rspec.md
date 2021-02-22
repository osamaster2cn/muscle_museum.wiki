# コマンド
```
# テストの実行
bundle exec rspec

# モデルspecの生成
bin/rails g rspec:model モデル名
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

```

# メモ

* テストコードを書く順番
 1. describe(テスト内容の主題、大枠)、context(テスト内容の状態、状況)でテストケースを整理
 2. it(テスト実行部分で)でテストコードを記載
 3. before(前提条件)、let(共通変数)、shared_exampleなどで共通化、DRYに。