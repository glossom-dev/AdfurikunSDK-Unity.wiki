# Framework情報

### <a id="adnetwork-ad-type"></a>アドネットワークバージョン情報とサポートする広告種類

| Code | SDK | Version | 動画リワード | インタースティシャル | ネイティブ | 動画ネイティブFlex |バナー|
| :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: |
| Adf | Adfurikun | 3.6.0 | ○ | ○ | ○ | ○ | ○ |
| Adc | AdColony | 4.3.1 | ○ | ○ | | | |
| Alv | AppLovin | 6.13.5 | ○ | ○ | ○ | | ○ |
| Fve | Five | 20200909 | ○ | ○ | ○ | | |
| Mai | Maio | 1.5.5 | ○ | ○ | | | |
| Nnd | Nend | 7.0.0 | ○ | ○ | ○ | | |
| Pan | Pangle | 3.2.5.2 | ○ | ○ | | | |
| Tpj | Tapjoy | 12.7.0 | ○ | ○ | | | |
| Unt | UnityAds | 3.4.8 | ○ | ○ | | | ○ |
| Vng | Vungle | 6.7.1 | ○ | ○ | | ○ | |
| Amb | AdMob | 7.64.0 | ○ | ○ | | | ○ |
| Fan | Facebook | 5.9.0 | ○ | ○ | ○ | | ○ |

### <a id="adnetwork-framework"></a>導入するSDKごとの設定するFramework情報

* ○：Required
* △：Optional

| | Adf | Alv | Adc | Unt | Mai | Tpj | Vng | Fve | Nnd | Pan
| -- | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: |
| Accelerate | | | | | | |  | | | ○ |
| AdSupport | ○ | ○ | ○ |   ○ | ○ | ○ |  | ○ | ○ | ○ |
| AudioToolbox |   | ○ | ○ |   |   |   |  | ○ |   | |
| AVFoundation | ○ | ○ | ○ | ○ | ○ |   |  | ○ | ○ | ○ |
| AVKit |  |  |  |  |  |   |  |  | ○ |  |
| CFNetwork |   |   |   | ○ |   | ○ |  |  |   | |
| CoreData |   |   |   |   |   | ○ |   |   |   | |
| CoreFoundation |   |   |   | ○ |   |   | △  |   |   | |
| CoreGraphics | ○ | ○ |   |   |   | ○ |  |   |  | |
| CoreLocation |   |   |   |   |   | △ |   |   | ○ | ○ |
| CoreMedia | ○ | ○ | ○ | ○ | ○ |   |  | ○ | ○ | ○ |
| CoreMotion |   |   |   |   |   | ○ |   |  | ○ | ○ |
| CoreTelephony | ○ | ○ | ○ | ○ |   | △ |  | ○ | ○ | ○ |
| EventKit |   |   | △ |   |   | ○ |   |  |   | |
| EventKitUI |   |   |   |   |   | ○ |   |   |   | |
| Foundation |   |   |   |   |   | ○ | △  |   |   | |
| ImageIO |   |   |   |   |   | ○ |   |  | ○ | |
| JavaScriptCore |   |   | ○ |   |   |   |   |   |   | |
| libbz2 |   |   |   |   |   | |   |   |   | ○ |
| libc++ |   |   |   |   |   | ○ |   |   |   | ○ |
| libresolv.9 |   |   |   |   |   | |   |   |   | ○ |
| libsqlite3 |   |   |   |   |   | |  |   |   | ○ |
| libsqlite3.0 |   |   |   |   |   | ○ |  |   |   | |
| libxml2 |   |   |   |   |   |  |  |   | ○  | ○ |
| libz |   | ○ | ○ |   | ○ | ○ |  |   |   | ○ |
| libz.1.2.5.dylib |   |   | ○ |   |   |   |   |   |   | |
| Mapkit |   |   |   |   |   | ○ |   |   |   | |
| MediaPlayer | ○ |  |   |   |   | ○ |  |   |   | ○ |
| MessageUI |   |   | ○ |   |   | ○ |   |   |   | |
| MobileCoreServices |   |   | ○ |   | ○ | ○ |   |   |   | ○ |
| PassKit |   |   |   |   |   | △ |   |   |   | |
| QuartzCore |   |   |   |   |   | ○ |  |   |   | |
| SafariServices | ○ | ○ |   |   |   | |   |   | | |
| Security |   |   |   |   |   | ○ |   |   | ○ | |
| Social |   |   | △ |   |   | △ |   |   |   | |
| StoreKit | ○ | ○ | △ | ○ |   | △ | △ |   | ○  | ○ |
| SystemConfiguration | ○ | ○ | ○ | ○ | ○ | ○ |  | ○ | ○ | ○ |
| Twitter |   |   |   |   |   | ○ |   |    |   | |
| UIKit | ○ | ○ |   |   |   | ○ |  |    |   | |
| WatchConnectivity |   |   | △ |   |    |   |   |   |   | |
| WebKit | ○ | ○ | △ |   | ○ |   |  |   | ○ | | |
