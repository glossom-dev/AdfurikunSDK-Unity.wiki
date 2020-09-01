# Framework情報

### <a id="adnetwork-ad-type"></a>アドネットワークバージョン情報とサポートする広告種類

| Code | SDK | Version | 動画リワード | 動画インタースティシャル | 動画ネイティブ | 動画ネイティブFlex |
| :--: | :--: | :--: | :--: | :--: | :--: | :--: |
| Adf | Adfurikun | 3.3.1 | ○ | ○ | ○ | ○ |
| Adc | AdColony | 4.1.1 | ○ | ○ | | |
| Afi | AfiO | 5.2.8 | ○ | ○ | | |
| Alv | AppLovin | 6.11.1 | ○ | ○ | ○ | |
| Fve | Five | 20190704 | ○ | ○ | ○ | |
| Mai | Maio | 1.4.8 | ○ | ○ | | |
| Nnd | Nend | 5.3.0 | ○ | ○ | | |
| Pan | Pangle | 2.5.1.5 | ○ | ○ | | |
| Tpj | Tapjoy | 12.3.4 | ○ | ○ | | |
| Unt | UnityAds | 3.4.0 | ○ | ○ | | |
| Vng | Vungle | 6.4.6 | ○ | ○ | | ○ |
| Amb | AdMob | 7.52.0 | ○ | ○ | | |
| Fan | Facebook | 5.5.1 | ○ | ○ | ○ | | |

### <a id="adnetwork-framework"></a>導入するSDKごとの設定するFramework情報

* ○：Required
* △：Optional

| | Adf | Alv | Adc | Unt | Mai | Tpj | Vng | Fve | Nnd | Afi | Pan | Amb | Fan |
| -- | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: |
| Accelerate | | | | | | |  | | | | ○ | | |
| AdSupport | ○ | ○ | ○ | ○ | ○ | ○ |  | ○ | ○ | ○ | ○ | | |
| AudioToolbox |   | ○ | ○ |   |   |   |  | ○ |   | | | | |
| AVFoundation | ○ | ○ | ○ | ○ | ○ |   |  | ○ | ○ | ○ | ○ | | |
| CFNetwork |   |   |   | ○ |   | ○ |  |  |   | | | | |
| CoreAudio |   |   |   |   |   |  |   | ○ |   | | | | |
| CoreData |   |   |   |   |   | ○ |   |   |   | | | | |
| CoreFoundation |   |   |   | ○ |   |   | △  |   |   | | | | |
| CoreGraphics | ○ | ○ |   |   |   | ○ |  |   |  | | | | |
| CoreLocation |   |   |   |   |   | △ |   |   | ○ | | ○ | | |
| CoreMedia | ○ | ○ | ○ | ○ | ○ |   |  | ○ | ○ | ○ | ○ | | |
| CoreMotion |   |   |   |   |   | ○ |   |  | ○ | | ○ | | |
| CoreTelephony | ○ | ○ | ○ | ○ |   | △ |  | ○ | ○ | | ○ | | |
| EventKit |   |   | △ |   |   | ○ |   |  |   | | | | |
| EventKitUI |   |   |   |   |   | ○ |   |   |   | | | | |
| Foundation |   |   |   |   |   | ○ | △  |   |   | | | | |
| ImageIO |   |   |   |   |   | ○ |   |  | ○ | ○ | | | |
| JavaScriptCore |   |   | ○ |   |   |   |   |   |   | | | | |
| libc++ |   |   |   |   |   | ○ |   |   |   | | ○ | | |
| libresolv.9 |   |   |   |   |   | |   |   |   | | ○ | | |
| libsqlite3 |   |   |   |   |   | |  |   |   | | ○ | | |
| libsqlite3.0 |   |   |   |   |   | ○ |  |   |   | | | | |
| libz |   | ○ | ○ |   | ○ | ○ |  |   |   | | ○ | | |
| libz.1.2.5.dylib |   |   | ○ |   |   |   |   |   |   | | | | |
| Mapkit |   |   |   |   |   | ○ |   |   |   | | | | |
| MediaPlayer | ○ |  |   |   |   | ○ |  |   |   | | ○ | | |
| MessageUI |   |   | ○ |   |   | ○ |   |   |   | | | | |
| MobileCoreServices |   |   | ○ |   | ○ | ○ |   |   |   | | ○ | | |
| PassKit |   |   |   |   |   | △ |   |   |   | | | | |
| QuartzCore |   |   |   |   |   | ○ |  |   |   | | | | |
| SafariServices | ○ | ○ |   |   |   | |   |   | | | | | |
| Security |   |   |   |   |   | ○ |   |   | ○ | | | | |
| Social |   |   | △ |   |   | △ |   |   |   | | | | |
| StoreKit | ○ | ○ | △ | ○ |   | △ | △ |   |   | ○ | ○ | | |
| SystemConfiguration | ○ | ○ | ○ | ○ | ○ | ○ |  | ○ | ○ | | ○ | | |
| Twitter |   |   |   |   |   | ○ |   |    |   | | | | |
| UIKit | ○ | ○ |   |   |   | ○ |  |    |   | | | | |
| VideoToolBox |   |   |   |   |   |   |   | ○ |   | | | | |
| WatchConnectivity |   |   | △ |   |    |   |   |   |   | | | | |
| WebKit | ○ | ○ | △ |   | ○ |   |  |   | △ | | ○ | | |


