## AdColony (リワード・インタースティシャル)

### 要件

- iOS 6からコンパイル可能ですが、動画広告はiOS 8以上でのみ表示されます

### 導入手順

<span style="color:red;">※[iOSビルド設定自動化スクリプト](/setting/ios-automation.html)をご利用の場合はこちらの手順は必要ありません</span>

① サンプル内の **adnetworks/AdColony** フォルダをXcodeにドラッグ&ドロップします。<br>
「Add to targets」で対象のプロジェクトを選択してFinishを押下します。

![AdColony](../images/adnetwork-ios/adcolony/1-1-1.png)

② Build Phases > Link Binary With Libraries を展開して+ボタンを押下します。

③ 以下のフレームワークを追加します。

libz.1.2.5.dylib / AdColony / AdSupport / AudioToolbox / AVFoundation / CoreTelephony / EventKit /  <span style="color:red;">JavaScriptCore</span> / MessageUI /
Social / StoreKit / SystemConfiguration / <span style="color:red;">WatchConnectivity</span> / <span style="color:red;">WebKit</span><br>

<span style="color:red;">
※赤文字はOptionalを選択<br>
※他のSDKにて導入済のフレームワークは省略して下さい。
</span>

![AdColony](../images/adnetwork-ios/adcolony/1-1-2.png)

④ アドフリくん動画リワードSDKのimportの後で、下記ヘッダをimportして下さい。

```objc
//アドフリくん動画リワード (AdColony)のインポート
#import "MovieReward6002.h"

//アドフリくん動画インタースティシャル (AdColony)のインポート
#import "MovieInterstitial6002.h"
```

⑤ [ARC環境でない場合]**Build Phases > Compile Sources**を展開して、<br>
**MovieReward6002.m / MovieInterstitial6002.m** の**Compiler Flags**に「**-fobjc-arc**」を追加して下さい。

![AdColony](../images/adnetwork-ios/adcolony/1-1-3.png)

⑥ App Transport Security (ATS)

iOS 9のリリースと共にAppleはATSを導入しました。これはアプリにセキュアなネットワーク接続をするよう要求するものであり、TLSのバージョン
、暗号化方式、およびサーバの証明書などについてATSの仕様に則った形でHTTPS接続することを強制します。

ATSを有効のまま利用したい場合は以下の項目をアプリのplistに追加してください。

```xml
<key>NSAppTransportSecurity</key>
<dict>
<key>NSAllowsArbitraryLoads</key>
<false/>
<key>NSAllowsLocalNetworking</key>
<true/>
<key>NSAllowsArbitraryLoadsInWebContent</key>
<true/>
</dict>
```

その他のATSに関する設定は下記のAdColony導入ドキュメントを御覧ください。
[https://github.com/glossom-dev/AdColony-iOS-SDK-3-JP-Support#step-3-app-transport-security-ats-の設定](https://github.com/glossom-dev/AdColony-iOS-SDK-3-JP-Support#step-3-app-transport-security-ats-の設定)

### SDK公式ドキュメント

SDKの仕様の詳細に関しては、下記をご確認下さい。<br>
[https://github.com/glossom-dev/AdColony-iOS-SDK-3-JP-Support](https://github.com/glossom-dev/AdColony-iOS-SDK-3-JP-Support)

### Xcode7について

iOS9 SDK(Xcode 7)についてのAdColony 対応方法は、<br>
以下の公式ページをご確認ください。(ATSの無効化など)<br>
[https://github.com/glossom-dev/AdColony-iOS-SDK-3-JP-Support#5-app-transport-security-ats-と-ios-10](https://github.com/glossom-dev/AdColony-iOS-SDK-3-JP-Support#5-app-transport-security-ats-と-ios-10)

### <a id="adcolony-privacy-settings"></a>Xcode8・iOS10対応について

AppleはiOS10でカメラやフォトライブラリなど 機能を利用する際にその利用用途をplistファイルへ記載するよう要求するようになりました。AdColony SDK がこれらの機能を使うために、**Xcode8でiOS10をターゲットにビルドする場合**は、以下の項目をアプリのplistファイルに追加してください。<br>
plistファイルに利用用途の説明がない場合には、Appleによる自動的なリジェクトが発生します。

```xml
<key>NSCalendarsUsageDescription</key>
<string>Adding events</string>
<key>NSPhotoLibraryUsageDescription</key>
<string>Taking selfies</string>
<key>NSCameraUsageDescription</key>
<string>Taking selfies</string>
<key>NSMotionUsageDescription</key>
<string>Interactive ad controls</string>
```
