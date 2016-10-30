ここではテストに使用するSeleniumのバージョンを変更する方法について説明します。

テストの実行には、Seleniumのライブラリが、使用するブラウザをサポートしているバージョンのものである必要があります。

Seleniumのバージョンは、クイクスタート「[サンプルテストの実行](https://github.com/sitoolkit/sit-wt-all/wiki/%E3%82%AF%E3%82%A4%E3%83%83%E3%82%AF%E3%82%B9%E3%82%BF%E3%83%BC%E3%83%88#%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB%E3%83%86%E3%82%B9%E3%83%88%E3%81%AE%E5%AE%9F%E8%A1%8C)」
1行目のコマンドでダウンロードしたpom.xmlにプロパティとして定義されています。selenium.versionに使用するバージョンを指定します。
```
  <properties>
          :
    <selenium.version>3.X.X</selenium.version>
          :
  </properties>
```

Firefoxのバージョンに対応するSeleniumのバージョンを調べるにはSeleniumHQが公開している[CHANGELOG](https://github.com/SeleniumHQ/selenium/blob/master/java/CHANGELOG)を参照してください。
