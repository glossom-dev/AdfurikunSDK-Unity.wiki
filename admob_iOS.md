##AdMob(リワード・インタースティシャル)

### 導入手順

<span style="color:red;">※[iOSビルド設定自動化スクリプト](/setting/ios-automation.html)をご利用の場合はこちらの手順は必要ありません</span>

① サンプル内の **adnetworks/AdMob** フォルダをXcodeにドラッグ&ドロップします。<br>
「Add to targets」で対象のプロジェクトを選択してFinishを押下します。

② Build Phases > Link Binary With Libraries を展開して+ボタンを押下します。
  
③ アドフリくん動画リワードSDKのimportの後で、下記ヘッダをimportして下さい。
 
```objc
//アドフリくん動画リワード (AdMob)のインポート
#import "MovieReward6019.h"

//アドフリくん動画インタースティシャル (AdMob)のインポート
#import "MovieInterstitial6019.h"
```
  
④ [ARC環境でない場合]**Build Phases > Compile Sources**を展開して、<br>
**MovieReward6019.m / MovieInterstitial6019.m** の**Compiler Flags**に「**-fobjc-arc**」を追加して下さい。
 