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

[Factory Girlの使い方](http://qiita.com/muran001/items/436fd07eba1db18ed622)

[Fakerの種類](http://www.rubydoc.info/github/stympy/faker/master/frames)

[let と let!の違い](http://qiita.com/hirotakasasaki/items/fa3b131e27f5d0694c2c)

[画像のformatテスト](http://qiita.com/kon_yu/items/f532b67fb78aaa3df0ee)

[controllerの書き方](http://qiita.com/geshi/items/a930461f36bae880657d)

[FactoryGirlメソッド集](http://tech.grooves.com/entry/2015/04/28/173025)