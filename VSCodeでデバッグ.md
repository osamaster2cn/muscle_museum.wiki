## Ruby on Railsの設定
1. Gemfileに以下の2行追加
```
  gem "ruby-debug-ide", "~> 0.7.2"
  gem "debase", "~> 0.2.4.1"
```
2. gemをインストール
```
bundle install
```
3. springのログを吐く???
bundle exec spring binstub --all

## VS Codeの設定
1. ext install Rubyで最初に出てくる拡張機能のRubyを追加
2. .vscode/launch.jsonを作成し、
