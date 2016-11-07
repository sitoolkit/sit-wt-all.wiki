ここではAndroidエミュレータもしくはAndroid端末実機上のブラウザでSIT-WTの自動テストを実行する手順を説明します。
全体の大まかな流れは下記の通りです。

* 実行環境
* プロパティファイル作成
* エミュレータの準備
* 実機の準備
* テストの実行


## 実行環境
以下のソフトウェアをインストールします。
+ Node.js
+ Appium
+ Android SDK
+ Android SDK追加パッケージ
    + Android SDK Platform-tools
    + Android SDK Build-tools
    + SDK Platform (Android X.X(API XX)) ※
    + Intel x86 Emulator Accelerator(HAXM installer) ※

※エミュレータ上のテストのみで使用

### 実行環境の準備 (Windows)

1. **android-sdk**
<br/>以下のサイトからandroid-sdkのzipファイル（android-sdk_r24.4.1-windows.zip）をダウンロードし、任意のディレクトリに解凍します。
<br/><a href="https://developer.android.com/studio/index.html?hl=ja" target="android-sdk">
https://developer.android.com/studio/index.html?hl=ja</a>
1. **Node.js**
<br/>以下のサイトからNode.jsのインストーラー（Windows Installer (.msi)）をダウンロードし、実行します。
<br/><a href="https://nodejs.org/ja/download/" target="node.js">https://nodejs.org/ja/download/</a>
1. **Appium**
<br/>コマンドプロンプトで以下のコマンドを実行します。
```
npm install -g appium
```
4. **環境変数**
<br/>コマンドプロンプトを管理者モードで起動し、以下のコマンドを実行します。
```
setx ANDROID_HOME "<android-sdkの解凍先ディレクトリ>" -m
setx PATH "%PATH%;%ANDROID_HOME%" -m
```


### 実行環境の準備 (macOS)

下記コマンドでソフトウェアの入手およびインストールを行います。

```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew install node
npm install -g appium
brew install android-sdk
```

### Android SDK追加パッケージの準備

Android SDK追加パッケージは、Android SDK標準のパッケージ管理マネージャ「Android SDK Manager」を利用して入手・インストールを行います。

1. Android SDK Managerを起動します。
* **Windows**
<br/>解凍先ディレクトリの「SDK Manager.exe」を開きます。
* **macOS**
<br/>ターミナルで以下のコマンドを実行します。
```
android
```
2. 必要なパッケージにチェックを入れて「Install X packages...」ボタンをクリックします。
<img src="https://raw.githubusercontent.com/wiki/sitoolkit/sit-wt-all/img/Android上のブラウザでのテスト/android-sdk_select_package.png"/>
2. ライセンス確認ウィンドウが開くので、同意してインストールを「Install」ボタンをクリックします。
<img src="https://raw.githubusercontent.com/wiki/sitoolkit/sit-wt-all/img/Android上のブラウザでのテスト/android-sdk_accept_license.png"/>

#### 補足

* **Intel x86 Emulator Accelerator(HAXM installer)**
<br/>Android SDK Managerで指定されているバージョンのものが入手できない場合は、配布サイトから個別に入手する必要があります。
ダウンロード・インストール方法の詳細は以下のサイトを参照してください。
<br/><a href="https://software.intel.com/en-us/android/articles/intel-hardware-accelerated-execution-manager" target="HAXM_installer">
https://software.intel.com/en-us/android/articles/intel-hardware-accelerated-execution-manager</a>



## プロパティファイル作成
テスト実行時に必要となるプロパティファイルを作成します。コマンドプロンプトまたはターミナルで下記コマンドを実行します。

```
cd project_root
mkdir -p src¥main¥resources    <- Windows
mkdir -p src/main/resources    <- macOS
(echo browserName=browser&echo deviceName=Android) > src/main/resources/capabilities.properties
```

<!-- 
上記ではDesired Capabilitiesと呼ばれる、Appium Serverの振る舞いを定義するキー・値のペアを、
SIT-WTが使用するプロパティファイルcapability.propertiesとして作成しています。
-->

## エミュレータの準備

### Android Virtual Device (AVD)の作成

エミュレートするデバイスの環境設定である、AVDを作成します。

<!-- 
AVDとはシミュレートしたいデバイスを定義するための環境設定です。
AVDで定義するプロパティには、ハードウェアプロファイルやシステムイメージ、ストレージ領域、スキンなどがあります。
-->

1. Android Virtual Device (AVD) Managerを起動します。
* **Windows**
<br/>解凍先ディレクトリの「AVD Manager.exe」を開きます。
* **macOS**
<br/>ターミナルで以下のコマンドを実行します。
```
android avd
```
2. 「Create...」ボタンをクリックします。
<img src="https://raw.githubusercontent.com/wiki/sitoolkit/sit-wt-all/img/Android上のブラウザでのテスト/avd_manager.png"/>
2. 以下の例のように設定します。CPU/ABIには「Intel Atom (x86)」を設定します。入力が終わったら「OK」ボタンをクリックします。
<img src="https://raw.githubusercontent.com/wiki/sitoolkit/sit-wt-all/img/Android上のブラウザでのテスト/create_avd.png"/>
2. 確認画面が表示されるので、「OK」ボタンをクリックします。
<img src="https://raw.githubusercontent.com/wiki/sitoolkit/sit-wt-all/img/Android上のブラウザでのテスト/result_of_creating_avd.png"/>
一覧に作成したAVDが表示されればOKです。

### エミュレータの起動

1. AVD Managerで起動したいAVDを選択し、「Start...」ボタンをクリックします。
<img src="https://raw.githubusercontent.com/wiki/sitoolkit/sit-wt-all/img/Android上のブラウザでのテスト/start_avd.png"/>
1. デフォルトのまま「Launch」ボタンをクリックします。
<img src="https://raw.githubusercontent.com/wiki/sitoolkit/sit-wt-all/img/Android上のブラウザでのテスト/launch_avd.png"/>
1. エミュレータが起動し、HOME画面が表示されればOKです。
<img src="https://raw.githubusercontent.com/wiki/sitoolkit/sit-wt-all/img/Android上のブラウザでのテスト/android_emulator.png"/>

## 実機の準備

### USBデバッグの許可

USBデバッグの許可を有効にし、Appiumから端末へのアクセスを有効にします。

1. テスト対象端末の「設定」メニュー＞「端末情報」を開き、「ビルド番号」を連続でタップします。
指定回数をタップすると、デベロッパーになった旨のメッセージが表示されます。
設定に戻ると「開発者向けオプション」が追加されているはずです。
1. 開発者向けオプションを開き、USBデバッグの設定を有効にします。

上記準備ができたら、PCと実機をUSBで接続します。

## テストの実行

### 準備

テスト実行前に、テストの実行に必要となるソフトウェアを起動します。

#### Appiumの起動 (Windows)

```
start appium
```

#### Appiumの起動 (macOS)

```
osascript -e 'tell application "Terminal" to do script "export ANDROID_HOME=/usr/local/opt/android-sdk; appium"'
```

### テスト実行

上記ソフトウェア起動後、以下のコマンドを実行します。

```
cd project_root
mvn clean verify -Ddriver.type=android
```
