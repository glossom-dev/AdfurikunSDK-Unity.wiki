# その他 (iOS)

## AdMob ネイティブ広告ロード時クラッシュする場合

Xcodeプロジェクトの TARGETS「Unity-iPhone」→「Build Phases」→「Copy Bundle Resources」にXcodeプロジェクト内の「Pods/AdfurikunSDK-iOS/adnetworks/AdMob/MovieNativeAdView6019.xib」 ファイルを追加して下さい。

![Localization](images/setting/ios_admob_native.png)

## bit codeについてのビルドエラーについて
以下のようなbit codeについてのビルドエラーが出力される場合は、XcodeのTARGETSから、「Unity-iPhone」と「UnityFramework」のBuild Settings内の「Enable Bitcode」をNOに設定して下さい。

```
〜 does not contain bitcode. You must rebuild it with bitcode enabled (Xcode setting ENABLE_BITCODE),
obtain an updated library from the vendor, or disable bitcode for this target. file ~
```

## iOS 11対応

### <a id="ios11-localizations"></a>iOS 11端末に国内向けアドネットワークの広告が配信されない事象について

#### 発生条件

下記条件を両方満たした場合に、海外配信に対応していないアドネットワークの広告が配信されない場合があります。

- ユーザー端末の言語設定に、日本語以外の言語が設定されている（1.日本語、2.英語といった場合含む）
- App Storeのローカライズ言語に日本語が含まれていない。（Localizations設定で「Japanese (ja)」が追加されていない）

#### 対応方法

アプリのLocalizations設定で「Japanese (ja)」を追加してください。

![Localization](images/setting/1-5-2.png)

もし日本のユーザーを想定したアプリに於いて、iOS11で広告が表示されない事象が発生した場合は、
App Storeに登録されているアプリの言語が「英語」のみになっていないかご確認ください。

## 実行時の詳細なログを出力する方法

お手数ですが、アドフリくん内部のファイルを修正頂く必要があります。

### 修正するファイル

利用される広告種類に応じて修正するファイルが異なります。以下をご参考下さい。

|広告種類|修正するファイル|
| :-: | :-: |
|動画リワード| Assets/Plugin/iOS/ADFCPPMovieReward.mm |
|インタースティシャル| Assets/Plugin/iOS/ADFCPPInterstitial.mm |
|ネイティブ| Assets/Plugin/iOS/ADFCPPNativeAd.mm |
|レクタングル| Assets/Plugin/iOS/ADFCPPRectagnle.mm |
|モバイルバナー| Assets/Plugin/iOS/ADFCPPBanner.mm |
|アプリ起動時広告| Assets/Plugin/iOS/ADFCPPAppOpenAd.mm |

### 修正方法

- `#import <ADFMovieReward/ADFLogger.h>`を追加します。
- `initializeWithAppID(const char* appID, const char* pluginVersion, const char* unityVersion)`関数内に`[ADFLogger setLogLevel:ADFLogLevelVerbose];`を追記します。

### 修正例

動画リワードで詳細なログを出力したい場合、「Assets/Plugin/iOS/ADFCPPMovieReward.mm」ファイルを以下のように修正します。

``` c++
/* アドフリくんLog機能を使えるように追記 */
#import <ADFMovieReward/ADFLogger.h>　★ こちらを追記

．．．

void ADFCPPMovieReward::initializeWithAppID(const char* appID, const char* pluginVersion, const char* unityVersion) {
    if (appID) {

        /* LogLevelをVerboseに設定するように追記 */
        [ADFLogger setLogLevel:ADFLogLevelVerbose];

        NSString* nsid = NSSTR(appID);
        if (nsid != nil) {
            if (pluginVersion && unityVersion) {
                NSString* plugin_version = NSSTR(pluginVersion);
                NSString* engine_version = NSSTR(unityVersion);
                NSDictionary *option = @{
                                         @"plugin": @{
                                                 @"type": @"unity",
                                                 @"version": plugin_version
                                                 },
                                         @"engine": @{
                                                 @"type": @"unity",
                                                 @"version": engine_version
                                                 }
                                         };
                [ADFmyMovieReward initializeWithAppID:nsid option:option];
            } else {
                [ADFmyMovieReward initializeWithAppID:nsid];
            }
        }
    }
```

## Unityビルド時の詳細なログを出力する方法

Unityのメニューバーより、Assets -> External Dependency Manager -> iOS Resolver -> Settingsを開き、Verbose Loggingチェックを入れます。

![Localization](images/setting/verbose_logging_ios.png)

UnityでiOS向きにビルドをすると、Consoleにログが出力されます。

![Localization](images/setting/console_log.png)
