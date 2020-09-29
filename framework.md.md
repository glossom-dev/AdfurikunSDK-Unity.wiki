# Framework情報

### <a id="adnetwork-ad-type"></a>アドネットワークバージョン情報とサポートする広告種類

| Code | SDK | Version | 動画リワード | インタースティシャル | ネイティブ | 動画ネイティブFlex |バナー|
| :--: | :--: | :--: | :--: | :--: | :--: | :--: |
| Adf | Adfurikun | 3.4.1 | ○ | ○ | ○ | ○ | ○ |
| Adc | AdColony | 4.1.4 | ○ | ○ | | | |
| Afi | AfiO | 5.2.8 | ○ | ○ | | | |
| Alv | AppLovin | 6.12.3 | ○ | ○ | ○ | | ○ |
| Fve | Five | 20200331 | ○ | ○ | ○ | | |
| Mai | Maio | 1.4.8 | ○ | ○ | | | |
| Nnd | Nend | 5.4.1 | ○ | ○ | ○ | | |
| Pan | Pangle | 2.9.0.7 | ○ | ○ | | | |
| Tpj | Tapjoy | 12.4.2 | ○ | ○ | | | |
| Unt | UnityAds | 3.4.2 | ○ | ○ | | | ○ |
| Vng | Vungle | 6.5.3 | ○ | ○ | | ○ | |
| Amb | AdMob | 7.58.0 | ○ | ○ | | | ○ |
| Fan | Facebook | 5.5.1 | ○ | ○ | ○ | | ○ |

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