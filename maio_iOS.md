## Maio (リワード・インタースティシャル)

### 導入手順

<span style="color:red;">※[iOSビルド設定自動化スクリプト](/setting/ios-automation.html)をご利用の場合はこちらの手順は必要ありません</span>

① サンプル内の **adnetworks/Maio** フォルダをXcodeにドラッグ&ドロップします。<br>
「Add to targets」で対象のプロジェクトを選択してFinishを押下します。

![Maio](./images/adnetwork-ios/maio/1-1-1.png)

② Build Phases > Link Binary With Libraries を展開して+ボタンを押下します。
 
③ 以下のフレームワークを追加します。
 
AdSupport / AVFoundation / MobileCoreServices / CoreMedia
<br><span style="color:red;">
※他のSDKにて導入済のフレームワークは省略して下さい。
</span>
 
![Maio](./images/adnetwork-ios/maio/1-1-2.png)
  
④ アドフリくん動画リワードSDKのimportの後で、下記ヘッダをimportして下さい。
 
```objc
//アドフリくん動画リワード (Maio)のインポート
#import "MovieReward6004.h"
  
//アドフリくん動画インタースティシャル (Maio)のインポート
#import "MovieInterstitial6004.h"
```
  
⑤ [ARC環境でない場合]**Build Phases > Compile Sources**を展開して、<br>
**MovieReward6004.m / MovieInterstitial6004.m** の**Compiler Flags**に「**-fobjc-arc**」を追加して下さい。
 
![Maio](./images/adnetwork-ios/maio/1-1-3.png)
 
### テストモードから本番モードへの切り替え

Maioのテストモード/本番モードの制御は、実装側で行っています。<br>
本番で配信する際は、**MovieReward6004.m**の**[Maio setAdTestMode:YES];**を、コメントアウトして下さい。
 
```objc
//MovieReward6004.m

///(略)
- (void)setData:(NSDictionary *)data {
	NSLog(@"data %@", data);
	//こちらのコメントアウトで、本番モードへの切り替えを行う
	//[Maio setAdTestMode:YES];

///(略)
```