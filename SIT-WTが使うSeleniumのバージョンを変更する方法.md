ここではテストに使用するSeleniumのバージョンを変更する設定方法について説明します。

Seleniumのバージョンを、使用するブラウザとそのバージョンに合わせる必要があります。

以下はsit-wtで使用している現状のwebDriverが最新版のFirefox(Ver.44.0.2 / 2016年2月時点)に対応していないための、暫定対応です。
ダウンロードしたpom.xmlの14行目と15行目の間に、以下のdependencyを挿入します。
```
    <dependency>
      <groupId>org.seleniumhq.selenium</groupId>
      <artifactId>selenium-java</artifactId>
      <version>2.52.0</version>
    </dependency>
```


Firefoxのバージョンに対応するSeleniumのバージョンを調べるにはSeleniumHQが公開している[CHANGELOG](https://github.com/SeleniumHQ/selenium/blob/master/java/CHANGELOG)を参照してください。
