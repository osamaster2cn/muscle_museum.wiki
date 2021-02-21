# コマンド
```
# テストの実行
bundle exec rspec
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


# メモ
テストコーディングをする時は、初めからDRYにしようとせず、冗長に書いてからDRYにできる箇所を検討する。

```