### 更新履歴

| Adfバージョン | SDK | SDKバージョン | Framework名 | 変更内容 |
| -- | -- | -- | -- | -- |
| 3.3.0 | AppLovin | v6.10.1 ⇒ v6.11.1 | | |
| 3.2.2 | AdMob | v7.52.0 | | |
| | FAN | v5.5.1 | | |
| | AdColony | v4.1.0 ⇒ v4.1.1 | | |
| | Tapjoy | v12.3.2 ⇒ v12.3.4 | | |
| | UnityAds | v3.2.0 ⇒ v3.4.0 | | |
| | Vungle | v6.4.3 ⇒ v6.4.6 | | |
| | AppLovin | v12.3.2 ⇒ v12.3.4 | AudioToolbox | 追加 |
| | | | MediaPlayer | 削除 |
| 3.2.1 | Pangle(TikTok) | v2.5.1.5 | | |
| 3.2.0.2 | Maio | v1.4.2 ⇒ v1.4.8 | | |
| | Tapjoy | v12.2.0 ⇒ v12.3.2 | | |
| | AppLovin | v5.1.2 ⇒ v6.9.3 | | |
| | AdColony | v3.3.6 ⇒ v4.1.0 | | |
| | Vungle | v6.3.2 ⇒ v6.4.3 | AdSupport | 削除 |
| | | | AudioToolbox | 削除 |
| | | | AVFoundation | 削除 |
| | | | CFNetwork | 削除 |
| | | | CoreGraphics | 削除 |
| | | | CoreMedia | 削除 |
| | | | libsqlite3.0 | 削除 |
| | | | libz | 削除 |
| | | | MediaPlayer | 削除 |
| | | | QuartzCore | 削除 |
| | | | SystemConfiguration | 削除 |
| | | | UIKit | 削除 |
| | | | WebKit | 削除 |
| | Nend | v5.2.0 ⇒ v5.3.0 | | |
| | UnityAds | v2.3.0 ⇒ v3.2.0 | | |
| | Five | v20190121 ⇒ 20190704 | | |
| 3.1.0 | AdColony | v3.3.5 ⇒ v3.3.6 | | |
| | Maio | v1.4.1 ⇒ v1.4.2 | | |
| | Tapjoy | v12.1.0 ⇒ v12.2.0 | | |
| | Vungle | v6.3.1 ⇒ v6.3.2 | | |
| | Five | v20180928 ⇒ v20190121 | AudioToolBox | 追加 |
| | | | CoreAudio | 追加 |
| | | | VideoToolBox | 追加 |
| | Nend | v5.0.2 ⇒ v5.1.0 | | |
| | AfiO | v5.2.5 ⇒ v5.2.8 | | |
| 3.0.0 | AppLovin | v5.0.2 ⇒ v5.1.2 | SafariServices | 追加 |
| | AfiO | v5.2.2 ⇒ v5.2.5 | | LibraryからFrameworkへ変更 |
| | Five | v20180920 ⇒ v20180928 | | |
| | Maio | v1.3.2 ⇒ v1.4.1 | | |
| | Tapjoy | v11.12.1 ⇒ v12.1.0 |  |  |
| | Vungle | v6.2.0 ⇒ v6.3.1 |  |  |
| 2.20.3 | Five | v20180420 ⇒ v20180920 | | |
| 2.20.2 | Nend | v5.0.1 ⇒ v5.0.2 | | |
| 2.20.0 | Adfurikun | v2.19.0 ⇒ v2.20.0 | SafariServices | 追加 |
| | AdColony | v3.3.0 ⇒ v3.3.5 |  |  |
| | AfiO | v5.2.2 | | 新規追加 |
| | AppLovin | v4.8.4 ⇒ v5.0.2 | libz | 追加 |
| | Maio | v1.2.19 ⇒ v1.3.2 | WebKit | 追加 |
| | | | libz | 追加 |
| | Tapjoy | v11.12.1 ⇒ v11.12.2 | | |
| | Nend | v4.0.4 ⇒ v5.0.1 | | |
| | UnityAds | v2.1.0 ⇒ v2.3.0 | | |
| | Vungle | v5.3.2 ⇒ v6.2.0 | | |
| 2.19.0 | AppLovin | v3.4.3 ⇒ v4.8.4 |  |  |
| | Five | v20171222 ⇒ v20180420 |  |  |
| | Maio | v1.2.18 ⇒ v1.2.19 |  |  |
| | Tapjoy | v11.11.0 ⇒ v11.12.1 |  |  |
| 2.18.0 | Nend | v4.0.3 ⇒ v4.0.4 |  |  |
| 2.17.1 | AdColony | v3.1.1 ⇒ v3.3.0 | WatchConnectivity | 追加 |
| | | | MobileCoreServices | 追加 |
| | | | CoreMedia | 追加 |
