## 実機確認 (iOS)

1, File > Build Settings でビルド設定画面を開き「Player Settings」ボタンを押下します。  
2, Inspector 「Target iOS Version」を iOS 7.0 以上に設定します。
 
※Xcodeでも設定可能です。TARGETS > Build Settings > Deployment の iOS Deployment Target を変更してください。  
※アドフリくん対応OSにつきまして 、本マニュアル冒頭 <span style="color:green;">[対応バージョン・要件](../requirements.md)</span>をご参照ください。

![Sdk Setting](images/setting/1-4-1.png)   

3, 「Build」ボタンを押下し、作成されたファイルをダブルクリックして、 Xcodeを起動します。
 
※Bundle Identifierにアンダーバーが入っているとビルドエラーが発生します。  
Player Settings > Inspector 「Bundle Identifier」を変更の上、再度ビルドを行ってください。
  
![Sdk Setting](images/setting/1-4-2.png)
  
4, 以下アドネットワークを利用する場合は、指定のリソースファイルをXcodeプロジェクトの TARGETS「Unity-iPhone」→「Build Phases」→「Copy Bundle Resources」に追加する必要があります。

|アドネットワーク|リソースファイルの場所|
| :-: | :-: |
|AppLovin| Frameworks/Plugins/iOS/adnetworks/AppLovin/AppLovin.embeddedframework/Resources/AppLovinSDKResources.bundle |
|Nend| Frameworks/Plugins/iOS/adnetworks/NendAd/NendAd.embeddedframework/Resources/NendAdResource.bundle |
|Pangle| Frameworks/Plugins/iOS/adnetworks/Pangle/Pangle.embeddedframework/BUAdSDK.bundle |
|AdMob(ネイティブ広告のみ)| Libraries/Plugins/iOS/adnetworks/AdMob/MovieNativeAdView6019.xib |

![Sdk Setting](images/setting/1-4-6.png)

5, XcodeのRunボタンを押下して、実機端末で起動が確認できたら完了です  
