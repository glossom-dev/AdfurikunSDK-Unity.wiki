##Pangle (リワード・インタースティシャル)

### 導入手順

<span style="color:red;">※[iOSビルド設定自動化スクリプト](/setting/ios-automation.html)をご利用の場合はこちらの手順は必要ありません</span>

① サンプル内の **adnetworks/Pangle** フォルダをXcodeにドラッグ&ドロップします。<br>
「Add to targets」で対象のプロジェクトを選択してFinishを押下します。

② Build Phases > Link Binary With Libraries を展開して+ボタンを押下します。
 
③ 以下のフレームワークを追加します。
 
Accelerate / AdSupport / AVFoundation / CoreLocation / CoreMedia / CoreMotion / CoreTelephony / 
libc++ / libresolv.9 / libsqlite3 / libz / MediaPlayer / MobileCoreServices / StoreKit / SystemConfiguration / WebKit
<br><span style="color:red;">
※他のSDKにて導入済のフレームワークは省略して下さい。
</span>
  
④ アドフリくん動画リワードSDKのimportの後で、下記ヘッダをimportして下さい。
 
```objc
//アドフリくん動画リワード (Pangle)のインポート
#import "MovieReward6017.h"

//アドフリくん動画インタースティシャル (Pangle)のインポート
#import "MovieInterstitial6017.h"
```
  
⑤ [ARC環境でない場合]**Build Phases > Compile Sources**を展開して、<br>
**MovieReward6017.m / MovieInterstitial6017.m** の**Compiler Flags**に「**-fobjc-arc**」を追加して下さい。

### バンドルIDについて

実行中のアプリと申請時のアプリのバンドルIDが異なると、広告が正常に返却されない可能性があります。<br>
サンプルアプリ等でも、申請時のバンドルIDに変更をお願い致します。 (異なる場合、isPreparedメソッドの実行時に MovieReward6017.mより下記のログがXcodeのコンソールに出力されます)

```obj-c
[ADF]アプリのバンドルIDが、申請されたものと異なります。
```
 