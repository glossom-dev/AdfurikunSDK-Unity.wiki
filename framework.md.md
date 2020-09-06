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