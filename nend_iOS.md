## nend (リワード・インタースティシャル)

### 導入手順

<span style="color:red;">※[iOSビルド設定自動化スクリプト](/setting/ios-automation.html)をご利用の場合はこちらの手順は必要ありません</span>

①サンプル内の **adnetworks/NendAd** フォルダをXcodeにドラッグ&ドロップします。<br>
「Add to targets」で対象のプロジェクトを選択してFinishを押下します。

![Nend](./images/adnetwork-ios/nend/1-1-1.png)

②Build Phases > Link Binary With Libraries を展開して+ボタンを押下します。
 
③以下のframeworkを追加します。
 
AdSupport / Security / ImageIO / AVFoundation / CoreMedia / SystemConfiguration / <span style="color:red;">WebKit</span>  

また、以下のフレームワークを追加することで、広告配信により詳細な情報を使用することが可能となります。  
CoreLocation / CoreMotion / CoreTelephony

<span style="color:red;">
※赤文字はOptionalを選択<br>
※他のSDKにて導入済のframeworkは省略して下さい。<br>
</span>
 
![Nend](./images/adnetwork-ios/nend/1-1-2.png)
  
④アドフリくん動画リワードSDKのimportの後で、下記ヘッダをimportして下さい。
 
```objc
//アドフリくん動画リワード (nend)のインポート
#import "MovieReward6009.h"
    
//アドフリくん動画インタースティシャル (nend)のインポート
#import "MovieInterstitial6009.h"
```
  
⑤**[ARC環境でない場合]** Build Phases > Compile Sources を展開して、**MovieReward6009.m** / **MovieInterstitial6009.m** のCompiler Flagsに `-fobjc-arc` を追加して下さい。
 
![Nend](./images/adnetwork-ios/nend/1-1-3.png)

### Nend対応環境

- iOS 7 以上が動作保障対象となります。  
- iOS 8.1 未満のOSでは広告は表示されません。