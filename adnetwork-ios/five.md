## Five (インタースティシャル)

### 導入手順

<span style="color:red;">※[iOSビルド設定自動化スクリプト](/setting/ios-automation.html)をご利用の場合はこちらの手順は必要ありません</span>

① サンプル内の **adnetworks/Five** フォルダをXcodeにドラッグ&ドロップします。<br>
「Add to targets」で対象のプロジェクトを選択してFinishを押下します。

![Five](../images/adnetwork-ios/Five/1-1-1.png)

② Build Phases > Link Binary With Libraries を展開して+ボタンを押下します。
 
③ 以下のフレームワークを追加します。
 
AdSupport / AVFoundation / CoreMedia / CoreTelephony / SystemConfiguration
<br><span style="color:red;">
※他のSDKにて導入済のフレームワークは省略して下さい。
</span>
 
![Five](../images/adnetwork-ios/Five/1-1-2.png)
  
④ アドフリくん動画リワードSDKのimportの後で、下記ヘッダをimportして下さい。
 
```objc
//アドフリくん動画リワード (Five)のインポート
#import "MovieInterstitial6008.h"
```
  
⑤ [ARC環境でない場合]**Build Phases > Compile Sources**を展開して、<br>**MovieInterstitial6008.m** の**Compiler Flags**に「**-fobjc-arc**」を追加して下さい。
 
![Five](../images/adnetwork-ios/Five/1-1-3.png)
 
### テストモードから本番モードへの切り替え

Fiveのテストモード/本番モードの制御は、実装側で行っています。<br>
本番で配信する際は、**MovieInterstital6008.m**の**[self.testFlg = YES];**を、コメントアウトして下さい。
 
```objc
//Movienterstitial6008.m

///(略)
- (void)setData:(NSDictionary *)data {
	NSLog(@"data %@", data);
	self.testFlg = [[data objectForKey:@"test_flg"] boolValue];
	//本番リリース前、ソースコードを元に戻してください。
	//self.testFlg = YES;

///(略)
```

### バンドルIDについて

実行中のアプリと申請時のアプリのバンドルIDが異なると、広告が正常に返却されない可能性があります。<br>
サンプルアプリ等でも、申請時のバンドルIDに変更をお願い致します。 (異なる場合、isPreparedメソッドの実行時に MovieReward6008.mより下記のログがXcodeのコンソールに出力されます)

```obj-c
[ADF]アプリのバンドルIDが、申請されたものと異なります。
```