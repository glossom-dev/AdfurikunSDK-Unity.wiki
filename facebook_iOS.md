##Facebook Audience Network(リワード・インタースティシャル・ネイティブ)

### 導入手順

<span style="color:red;">※[iOSビルド設定自動化スクリプト](/setting/ios-automation.html)をご利用の場合はこちらの手順は必要ありません</span>

① サンプル内の **adnetworks/FAN** フォルダをXcodeにドラッグ&ドロップします。<br>
「Add to targets」で対象のプロジェクトを選択してFinishを押下します。

② Build Phases > Link Binary With Libraries を展開して+ボタンを押下します。
  
③ アドフリくん動画リワードSDKのimportの後で、下記ヘッダをimportして下さい。
 
```objc
//アドフリくん動画リワード (FAN)のインポート
#import "MovieReward6016.h"

//アドフリくん動画インタースティシャル (FAN)のインポート
#import "MovieInterstitial6016.h"

//アドフリくん動画ネイティブ (FAN)のインポート
#import "MovieNative6016.h"
```
  
④ [ARC環境でない場合]**Build Phases > Compile Sources**を展開して、<br>
**MovieReward6016.m / MovieInterstitial6016.m / MovieNative6016.m** の**Compiler Flags**に「**-fobjc-arc**」を追加して下さい。
 