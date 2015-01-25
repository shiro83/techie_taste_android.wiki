
# インストール〜設定  

## 構成
JDK + Andorid Studio + Android SDK

## 環境
Mac OSX 10.9.4  

## インストール
### JDK

1.  インストールしてない場合はインストール（JDK7以上）  
[MacにJava(JDK)をインストール](http://qiita.com/ryo0301/items/3c9a02e03b4e9a41f576) ←この辺を参考  

### Android SDK 

1.  [https://developer.android.com/sdk/index.html#Other](https://developer.android.com/sdk/index.html#Other) にアクセスし、「android-sdk_<version>-macosx.zip」をクリック、適当に「agree」してダウンロードする。※stand-alone Android SDK Toolsをダウンロード

1.  android-sdk_<version>-macosx.zipを解凍して出来た「/android-sdk-macosx」を/Applications/sdkを作成し移動する。 

### Android Studio  

1.  [https://developer.android.com/sdk/installing/studio.html](https://developer.android.com/sdk/installing/studio.html) にアクセスし「Download Android Studio Beta with the Android SDK for Mac」をクリック、適当に「agree」してダウンロードする。

1. android-studio-ide-<version>-mac.zipを解凍して出来た「Android Studio」を`/Applications/sdk`に移動する。  

1. 「Android Studio」をダブルクリックで起動する。※Macのセキュリティで起動出来ない場合はシステム環境設定>セキュリティとプライバシーに移動し、いい感じに解除する


## 設定

### SDKダウンロード
1. 「Welcome to Android Studio」の画面で`Configure -> Project Defaults -> Project Structure`を選択し、Android SDK location:に`/Applications/sdk/android-sdk-macosx`を設定する。

1. Configure -> SDK Managerを選択し、「SDK Manager」を起動し、下記をインストールする。
> **Note:**   
> 残りのインストールはお好み（入れれば入れるほど重くなる）  
> 同意する時、左のリストをクリックするのがコツ  
> ５回ぐらいUpdateする
> ADBでエラーとなるが無視  
> インストール時間は1時間程度  
   
* Android SDK Tools
* Android SDK Platform-tools
* Android SDK Build-tools（最新）
* Android L(全部)
* Android 4.4W(全部)
* Android 4.4.2(全部)
* Android Support Repository
* Android Support Library
* Google Play services
* Google Repository

### IDE
1. 日本語化　[[今から / 今さら] 始める Android Studio Setup (Hello world 付き)](http://qiita.com/kasaharu/items/357339340fa59ca9d978)  ←この辺を参考

1. IDEの設定　[Android Studio のインストールから一通り設定するまでのメモ](http://qiita.com/bird_nitryn/items/f3e038f6f81b7af4f1e7)

## テスト
1. 「Welcome to Android Studio」の画面で`New Project`を選択する。
1. Application Name等を適当に入力し、「Next」を押下する。
1. 「Phone and Tablet」にチェックを入れ、「Minimum SDK」で「API19 Android4.4(Kitkat)」を選択し、「Next」を押下する。
1. 「Blank Activety」を選択し、「Next」を押下する。
1. 「Finish」を押下する。
1. Tool -> Android -> Sync Project with Gradle Files を押下する。
1. Tool -> Android -> AVD Manager を押下し、「Create a virtual device」を押下する。
1. 「Nexus 4」を選択し、「Next」を押下する。
1. `Release Name=KitKat` `API Level=19` `ABI=armeabi-v7a` `Target=Android 4.4.2` を選択し、「Next」を押下する。
1. 「Finish」「OK」を押下する。
1. Build -> Clean Project を押下する。
1. Run -> Run'app' を押下する。
1. エミュレータが起動したら、マウスでフリックするようにロックを解除、「Hello world!」と出れば成功。
