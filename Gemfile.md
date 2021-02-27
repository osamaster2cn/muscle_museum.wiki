### GemFileの検索方法
```
# リモートリポジトリから Gem ライブラリを検索する.
gem search -r [文字列]

# ^ と $ を用いることで完全一致検索ができます
gem search -r ^rails$
```

### Gemfileについて
```
Gemfile：必要となるgemを記述
Gemfile.lock：現在使用しているgemのバージョンおよび、特定のgemを使うためにインストールする必要のあるgemの一覧が管理

bundle install
Gemfileに更新があれば、未インストールのgemがインストールされ、Gemfile.lockが更新される。
更新がなければGemfile.lockに従ってgemの更新を行う。
Gemfile.lockが存在しない場合はGemfileに従ってgemの更新を行い、Gemfile.lockを作成する。

bundle update
# Gemfileに従ってgemの更新を行い、Gemfile.lockを上書きする。
# 本番環境ではバージョンのズレやクラッシュが発生する可能性があるので、むやみに実行しない。
```

### Devise(ログイン、新規登録画面など)

[公式ドキュメント](https://github.com/heartcombo/devise)

[Rails deviseで使えるようになるヘルパーメソッド一覧](https://qiita.com/tobita0000/items/866de191635e6d74e392)

[[Rails5]Deviseのログイン判定](https://yuruli.info/rails5-how-to-get-frequency-of-user-login/)

[RubyonRails:deviseのエラーメッセージをカスタマイズする方法](https://madogiwa0124.hatenablog.com/entry/2017/06/10/103842)

[devise でメールアドレスのみでユーザー登録を行い、パスワードを後から設定する方法](https://qiita.com/necojackarc/items/bd3286064ed3cd40db6b)

### simple_form(シンプルにフォームを実装)
[simple_form](https://github.com/heartcombo/simple_form)

### impressionist(PVカウント)
[impressionist](https://github.com/charlotte-ruby/impressionist)
[【Rails5】impressionistを使ってページビューのランキングを作る](https://remonote.jp/rails-impressionist-ranking)

### ransack(検索機能)
[ransack](https://github.com/activerecord-hackery/ransack)

### CarrierWave
[【Rails】CarrierWaveチュートリアル](https://pikawaka.com/rails/carrierwave)

[【Rails】CarrierWave + seedで初期データに画像ファイルを投入する](https://remonote.jp/rails-carrierwave-seed)

[テストで使うダミー画像ファイル生成方法](https://www.wakuwakubank.com/posts/400-mac-dummy-image/)

### pry-rails(デバッグツール)
[【Rails】Pryについて徹底解説！](https://pikawaka.com/rails/pry)

### letter_opener_web(送信メールの確認)
[letter_opener_web](https://github.com/fgrehm/letter_opener_web)