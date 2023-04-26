## iOS, Android SDK及びアドネットワークSDK 更新方法

Adfurikun Unity Plugin SDK 3.16.0からはMaven及びCocoaPods経由でSDK導入が可能になりました。そのためSDKの更新も導入予定のバージョン情報を指定することで更新ができます。

バージョン情報は **Assets/Editor/AdfurikunDependencies.xml** に記載されています。

### 更新方法
以下から導入するバージョンのAdfurikunDependencies.xmlの内容を、既存のAdfurikunDependencies.xmlと置き換える事で更新出来ます。<br>
https://github.com/glossom-dev/AdfurikunSDK-Unity/tags

### AdfurikunDependencies.xmlの内容について

#### Android

Android関連の情報はMaven形式で書かれています。

```
    <!-- 各アドネットワーク追記 -->
    <androidPackage spec="com.adcolony:sdk:4.8.0"/>                             <!-- AdColony -->
    <androidPackage spec="com.applovin:applovin-sdk:11.4.4"/>                   <!-- AppLovin -->
    <androidPackage spec="com.unity3d.ads:unity-ads:4.3.0"/>                    <!-- UnityAds -->
    <androidPackage spec="com.amoad:amoad-sdk:5.2.18"/>                         <!-- Afio -->
    <androidPackage spec="com.maio:android-sdk:1.1.16@aar"/>                    <!-- Maio -->
    <androidPackage spec="com.tapjoy:tapjoy-android-sdk:12.10.0@aar"/>          <!-- Tapjoy -->
    <androidPackage spec="com.vungle:publisher-sdk-android:6.12.0"/>            <!-- Vungle -->
    <androidPackage spec="net.nend.android:nend-sdk:8.2.0"/>                    <!-- Nend -->
    <androidPackage spec="com.linecorp.adsnetwork:fivead:2.4.20220617@aar"/>    <!-- Five -->
    <androidPackage spec="com.pangle.global:ads-sdk:4.3.0.8"/>                  <!-- Pangle -->
    <androidPackage spec="com.ironsource.sdk:mediationsdk:7.2.4"/>              <!-- IronSource -->
```
Postfixのバージョン情報を修正することで更新ができます。また、導入予定がないアドネットワークについては削除することで除外処理ができます。    

#### iOS

iOS関連のSDKはCocoaPods経由で導入しています。

```
    <iosPod name="AdfurikunSDK-iOS/AppLovin" minTargetSdk="10.0" version="3.15.0"/>
    <iosPod name="AdfurikunSDK-iOS/UnityAds" minTargetSdk="10.0" version="3.15.0"/>
    <iosPod name="AdfurikunSDK-iOS/AdColony" minTargetSdk="10.0" version="3.15.0"/>
    <iosPod name="AdfurikunSDK-iOS/Maio" minTargetSdk="10.0" version="3.15.0"/>
    <iosPod name="AdfurikunSDK-iOS/Tapjoy" minTargetSdk="10.0" version="3.15.0"/>
    <iosPod name="AdfurikunSDK-iOS/Vungle" minTargetSdk="10.0" version="3.15.0"/>
    <iosPod name="AdfurikunSDK-iOS/Five" minTargetSdk="10.0" version="3.15.0"/>
    <iosPod name="AdfurikunSDK-iOS/NendAd" minTargetSdk="10.0" version="3.15.0"/>
    <iosPod name="AdfurikunSDK-iOS/FAN" minTargetSdk="10.0" version="3.15.0"/>
    <iosPod name="AdfurikunSDK-iOS/Pangle" minTargetSdk="10.0" version="3.15.0"/>
    <iosPod name="AdfurikunSDK-iOS/AdMob" minTargetSdk="10.0" version="3.15.0"/>
    <iosPod name="AdfurikunSDK-iOS/IronSource" minTargetSdk="10.0" version="3.15.0"/>
```
version Propertyを修正することで更新ができます。また、androidと同様で導入予定がないアドネットワークに対しては削除することができます。



## Adfurikun Unity SDKの更新方法
### <a id="sdk-update-android"></a> SDK アップデート (Android)

 1, 予め、対象プロジェクト  Assets/Plugins/Android にある**AndroidManifest.xml**バックアップを取っておきます。 (各アドネットワークのSDKは、更新前に削除して下さい )  
 <span style="color:red;">注意: AndroidManifest.xml unitypackage 読み込み時に上書きされます</span>  

 2, アドフリくん管理画面でダウンロードした**adfurikunSDK_Unity_moviereward.zip**に同梱されている**adfurikunPlugins.unitypackage**を実行します。

 <span style="color:red;">注意: アドフリくんをAndroidで動作させるために必須のライブラリをインポートし忘れないようにご注意ください</span><br>
 <a href="対応バージョン・要件">対応バージョン・要件</a>

 3, 対象プロジェクトの  Assets/Plugins/Android ディレクトリで、古いversionの  adfurikunMovieRewardSDKvx.x.aar / adfurikunMovieRewardSDKvx.x.aar.meta を削除します。

 4, バックアップしたAndroidManifest.xmlから、開発者様側が追記した箇所を、新しい方  AndroidManifest.xml に補完してください。

 ### <a id="sdk-update-ios"></a> SDK アップデート (iOS)

 1, Unityプロジェクト内の**Assets/Plugins/iOS**ディレクトリ内のアドフリくん関連のファイルを全て削除します。

 2, アドフリくん管理画面で**adfurikunSDK_Unity_moviereward.zip**をダウンロードし、フォルダ内の**adfurikunPlugins.unitypackage**をダブルクリックしてUnityプロジェクトにimportします。

 3, Unityのメニューバーより、Assets -> External Dependency Manager -> iOS Resolver -> Settings を開き、以下項目のチェックを外してOKを押して下さい。
 - 「Add use_frameworks! to Podfile」 チェックを外す
 - 「Always add the main target to Podfile」 チェックを外す

 ![Sdk Setting](images/setting/1-1-1.png)
