##UnityAds (リワード)

### 導入手順

<span style="color:red;">※[iOSビルド設定自動化スクリプト](/setting/ios-automation.html)をご利用の場合はこちらの手順は必要ありません</span>

① サンプル内の **adnetworks/UnityAds** フォルダをXcodeにドラッグ&ドロップします。<br>
「Add to targets」で対象のプロジェクトを選択してFinishを押下します。

![UnityAds](../images/adnetwork-ios/unityAds/1-1-1.png)

② Build Phases > Link Binary With Libraries を展開して+ボタンを押下します。
 
③ 以下のフレームワークを追加します。
 
StoreKit / AdSupport / AVFoundation / CFNetwork / CoreFoundation / CoreMedia / CoreTelephony / SystemConfiguration
<br><span style="color:red;">
※他のSDKにて導入済のフレームワークは省略して下さい。
</span>

![UnityAds](../images/adnetwork-ios/unityAds/1-1-2.png)
  
④ アドフリくん動画リワードSDKのimportの後で、下記ヘッダをimportして下さい。
 
```objc
//アドフリくん動画リワード (UnityAds)のインポート
#import "MovieReward6001.h"
```
  
⑤ [ARC環境でない場合]**Build Phases > Compile Sources**を展開して、<br>
**MovieReward6001.m** の**Compiler Flags**に「**-fobjc-arc**」を追加して下さい。
 
![UnityAds](../images/adnetwork-ios/unityAds/1-1-3.png)
  
### SDK公式ドキュメント

SDKの仕様の詳細に関しては、下記をご確認下さい。<br>
[http://unityads.unity3d.com/help/index](http://unityads.unity3d.com/help/index)

### 再生完了後、アプリをインストールしようとしても出来ないケース

UnityAdsではストアの表示を SKStoreProductViewControllerを使用しています。<br>
こちらはAppStore向けの署名を含んだバイナリでないとビュー内でのダウンロードに失敗する仕組みになっています。<br>
[http://stackoverflow.com/questions/13004357/app-cant-be-installed-with-skstoreproductviewcontroller](http://stackoverflow.com/questions/13004357/app-cant-be-installed-with-skstoreproductviewcontroller)