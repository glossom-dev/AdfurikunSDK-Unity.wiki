## Afio (リワード・インタースティシャル)

### 要件

iOS 8.0 以降、 Xcode 9 以降

### 導入手順

①サンプル内の **adnetworks/Afio** フォルダをXcodeにドラッグ&ドロップします。<br>
「Add to targets」で対象のプロジェクトを選択してFinishを押下します。

![AfiO](../images/adnetwork-ios/afio/1-1-1.png)

②Build Phases > Link Binary With Libraries を展開して+ボタンを押下します。

③以下のframeworkを追加します。

| framework |  |
| --- | :-: |
| libAMoAd.a | Required |
| AdSupport.framework | Required |
| AVFoundation.framework | Required |
| CoreMedia.framework | Required |
| ImageIO.framework | Required |
| StoreKit.framework | Required |

<span style="color:red;">※他のSDKにて導入済のframeworkは省略して下さい。</span>

④Target の Build Settings > Linking > Other Linker Flags に -ObjC を追加します。
