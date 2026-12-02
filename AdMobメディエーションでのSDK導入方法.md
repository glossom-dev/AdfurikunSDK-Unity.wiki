# AdMobメディエーションでのSDK導入方法

> [!WARNING]
> このページは、[[AdMobメディエーションでのアドフリくん連携方法]]で使用する手順です。iOSのみ対応しています。Androidは対象外です。

Unity環境では、[External Dependency Manager for Unity](https://github.com/googlesamples/unity-jar-resolver#external-dependency-manager-for-unity)を利用して、`AdfurikunDependencies.xml`に記載したアドフリくんSDK、AdMob SDK及びアドネットワークSDKをiOSプロジェクトに導入します。<br>
このページの手順だけで、必要なSDK・アダプタの導入が完了します。

## 導入するアドネットワークの構成

アドネットワークを以下のように導入してください。

| 導入先           | 導入するアドネットワーク                                                               |
| ---------------- | -------------------------------------------------------------------------------------- |
| アドフリくん配下 | Maio、AfiO(AMoAd)                                                                      |
| AdMob配下        | AppLovin、Five（LINE）、Fyber、InMobi、Mintegral、Pangle、UnityAds、Vungle（Lift Off） |

> [!WARNING]
> **AdMob配下にMaioのMediation Adapterは導入しないでください。**<br>
> Maioはアドフリくん配下で導入するため、AdMob配下にも導入するとMaio SDKが重複します。<br>
> なお、AfiO(AMoAd)はAdMobのMediation Adapterが提供されていないため、アドフリくん配下でのみ導入します。

## 導入手順

Unity環境下でアドフリくんSDK、AdMob及び導入するアドネットワークSDKを導入する手順は下記になります。

導入方法は、アドフリくんSDKのバージョンによって異なります。アドフリくんSDK 4.5.0以上ではSwift Package Manager(SPM)、4.4.0以下ではCocoaPodsで導入します。

### 共通

1. [こちら](https://github.com/glossom-dev/AdfurikunSDK-Unity/tags)の github リポジトリから導入するバージョンの zip をダウンロードします。 
2. ダウンロードした zip を解凍し、格納されている`AdfurikunDependencies.xml`を、プロジェクト内に作成した`Assets/Adfurikun/Editor`フォルダに保存します。

以降は、アドフリくんSDKのバージョンに合わせて、該当する手順を行ってください。

### アドフリくんSDK 4.5.0以上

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

| アドネットワーク | リポジトリURL                                                          |
| :--------------- | :--------------------------------------------------------------------- |
| AdMob            | https://github.com/googleads/swift-package-manager-google-mobile-ads   |
| AppLovin         | https://github.com/googleads/googleads-mobile-ios-mediation-applovin   |
| Five（LINE）     | https://github.com/googleads/googleads-mobile-ios-mediation-line       |
| Fyber            | https://github.com/googleads/googleads-mobile-ios-mediation-dtexchange |
| InMobi           | https://github.com/googleads/googleads-mobile-ios-mediation-inmobi     |
| Mintegral        | https://github.com/googleads/googleads-mobile-ios-mediation-mintegral  |
| Pangle           | https://github.com/googleads/googleads-mobile-ios-mediation-pangle     |
| UnityAds         | https://github.com/googleads/googleads-mobile-ios-mediation-unity      |
| Vungle（Lift Off） | https://github.com/googleads/googleads-mobile-ios-mediation-liftoffmonetize |

> [!WARNING]
> MaioのMediation Adapter（`googleads-mobile-ios-mediation-maio`）は追記しないでください。Maioはアドフリくん配下で導入します。

4. Unityのメニューバーより、Assets -> External Dependency Manager -> iOS Resolver -> Settings を開き、「Swift Package Manager Enabled」がONになっている事を確認してOKを押して下さい。

### アドフリくんSDK 4.4.0以下

<details>
<summary><u><b>手順を表示</b></u></summary>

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

</details>

## 更新方法

> [!NOTE]
> AdMobメディエーションおよび導入いただいている各アドネットワークのSDKは、月に1回程度のペースでバージョンが更新されます。<br>
> 安定した広告配信および計測を維持するため、適宜最新バージョンへの更新をご検討いただけますと幸いです。

Unity環境では、iOSビルド時にExternal Dependency Managerが`AdfurikunDependencies.xml`の内容をもとにSDKを導入します。そのため、SDKを更新する場合は、Xcode上ではなく`AdfurikunDependencies.xml`に記載したバージョンを更新してから、再度iOSビルドを行ってください。

### アドフリくんSDKの更新

アドフリくんSDKを更新する時は、[共通](#共通)の手順1〜2と同じ方法で、最新の`AdfurikunDependencies.xml`ファイルをダウンロードして既存のファイルを差し替えてください。<br>
差し替えた後は、[4.5.0以上](#アドフリくんsdk-450以上)／[4.4.0以下](#アドフリくんsdk-440以下)の手順と同様にファイルを修正してください。

> [!NOTE]
> アドフリくんSDKを4.4.0以下から4.5.0以上に更新する場合、導入方法がCocoaPodsからSwift Package Manager(SPM)に変わります。[アドフリくんSDK 4.5.0以上](#アドフリくんsdk-450以上)の手順に従って`AdfurikunDependencies.xml`を修正してください。

> [!WARNING]
> `AdfurikunDependencies.xml`を差し替えると、追記したAdMob SDKおよびMediation Adapterの記載もなくなります。差し替えた後は、AdMob SDKおよびMediation Adapterを再度追記してください。

### AdMob SDKおよびMediation Adapterの更新

AdMob SDKおよびAdMob配下で配信するアドネットワークのMediation Adapterを更新する時は、`AdfurikunDependencies.xml`に追記した記載のバージョンを書き換えます。

- アドフリくんSDK 4.5.0以上: 追記した **remoteSwiftPackage** の`version`を、更新後のバージョンに書き換えてください。導入可能なバージョンは、各リポジトリURLから確認できます。
- アドフリくんSDK 4.4.0以下: 追記した **iosPod** に`version`を指定している場合は、更新後のバージョンに書き換えてください。

AdMob SDKを更新する場合は、AdMob配下のアドネットワークのMediation Adapterも併せて更新してください。<br>
書き換えた後、再度iOSビルドを行うと、更新後のバージョンが導入されます。
