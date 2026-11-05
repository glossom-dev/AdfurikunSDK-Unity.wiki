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
4. Unityのメニューバーより、Assets -> External Dependency Manager -> iOS Resolver -> Settings を開き、「Swift Package Manager Enabled」がONになっている事を確認してOKを押して下さい。

## アドフリくん iOS・Android SDK及びアドネットワークSDK 更新方法

> [!NOTE]
> アドフリくん Unity SDK は、内部でアドフリくん iOS/Android SDK を使用しており<br>
> その導入には [External Dependency Manager for Unity(EDM4U)](https://github.com/googlesamples/unity-jar-resolver#external-dependency-manager-for-unity) を利用しています。<br>
> アドフリくん管理画面の[SDKダウンロードページ](https://adfurikun.jp/adfurikun/download)に最新バージョンがまだ反映されていなくても、<br>
> [アドフリくんUnity SDK の GitHubリポジトリ](https://github.com/glossom-dev/AdfurikunSDK-Unity/tags)に新しいバージョン(タグ)が公開されている場合は、<br>
> 以下の手順でアドフリくん iOS/Android SDK およびアドネットワーク SDK を更新できます。

### 更新方法
1. [こちら](https://github.com/glossom-dev/AdfurikunSDK-Unity/tags)の github リポジトリから最新バージョンの zip をダウンロードします。
2. ダウンロードした zip を解凍し、格納されている`AdfurikunDependencies.xml`を、プロジェクト内の既存の`Assets/Editor/AdfurikunDependencies.xml`と入れ替えます。
    - (iOSの場合のみ)Dynamic Framework になっている一部のアドネットワーク対応のため、PostProcess ファイルを更新してください。
- SDK を 3.22.0 より古いバージョンから更新する場合、ダウンロードした zip に格納されている`ExternalDependencyManager`フォルダを、プロジェクト内の既存の`Assets/ExternalDependencyManager`と入れ替えます。
- (Androidの場合のみ) アプリ側でProGuardを使用する場合は、プロジェクト内の`Assets/Plugins/Android/proguard-user.txt`を、[AndroidのProGuardの設定](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/ProGuardの設定)に記載されている最新の内容に更新してください。
- `Assets/Plugins/Android`フォルダから、使用していないファイルを削除・改修してください。
  - `AndroidManifest.xml`からアドフリくん関連「uses-permission」と「activity」定義を削除してください。
  - `Template.gradle`からアドフリくん関連定義を削除してください。
  - `libs`フォルダからアドフリくん関連ファイルを削除してください。

### 補足

#### AdfurikunDependencies.xml の内容について

`AdfurikunDependencies.xml` には、導入するアドフリくんSDK (iOS/Android) および各アドネットワークSDKのバージョンが記載されています。このファイルを修正することで、SDKのバージョンを更新できます。<br>
iOS/Android それぞれの SDK バージョン記載箇所は、以下のようになっています。

##### iOS

iOS関連のSDKはSwift Package Manager経由で導入しています。

```xml
  <remoteSwiftPackage
    url="https://github.com/glossom-dev/Adfurikun-SPM-Core"
    version="x.y.z">
    <swiftPackage name="AdfurikunSDK" />
  </remoteSwiftPackage>
  <remoteSwiftPackage
    url="https://github.com/glossom-dev/Adfurikun-SPM-AppLovin"
    version="x.y.z">
    <swiftPackage name="AdfurikunAppLovin" />
  </remoteSwiftPackage>
  <remoteSwiftPackage
    url="https://github.com/glossom-dev/Adfurikun-SPM-UnityAds"
    version="x.y.z">
    <swiftPackage name="AdfurikunUnityAds" />
  </remoteSwiftPackage>
  <remoteSwiftPackage
    url="https://github.com/glossom-dev/Adfurikun-SPM-Maio"
    version="x.y.z">
    <swiftPackage name="AdfurikunMaio" />
  </remoteSwiftPackage>
  <remoteSwiftPackage
    url="https://github.com/glossom-dev/Adfurikun-SPM-Vungle"
    version="x.y.z">
    <swiftPackage name="AdfurikunVungle" />
  </remoteSwiftPackage>
  <remoteSwiftPackage
    url="https://github.com/glossom-dev/Adfurikun-SPM-Five"
    version="x.y.z">
    <swiftPackage name="AdfurikunFive" />
  </remoteSwiftPackage>
  <remoteSwiftPackage
    url="https://github.com/glossom-dev/Adfurikun-SPM-Pangle"
    version="x.y.z">
    <swiftPackage name="AdfurikunPangle" />
  </remoteSwiftPackage>
  <remoteSwiftPackage
    url="https://github.com/glossom-dev/Adfurikun-SPM-AdMob"
    version="x.y.z">
    <swiftPackage name="AdfurikunAdMob" />
  </remoteSwiftPackage>
  <remoteSwiftPackage
    url="https://github.com/glossom-dev/Adfurikun-SPM-Mintegral"
    version="x.y.z">
    <swiftPackage name="AdfurikunMintegral" />
  </remoteSwiftPackage>
  <remoteSwiftPackage
    url="https://github.com/glossom-dev/Adfurikun-SPM-Fyber"
    version="x.y.z">
    <swiftPackage name="AdfurikunFyber" />
  </remoteSwiftPackage>
  <remoteSwiftPackage
    url="https://github.com/glossom-dev/Adfurikun-SPM-Afio"
    version="x.y.z">
    <swiftPackage name="AdfurikunAfio" />
  </remoteSwiftPackage>
  <remoteSwiftPackage
    url="https://github.com/glossom-dev/Adfurikun-SPM-InMobi"
    version="x.y.z">
    <swiftPackage name="AdfurikunInMobi" />
  </remoteSwiftPackage>
```
`version` の値を修正することで更新ができます。また、導入予定がないアドネットワークに対しては該当ブロックを削除することができます。

SPM経由で導入されるDynamic Frameworkについては、アプリ起動時にCrashが発生しないよう、`AdfurikunMovieRewardPostProcess.cs` でPost Processとして自動でEmbed Framework設定を行うようになっています。利用するアドネットワークに応じて、PostProcessファイル内の開発者設定項目（`useAppLovin` などのフラグ）を `true` / `false` で設定してください。

##### Android

Android 関連の情報は Maven 形式で記載されています。

```
    <!-- Adfurikun -->
    <!-- TODO Native SDKがリリースされた時、AARを削除して、Maven導入ところを復活する必要があり。 -->
    <androidPackage spec="jp.adfully:adfurikunsdk:4.5.0"/>
    <!-- AndroidXライブラリ -->
    <androidPackage spec="androidx.appcompat:appcompat:1.3.1"/>
    <androidPackage spec="androidx.constraintlayout:constraintlayout:2.1.0"/>
    <androidPackage spec="androidx.localbroadcastmanager:localbroadcastmanager:1.1.0"/>
    <androidPackage spec="androidx.profileinstaller:profileinstaller:1.3.1!!"/>     <!-- Five -->
    <!-- GoogleServiceAds -->
    <androidPackage spec="com.google.android.gms:play-services-ads-identifier:18.1.0"/>
    <!-- MultiDex -->
    <androidPackage spec="androidx.multidex:multidex:2.0.1"/>
    <!-- Kotlin -->
    <androidPackage spec="org.jetbrains.kotlin:kotlin-stdlib:2.1.0"/>
    <!-- 各アドネットワーク追記 -->
    <androidPackage spec="com.applovin:applovin-sdk:13.6.4"/>                       <!-- AppLovin -->
    <androidPackage spec="com.unity3d.ads:unity-ads:4.20.0"/>                       <!-- UnityAds-->
    <androidPackage spec="com.amoad:amoad-sdk:5.2.32"/>                             <!-- Afio-->
    <androidPackage spec="com.maio:android-sdk-v2:2.0.9@aar"/>                      <!-- Maio -->
    <androidPackage spec="com.vungle:vungle-ads:7.7.8"/>                            <!-- Vungle -->
    <androidPackage spec="com.linecorp.adsnetwork:fivead:3.1.1"/>                   <!-- Five -->
    <androidPackage spec="com.pangle.global:pag-sdk:8.2.0.4"/>                      <!-- Pangle -->
    <androidPackage spec="com.mbridge.msdk.oversea:mbridge_android_sdk:17.1.81"/>   <!-- Mintegral -->
    <androidPackage spec="com.fyber:marketplace-sdk:8.4.7"/>                        <!-- Fyber -->
    <androidPackage spec="com.inmobi.monetization:inmobi-ads-kotlin:11.4.1"/>       <!-- InMobi -->
    <androidPackage spec="com.google.android.gms:play-services-ads:25.4.0"/>        <!-- AdMob -->
```

Postfix のバージョン情報を修正することで更新が可能です。<br>
また、導入予定がないアドネットワークや、利用中の Unity Editor バージョンに対応していないアドネットワークは、コメントアウトすることで除外できます。

#### アドフリくん iOS, Android SDKの更新履歴
iOS/Android SDKの更新履歴は以下から確認できます。
- [iOS SDKの更新履歴](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/更新履歴)
- [Android SDKの更新履歴](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/更新履歴)
