##Vungle (リワード)

### 要件

- Vungle iOS SDK はiOS 8 以上のみをサポートしています。
- アドフリくんに含まれているVungleのバージョンでは **Xcode 9.0以上** をサポートしています。<span style="color:red;">Xcodeの下位バージョンでビルドする場合にはVungle SDKを外してください。</span>

### 導入手順

<span style="color:red;">※[iOSビルド設定自動化スクリプト](/setting/ios-automation.html)をご利用の場合はこちらの手順は必要ありません</span>

① サンプル内の **adnetworks/Vungle** フォルダをXcodeにドラッグ&ドロップします。<br>
「Add to targets」で対象のプロジェクトを選択してFinishを押下します。

![Vungle](../images/adnetwork-ios/vungle/1-1-1.png)

② Build Phases > Link Binary With Libraries を展開して+ボタンを押下します。
 
③ 以下のフレームワークを追加します。
 
AdSupport / AudioToolBox / AVFoundation / CFNetwork / CoreGraphics / CoreMedia / Foundation / libz / libsqlite3 / MediaPlayer / QuartzCore / StoreKit / SystemConfiguration / UIKit / <span style="color:red;">WebKit</span>
<br><span style="color:red;">
※赤文字はOptionalを選択<br>
※他のSDKにて導入済のフレームワークは省略して下さい。
</span>
 
![Vungle](../images/adnetwork-ios/vungle/1-1-2.png)
  
④ アドフリくん動画リワードSDKのimportの後で、下記ヘッダをimportして下さい。
 
```objc
//アドフリくん動画リワード (Vungle)のインポート
#import "MovieReward6006.h"
```
  
⑤ [ARC環境でない場合]**Build Phases > Compile Sources**を展開して、<br>
**MovieReward6006.m** の**Compiler Flags**に「**-fobjc-arc**」を追加して下さい。
 
![Vungle](../images/adnetwork-ios/vungle/1-1-3.png)
  
### SDK公式ドキュメント

SDKの仕様の詳細に関しては、下記をご確認下さい。<br>
[https://bd.vungle.com/sdk](https://bd.vungle.com/sdk)

### Xcode7・iOS9について

iOS9 SDK (Xcode 7) についてのVungleの対応方法は、以下の公式ページをご確認ください。(ATS 無効化など)<br>
[https://support.vungle.com/hc/ja/articles/204430550-Vungle-スタート-ガイド-iOS-SDK#ATS](https://support.vungle.com/hc/ja/articles/204430550-Vungle-スタート-ガイド-iOS-SDK#ATS)
 
### 再生完了後、アプリをインストールしようとしても出来ないケース

Vungleではストアの表示を SKStoreProductViewControllerを使用しています。<br>
こちらはAppStore向けの署名を含んだバイナリでないとビュー内でのダウンロードに失敗する仕組みになっています。<br>
[http://stackoverflow.com/questions/13004357/app-cant-be-installed-with-skstoreproductviewcontroller](http://stackoverflow.com/questions/13004357/app-cant-be-installed-with-skstoreproductviewcontroller)