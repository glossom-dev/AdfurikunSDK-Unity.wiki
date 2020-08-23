##Tapjoy (リワード・インタースティシャル)

### 導入手順
 
<span style="color:red;">※[iOSビルド設定自動化スクリプト](/setting/ios-automation.html)をご利用の場合はこちらの手順は必要ありません</span>

① サンプル内の **adnetworks/Tapjoy** フォルダをXcodeにドラッグ&ドロップします。<br>
「Add to targets」で対象のプロジェクトを選択してFinishを押下します。

![Tapjoy](../images/adnetwork-ios/tapjoy/1-1-1.png)

② Build Phases > Link Binary With Libraries を展開して+ボタンを押下します。
 
③ 以下のフレームワークを追加します。
 
AdSupport / CFNetwork / CoreData / CoreGraphics / <span style="color:red;">CoreLocation</span> / CoreMotion / <span style="color:red;">CoreTelephony</span> / EventKitUI / EventKit / Foundation / libc++ / libsqlite3.0 / libxml2 / libz / Mapkit / MediaPlayer / MessageUI / MobileCoreServices / <span style="color:red;">PassKit</span> / QuartzCore / Security / <span style="color:red;">Social</span> / <span style="color:red;">StoreKit</span> / SystemConfiguration / Twitter / UIKit / ImageIO
 <br><span style="color:red;">
 ※赤文字はOptionalを選択<br>
※他のSDKにて導入済のframeworkは省略して下さい。<br>
※ImageIO.framework (SDK 11.10 以降)<br>
※CoreLocation (SDK 11.9.0 以降ではオプション)<br>
※MessageUI (SDK 11.9.0 以降では不要)<br>
 
![Tapjoy](../images/adnetwork-ios/tapjoy/1-1-2.png)
  
④ アドフリくん動画リワードSDKのimportの後で、下記ヘッダをimportして下さい。
 
```objc
//アドフリくん動画リワード (Tapjoy)のインポート
#import "MovieReward6005.h"
  
//アドフリくん動画インタースティシャル (Tapjoy)のインポート
#import "MovieInterstitial6005.h"
```
  
⑤ [ARC環境でない場合]**Build Phases > Compile Sources**を展開して、<br>
**MovieReward6005.m / MovieInterstitial6005.m** の**Compiler Flags**に「**-fobjc-arc**」を追加して下さい。
 
![Tapjoy](../images/adnetwork-ios/tapjoy/1-1-3.png)
 
### テストモードから本番モードへの切り替え

Tapjoy テストモード/本番モードの制御は、実装側で行っています。<br>
(テストモードはTapjoySDK実装関連の全てのアクションを参照可能にします。ログはXcodeコンソールに表示されます。)<br>
本番で配信する際は、**MovieReward6005.m**の**[Tapjoy setDebugEnabled:YES];**を、コメントアウトして下さい。
 
```objc
//MovieReward6005.m

///(略)
- (void)setData:(NSDictionary *)data {
	NSLog(@"data %@", data);
	//こちらのコメントアウトで、本番モードへの切り替えを行う
	//[Tapjoy setDebugEnabled:YES];

/// (略)
```
<span style="color:red;">※広告内容はテスト案件にはなりません。</span>
