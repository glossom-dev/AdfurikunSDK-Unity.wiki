## アドフリくん Unity SDK の更新方法

> [!NOTE]
> アドフリくん管理画面の[SDKダウンロードページ](https://adfurikun.jp/adfurikun/download)に<br>
> 新しい Unity SDKバージョンが公開されている場合、以下の手順に従って更新して下さい。

### <a id="sdk-update-android"></a> SDK更新 (Android)

1. 対象プロジェクトの`Assets/Plugins/Android`にある`AndroidManifest.xml`のバックアップをとる。
   - 「2.」の`adfurikunPlugins.unitypackage`実行時に、`AndroidManifest.xml`が上書きされるため。 
   - 各アドネットワークのSDKは、更新前に削除して下さい
2. アドフリくん管理画面の[ダウンロードページ](https://adfurikun.jp/adfurikun/download)から`adfurikunSDK_Unity_moviereward_{バージョン番号}.zip`をダウンロードしてください。
3. ダウンロードした zip に同梱されている`adfurikunPlugins.unitypackage`を実行し、プロジェクトに SDK をインポートします。
4. 対象プロジェクトの`Assets/Plugins/Android`ディレクトリで、古いバージョンの`adfurikunMovieRewardSDKvx.x.aar`/`adfurikunMovieRewardSDKvx.x.aar.meta`を削除します。
5. バックアップした`AndroidManifest.xml`から、開発者様が追記した箇所を、新しい`AndroidManifest.xml`に補完してください。

 ### <a id="sdk-update-ios"></a> SDKの更新 (iOS)

1. Unityプロジェクト内の`Assets/Plugins/iOS`ディレクトリ内のアドフリくん関連のファイルを全て削除します。
2. アドフリくん管理画面の[ダウンロードページ](https://adfurikun.jp/adfurikun/download)から`adfurikunSDK_Unity_moviereward_{バージョン番号}.zip`をダウンロードしてください。
3. ダウンロードした zip に同梱されている`adfurikunPlugins.unitypackage`を実行し、プロジェクトに SDK をインポートします。
4. Unityのメニューバーより、Assets -> External Dependency Manager -> iOS Resolver -> Settings を開き、以下項目のチェックを外してOKを押して下さい。
   - 「Add use_frameworks! to Podfile」 チェックする
   - 「Link frameworks statically」 チェックする
   - 「Always add the main target to Podfile」 チェックを外す

 ![Sdk Setting](images/setting/1-1-1.png)

## アドフリくん iOS・Android SDK及びアドネットワークSDK 更新方法

> [!NOTE]
> アドフリくん Unity SDK は、内部でアドフリくん iOS/Android SDK を使用しており<br>
> その導入には [External Dependency Manager for Unity(EDM4U)](https://github.com/googlesamples/unity-jar-resolver#external-dependency-manager-for-unity) を利用しています。<br>
> アドフリくん管理画面の[SDKダウンロードページ](https://adfurikun.jp/adfurikun/download)に最新バージョンがまだ反映されていなくても、<br>
> [Adfurikun Unity SDK の GitHubリポジトリ](https://github.com/glossom-dev/AdfurikunSDK-Unity/tags)に新しいバージョン(タグ)が公開されている場合は、<br>
> 以下の手順でアドフリくん iOS/Android SDK およびアドネットワーク SDK を更新できます。

### 更新方法
1. [こちら](https://github.com/glossom-dev/AdfurikunSDK-Unity/tags)の github リポジトリから最新バージョンの zip をダウンロードします。
2. ダウンロードした zip を解凍し、格納されている`AdfurikunDependencies.xml`を、プロジェクト内の既存の`Assets/Editor/AdfurikunDependencies.xml`と入れ替えます。
    - (iOSの場合のみ)Dynamic Framework になっている一部のアドネットワーク対応のため、PostProcess ファイルを更新してください。
- SDK を 3.22.0 より古いバージョンから更新する場合、ダウンロードした zip に格納されている`ExternalDependencyManager`フォルダを、プロジェクト内の既存の`Assets/ExternalDependencyManager`と入れ替えます。
- アプリ側でProGuardを使用する場合、以下のリンクからProGuard内容の「動画リワード ProGuard設定」部分を上書きしてください。
  - [ProGuard内容のLink](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/アドフリくんSDKの導入#5-proguardの設定)
- `Assets/Plugins/Android`フォルダから、使用していないファイルを削除・改修してください。
  - `AndroidManifest.xml`からアドフリくん関連「uses-permission」と「activity」定義を削除してください。
  - `Template.gradle`からアドフリくん関連定義を削除してください。
  - `libs`フォルダからアドフリくん関連ファイルを削除してください。

### 補足

#### AdfurikunDependencies.xml の内容について

`AdfurikunDependencies.xml` には、導入するアドフリくんSDK (iOS/Android) および各アドネットワークSDKのバージョンが記載されています。このファイルを修正することで、SDKのバージョンを更新できます。<br>
iOS/Android それぞれの SDK バージョン記載箇所は、以下のようになっています。

##### iOS

iOS関連のSDKはCocoaPods経由で導入しています。

```
    <iosPod name="AdfurikunSDK-iOS/AppLovin" minTargetSdk="11.0" version="3.18.0.1"/>
    <iosPod name="AdfurikunSDK-iOS/UnityAds" minTargetSdk="11.0" version="3.18.0.1"/>
    <iosPod name="AdfurikunSDK-iOS/AdColony" minTargetSdk="11.0" version="3.18.0.1"/>
    <iosPod name="AdfurikunSDK-iOS/Maio" minTargetSdk="11.0" version="3.18.0.1"/>
    <iosPod name="AdfurikunSDK-iOS/Tapjoy" minTargetSdk="11.0" version="3.18.0.1"/>
    <iosPod name="AdfurikunSDK-iOS/Vungle" minTargetSdk="11.0" version="3.18.0.1"/>
    <iosPod name="AdfurikunSDK-iOS/Five" minTargetSdk="11.0" version="3.18.0.1"/>
    <iosPod name="AdfurikunSDK-iOS/NendAd" minTargetSdk="11.0" version="3.18.0.1"/>
    <iosPod name="AdfurikunSDK-iOS/Pangle" minTargetSdk="11.0" version="3.18.0.1"/>
    <iosPod name="AdfurikunSDK-iOS/AdMob" minTargetSdk="11.0" version="3.18.0.1"/>
    <iosPod name="AdfurikunSDK-iOS/ironSource" minTargetSdk="11.0" version="3.18.0.1"/>
    <iosPod name="AdfurikunSDK-iOS/Mintegral" minTargetSdk="11.0" version="3.18.0.1"/>
    <iosPod name="AdfurikunSDK-iOS/Zucks" minTargetSdk="11.0" version="3.18.0.1"/>
```
version Propertyを修正することで更新ができます。また、導入予定がないアドネットワークに対しては削除することができます。

一部Dynamic Frameworkの場合、このまま導入するとアプリケーション起動時にCrashする恐れがあります。そのためXcode Project設定でEmbed Frameworkとして指定する必要があります。AdfurikunMovieRewardPostProcess.cs ではPost Processとして自動でEmbed Framework設定を行うようになっています。

```
// AppLovinを導入する場合にはこちらのコードをPostProcessに追加する
if (useAppLovin) {
	string framework = "AppLovinSDK";
	string sdkVersion = "12.4.1"; // 導入予定のAppLovin SDK Versionを設定する
	string frameworkDir = "AppLovinSDK/applovin-ios-sdk-" + sdkVersion; 
	AddEmbeddedFramework(project, mainTargetGuid, framework, frameworkDir);
}
// maioを導入する場合にはこちらのコードをPostProcessに追加する
if (useMaio) {
	string framework = "Maio";
	string frameworkDir = "MaioSDK-v2";
	AddEmbeddedFramework(project, mainTargetGuid, framework, frameworkDir);
}
```

##### Android

Android 関連の情報は Maven 形式で記載されています。

```
    <!-- Adfurikun -->
    <!-- TODO Native SDKがリリースされた時、AARを削除して、Maven導入ところを復活する必要があり。 -->
    <androidPackage spec="jp.adfully:adfurikunsdk:4.2.0"/>
    <!-- AndroidXライブラリ -->
    <androidPackage spec="androidx.appcompat:appcompat:1.3.1"/>
    <androidPackage spec="androidx.constraintlayout:constraintlayout:2.1.0"/>
    <androidPackage spec="androidx.localbroadcastmanager:localbroadcastmanager:1.1.0"/>
    <androidPackage spec="androidx.preference:preference:1.1.1"/>
    <!-- GoogleServiceAds -->
    <androidPackage spec="com.google.android.gms:play-services-ads:21.3.0"/>
    <!-- MultiDex -->
    <androidPackage spec="androidx.multidex:multidex:2.0.1"/>
    <!-- Kotlin -->
    <androidPackage spec="org.jetbrains.kotlin:kotlin-stdlib:1.8.0"/>
    <!-- 各アドネットワーク追記 -->
    <androidPackage spec="com.applovin:applovin-sdk:13.2.0"/>                     <!-- AppLovin -->
    <androidPackage spec="com.unity3d.ads:unity-ads:4.16.1"/>                     <!-- UnityAds-->
    <androidPackage spec="com.amoad:amoad-sdk:5.2.30"/>                           <!-- Afio -->
    <!-- Maio(Unity Platformバージョン「2022.1.0 ~ 2022.3.37, 2023.10以上, 6000.1.0以上」で利用可能) -->
    <!-- <androidPackage spec="com.maio:android-sdk-v2:2.0.4@aar"/> -->
    <androidPackage spec="com.vungle:vungle-ads:7.5.0"/>                          <!-- Vungle -->
    <androidPackage spec="com.linecorp.adsnetwork:fivead:2.8.20240827"/>      <!-- Five(Unity環境では20221226を利用)-->
    <androidPackage spec="com.pangle.global:pag-sdk:7.1.0.8"/>                    <!-- Pangle -->
    <androidPackage spec="com.unity3d.ads-mediation:mediation-sdk:8.10.0"/>       <!-- IronSource -->
    <androidPackage spec="com.mbridge.msdk.oversea:mbridge_android_sdk:16.9.71"/> <!-- Mintegral -->
    <!-- Fyber(Unity Platformバージョン「2021.3.42、2022.2.10、2023.1.17」以上で導入可能)-->
    <androidPackage spec="com.fyber:marketplace-sdk:8.3.7"/>
    <!-- Inmobi(Unity Platformバージョン「2020.3.20以上、2021.2.1 ~ 2021.2.19、2022.1.0 ~ 2022.3.37, 2023.10以上, 6000.1.0以上」で利用可能) -->
    <androidPackage spec="com.inmobi.monetization:inmobi-ads-kotlin:10.8.3"/>
  </androidPackages>
```
Postfix のバージョン情報を修正することで更新が可能です。<br>
また、導入予定がないアドネットワークや、利用中の Unity Editor バージョンに対応していないアドネットワークは、コメントアウトすることで除外できます。

#### アドフリくん iOS, Android SDKの更新履歴
iOS/Android SDKの更新履歴は以下から確認出来ます。
- [iOS SDKの更新履歴](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/更新履歴)
- [Android SDKの更新履歴](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/更新履歴)
