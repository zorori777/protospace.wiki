**Gem**

group :development, :test do 

  gem "rspec-rails"         *Rails 専用の機能を追加するRSpecのラッパーライブラリ*

  gem "factory_girl_rails"  *テストデータを作成する*

  gem "faker", "~> 1.6.6"   *名前やメールアドレス、その他のプレースホルダなどをダミーデータ生成*

end

group :test do

  gem "capybara"            *ユーザーとWebアプリケーションのやり取りをプログラム上で簡単にシュミレートを可能にする*

  gem "database_cleaner"    *データベースをまっさらな状態で各specが実行できるようにする*

  gem "launchy"             *テストのデバック用*

  gem "poltergeist"         *capybaraのためのドライバ*

end