## Applovin

■導入手順<br>

 ① **AndroidManifest.xmlに記述を追加**<br>
 以下の内容を追加します。

  ■ meta-data

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

■ uses-permission

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

<a id="applovin-config-changes"></a>
■ activity

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```  
<a id="package_name"></a>②<b>パッケージ名に関しての注意点</b><br> アプリのパッケージ名が、管理画面側で登録したパッケージ名と一致していないとApplovin側の動画が配信できないので、必ず一致するようにしてください。<br> なお、Applovin側の仕様において、パッケージ名の一致の確認の際に、小文字と大文字の区別はされておりません。<br>

##### ③ ProGuardの設定

```groovy
-keep interface com.applovin.sdk.**
-keep class com.applovin.** { *; }
-dontwarn com.applovin.**
```

### 配信条件に関して

Applovinの動画広告は、現状 **Android 4.2** 以上の端末にのみ配信する設定になっております。こちらは動画リワード・動画インタースティシャル・動画ネイティブに共通した仕様です。



## Applovin (リワード・インタースティシャル・ネイティブ)

### 導入手順

<span style="color:red;">※[iOSビルド設定自動化スクリプト](/setting/ios-automation.html)をご利用の場合はこちらの手順は必要ありません</span>

① サンプル内の **adnetworks/AppLovin** フォルダをXcodeにドラッグ&ドロップします。<br>
「Add to targets」で対象のプロジェクトを選択してFinishを押下します。

![Applovin](./images/adnetwork-ios/applovin/1-1-1.png)

② Build Phases > Link Binary With Libraries を展開して+ボタンを押下します。
 
③ 以下のフレームワークを追加します。
 
AdSupport / AVFoundation / CoreTelephony / CoreGraphics / CoreMedia / MediaPlayer / SystemConfiguration / StoreKit / UIKit
<br><span style="color:red;">
※他のSDKにて導入済のフレームワークは省略して下さい。
</span>
 
![Applovin](./images/adnetwork-ios/applovin/1-1-2.png)
  
④ アドフリくん動画リワードSDKのimportの後で、下記ヘッダをimportして下さい。
 
```obj-c
■アドフリくん動画リワード (applovin)のインポート
#import "MovieReward6000.h"
    
■アドフリくん動画インタースティシャル (applovin)のインポート
#import "MovieInterstitial6000.h"
```
  
⑤ [ARC環境でない場合]**Build Phases > Compile Sources**を展開して、<br>
**MovieReward6000.m / MovieInterstitial6000.m** の**Compiler Flags**に「**-fobjc-arc**」を追加して下さい。
 
![Applovin](./images/adnetwork-ios/applovin/1-1-3.png)
 
### エラーコード確認方法

**MovieReward6000.m** にApplovinのデリゲートメソッドが実装されています。<br>
広告の読み込みに失敗した際は、下記メソッドが呼び出されます。
 
```obj-c
- (void)adService:(ALAdService *)adService didFailToLoadAdWithError:(int)code {
    NSLog(@"didFailToLoadAdWithError");
    NSLog(@"error code:%d", code);  //エラーコード表示追加部分(たとえば、204は在庫切れ)
}
```
  
<span style="color:red;">※エラーコードの詳細に関しては、 AppLovin SDK内のALErrorCodes.h をご確認下さい</span>

### バンドルIDについて

実行中のアプリと申請時のアプリのバンドルIDが異なると、広告が正常に返却されない可能性があります。<br>
サンプルアプリ等でも、申請時のバンドルIDに変更をお願い致します。 (異なる場合、isPreparedメソッドの実行時に MovieReward6000.mより下記のログがXcodeのコンソールに出力されます)

```obj-c
[ADF]アプリのバンドルIDが、申請されたものと異なります。
```

### SDK公式ドキュメント

SDKの仕様の詳細に関しては、下記をご確認下さい。<br>
[https://support.applovin.com/support/home](https://support.applovin.com/support/home)

### 配信条件に関して

Applovinの動画広告は、現状 **iOS 9.0** 以上の端末にのみ配信する設定になっております。こちらは動画リワード・動画インタースティシャル・動画ネイティブに共通した仕様です。
