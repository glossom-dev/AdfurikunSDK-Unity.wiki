# Unity環境下のAdMobメディエーション及びアドネットワーク（アドフリくん含む）導入方法

Unity環境ではExternal Dependency Manager For Unityを利用してアドフリくんSDKとAdMob Pluginを導入しています。

[アドフリくんSDKを導入する手順](https://github.com/glossom-dev/AdfurikunSDK-Unity/wiki/SDKの更新)

[iOSの導入手順](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/AdMobMCMでのアドネットワーク導入手順)

[Androidの導入手順](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/AdMobMCMでのアドネットワーク導入手順)

## iOSで導入するアドネットワークの構成

iOSでは、アドネットワークを以下のように導入してください。（Androidは特に指定はありません）

| 導入先 | 導入するアドネットワーク |
| --- | --- |
| アドフリくん配下 | Maio、AfiO(AMoAd)のみ |
| AdMob配下 | AppLovin、FIVE（LINE）、Fyber、InMobi、Mintegral、Pangle、UnityAds、Vungle（Lift Off） |

> [!WARNING]
> **iOSではAdMob配下にMaioのMediation Adapterは導入しないでください。**<br>
> Maioはアドフリくん配下で導入するため、AdMob配下にも導入するとMaio SDKが重複します。<br>
> なお、AfiO(AMoAd)はAdMobのMediation Adapterが提供されていないため、アドフリくん配下でのみ導入します。

## 導入手順

Unity環境下でアドフリくんSDK、AdMob及び導入するアドネットワークSDKを導入する手順は下記になります。詳細内容は上記のマニュアルページを参考にしてください。

iOSは、アドフリくんSDKのバージョンによって導入方法が異なります。アドフリくんSDK 4.5.0以上ではSwift Package Manager(SPM)、4.4.0以下ではCocoaPodsで導入します。<br>
Androidは、バージョンによる導入方法の違いはありません。

### 共通

1. [こちら](https://github.com/glossom-dev/AdfurikunSDK-Unity/tags)の github リポジトリから導入するバージョンの zip をダウンロードします。 
2. ダウンロードした zip を解凍し、格納されている`AdfurikunDependencies.xml`を、プロジェクト内に作成した`Assets/Adfurikun/Editor`フォルダに保存します。

以降は、OSとアドフリくんSDKのバージョンに合わせて、該当する手順を行ってください。

### Android

1. `AdfurikunDependencies.xml`の **androidPackages** Sectionに定義されているアドネットワークおよびアドフリくんSDKが導入されます。導入しないアドネットワークなど、必要の無い内容については削除してください。
2. UnityのPackage導入環境に合わせて、AdMob SDK及びAdMobの配下で配信するアドネットワークのMediation Adapterを導入します。OpenUPMでもExternal Dependency Managerでも、アドフリくんがサポートするアドネットワークのバージョンさえ一致すれば正常動作しますので、バージョン情報を確認した上で導入をしてください。下記の内容はExternal Dependency Managerを使う場合のXMLの例です。

```xml
  <androidPackages>
    <androidPackage spec="com.google.ads.mediation:applovin:13.5.1.0"/>     // AppLovin
    <androidPackage spec="com.google.ads.mediation:unity:4.16.5.0"/>        // UnityAds
    <androidPackage spec="com.google.ads.mediation:maio:2.0.8.0"/>          // Maio
    <androidPackage spec="com.google.ads.mediation:vungle:7.6.3.1"/>        // Vungle
    <androidPackage spec="com.google.ads.mediation:line:2.9.20251028.0"/>   // Five
    <androidPackage spec="com.google.ads.mediation:pangle:7.8.0.8.0"/>      // Pangle
    <androidPackage spec="com.google.ads.mediation:mintegral:17.0.61.1"/>   // Mintegral
    <androidPackage spec="com.google.ads.mediation:fyber:8.4.2.1"/>         // Fyber
    <androidPackage spec="com.google.ads.mediation:inmobi:11.1.0.1"/>       // InMobi
  </androidPackages>
```

3. アプリ側でProGuardを使用する場合は、ProGuardの設定を行います。
   - [AndroidのProGuardの設定](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/ProGuardの設定)に記載されている「ProGuard内容」を、プロジェクト内の`Assets/Plugins/Android/proguard-user.txt`に設定してください。

### iOS（アドフリくんSDK 4.5.0以上）

アドフリくんSDK 4.5.0以上では、`AdfurikunDependencies.xml`に **remoteSwiftPackage** として定義されているアドフリくんSDKおよびアドネットワークが、Swift Package Manager(SPM)経由で導入されます。

1. `AdfurikunDependencies.xml`の **remoteSwiftPackage** のうち、アドフリくんSDK本体（`Adfurikun-SPM-Core`）と、アドフリくん配下のアドネットワークであるMaio（`Adfurikun-SPM-Maio`）、AfiO（`Adfurikun-SPM-Afio`）のみを残し、それ以外（`Adfurikun-SPM-AdMob` を含む）は削除してください。

```xml
  <remoteSwiftPackage
    url="https://github.com/glossom-dev/Adfurikun-SPM-Core"
    version="x.y.z">
    <swiftPackage name="AdfurikunSDK" />
  </remoteSwiftPackage>
  <!-- Afio-->
  <remoteSwiftPackage
    url="https://github.com/glossom-dev/Adfurikun-SPM-Afio"
    version="x.y.z">
    <swiftPackage name="AdfurikunAfio" />
  </remoteSwiftPackage>
  <!-- Maio -->
  <remoteSwiftPackage
    url="https://github.com/glossom-dev/Adfurikun-SPM-Maio"
    version="x.y.z">
    <swiftPackage name="AdfurikunMaio" />
  </remoteSwiftPackage>
```

> [!WARNING]
> `Adfurikun-SPM-AdMob`はアドフリくん配下でAdMobを配信するためのPackageです。AdMobメディエーションでは使用しないため、`Adfurikun-SPM-AdMob-Mediation`と間違えないようにしてください。

> [!NOTE]
> MaioとAfiOはDynamic Framework形式のため、Embed Frameworkとして指定する必要がありますが、`AdfurikunMovieRewardPostProcess.cs` のPost Processで自動的に設定されるため、特に作業は必要ありません。<br>
> アプリ起動時にクラッシュが発生する場合は、`AdfurikunMovieRewardPostProcess.cs` 内の `useMaio`、`useAfio` が `true` になっているか確認してください。PostProcessファイルは[こちら](https://github.com/glossom-dev/AdfurikunSDK-Unity/blob/master/AdfurikunMovieRewardPostProcess.cs)からも確認できます。

2. `AdfurikunDependencies.xml`は、デフォルトでアドフリくんのiOS AdMob Mediation Adapterが導入されないようにコメントアウトされています。**必ずコメントアウトを解除**してください。

```xml
  <!-- AdMobMediation -->
  <remoteSwiftPackage
    url="https://github.com/glossom-dev/Adfurikun-SPM-AdMob-Mediation"
    version="x.y.z">
    <swiftPackage name="AdfurikunAdMobMediation" />
  </remoteSwiftPackage>
```

3. AdMob SDK及びAdMobの配下で配信するアドネットワークのMediation Adapterを、`AdfurikunDependencies.xml`に **remoteSwiftPackage** として追記します。詳細内容はAdMobのマニュアルを参照してください。<br>
[AdMob: Choose Ad networks to set up mediation](https://developers.google.com/admob/ios/choose-networks)

以下はAppLovinのMediation Adapterを追記する場合の記載例です。

```xml
  <!-- AppLovin -->
  <remoteSwiftPackage
    url="https://github.com/googleads/googleads-mobile-ios-mediation-applovin"
    version="x.y.z">
    <swiftPackage name="AppLovinAdapterTarget" />
  </remoteSwiftPackage>
```

AdMob SDKのPackageは必須です。AdMob配下で配信するアドネットワークは、下表から導入するものを参照し、上記の例と同様に追記してください。<br>
`version` には、各リポジトリURLから導入可能なバージョンを確認し、導入したいバージョンを指定してください。<br>
下表のアドネットワークは一例のため、ここに記載のないアドネットワークを導入する場合は、上記のAdMobのマニュアルから該当するPackageを確認して追記してください。

| アドネットワーク | リポジトリURL |
|:---|:---|
| AdMob | https://github.com/googleads/swift-package-manager-google-mobile-ads |
| AppLovin | https://github.com/googleads/googleads-mobile-ios-mediation-applovin |
| Five | https://github.com/googleads/googleads-mobile-ios-mediation-line |
| Fyber | https://github.com/googleads/googleads-mobile-ios-mediation-dtexchange |
| InMobi | https://github.com/googleads/googleads-mobile-ios-mediation-inmobi |
| Pangle | https://github.com/googleads/googleads-mobile-ios-mediation-pangle |
| UnityAds | https://github.com/googleads/googleads-mobile-ios-mediation-unity |

> [!WARNING]
> MaioのMediation Adapter（`googleads-mobile-ios-mediation-maio`）は追記しないでください。Maioはアドフリくん配下で導入します。

4. Unityのメニューバーより、Assets -> External Dependency Manager -> iOS Resolver -> Settings を開き、「Swift Package Manager Enabled」がONになっている事を確認してOKを押して下さい。

### iOS（アドフリくんSDK 4.4.0以下）

アドフリくんSDK 4.4.0以下では、`AdfurikunDependencies.xml`の **iosPods** Sectionに定義されているアドフリくんSDKおよびアドネットワークが、CocoaPods経由で導入されます。

1. `AdfurikunDependencies.xml`の **iosPods** Sectionには、アドフリくん配下のアドネットワークとしてMaioとAfiOのみを記載し、それ以外のアドネットワークは削除してください。

```xml
<iosPod name="AdfurikunSDK-iOS/Afio" minTargetSdk="13.0" version="x.y.z" />   <!-- Afio -->
<iosPod name="AdfurikunSDK-iOS/Maio" minTargetSdk="13.0" version="x.y.z" />   <!-- maio -->
```

> [!NOTE]
> MaioとAfiOはDynamic Framework形式のため、Embed Frameworkとして指定する必要がありますが、`AdfurikunMovieRewardPostProcess.cs` のPost Processで自動的に設定されるため、特に作業は必要ありません。<br>
> アプリ起動時にクラッシュが発生する場合は、`AdfurikunMovieRewardPostProcess.cs` 内の `useMaio`、`useAfio` が `true` になっているか確認してください。PostProcessファイルは[こちら](https://github.com/glossom-dev/AdfurikunSDK-Unity/blob/master/AdfurikunMovieRewardPostProcess.cs)からも確認できます。

2. `AdfurikunDependencies.xml`は、デフォルトでアドフリくんのiOS AdMob Mediation Adapterが導入されないようにコメントアウトされています。**必ずコメントアウトを解除**してください。

```xml
<iosPod name="AdfurikunSDK-iOS/AdMobMediationAdapterUnity" minTargetSdk="13.0" version="x.y.z" />
```

3. UnityのPackage導入環境に合わせて、AdMob SDK及びAdMobの配下で配信するアドネットワークのMediation Adapterを導入します。OpenUPMでもExternal Dependency Managerでも、アドフリくんがサポートするアドネットワークのバージョンさえ一致すれば正常動作しますので、バージョン情報を確認した上で導入をしてください。下記の内容はExternal Dependency Managerを使う場合のXMLの例です。

> [!WARNING]
> MaioのMediation Adapter（`GoogleMobileAdsMediationMaio`）は記載しないでください。Maioはアドフリくん配下で導入します。

```xml
  <iosPods>
    <iosPod name="GoogleMobileAdsMediationAppLovin"/>    <!-- AppLovin -->
    <iosPod name="GoogleMobileAdsMediationLine"/>        <!-- Five -->
    <iosPod name="GoogleMobileAdsMediationFyber"/>       <!-- Fyber -->
    <iosPod name="GoogleMobileAdsMediationInMobi"/>      <!-- InMobi -->
    <iosPod name="GoogleMobileAdsMediationMintegral"/>   <!-- Mintegral -->
    <iosPod name="GoogleMobileAdsMediationPangle"/>      <!-- Pangle -->
    <iosPod name="GoogleMobileAdsMediationUnity"/>       <!-- UnityAds -->
    <iosPod name="GoogleMobileAdsMediationVungle"/>      <!-- Vungle -->
  </iosPods>    
```

## アドフリくんSDKの更新

アドフリくんSDKを更新する時は、[共通](#共通)の手順1〜2と同じ方法で、最新の`AdfurikunDependencies.xml`ファイルをダウンロードして既存のファイルを差し替えてください。<br>
差し替えた後は、[Android](#android)・iOS（[4.5.0以上](#iosアドフリくんsdk-450以上)／[4.4.0以下](#iosアドフリくんsdk-440以下)）の手順と同様にファイルを修正してください。

> [!NOTE]
> アドフリくんSDKを4.4.0以下から4.5.0以上に更新する場合、iOSの導入方法がCocoaPodsからSwift Package Manager(SPM)に変わります。[iOS（アドフリくんSDK 4.5.0以上）](#iosアドフリくんsdk-450以上)の手順に従って`AdfurikunDependencies.xml`を修正してください。
