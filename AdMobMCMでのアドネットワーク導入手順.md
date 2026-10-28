# Unity環境下のアドフリくん及びAdMob, Adnetwork導入方法

Unity環境ではExternal Dependency Manager For Unityを利用してアドフリくんSDKとAdMob Pluginを導入しています。

[アドフリくんSDKを導入する手順](https://github.com/glossom-dev/AdfurikunSDK-Unity/wiki/SDKの更新)

[AdMob Plugin導入手順](https://github.com/glossom-dev/AdfurikunSDK-Unity/wiki/AdMobメディエーション実装方法)

[iOSの導入手順](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/AdMobMCMでのアドネットワーク導入手順)

[Androidの導入手順](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/AdMobMCMでのアドネットワーク導入手順)

## iOSで導入するアドネットワークの構成

iOSでは、アドネットワークを以下のように導入してください。（Androidは特に指定はありません）

| 導入先 | 導入するアドネットワーク |
| --- | --- |
| アドフリくん配下 | maio、Afio(AMoAd)のみ |
| AdMob配下 | AppLovin、Five、Fyber、InMobi、Mintegral、Pangle、UnityAds、Vungle（maioは除く） |

> [!WARNING]
> **iOSではAdMob配下にmaioのMediation Adapter（`GoogleMobileAdsMediationMaio`）は導入しないでください。**<br>
> maioはアドフリくん配下で導入するため、AdMob配下にも導入するとmaio SDKが重複します。<br>
> なお、Afio(AMoAd)はAdMobのMediation Adapterが提供されていないため、アドフリくん配下でのみ導入します。

## 導入手順

Unity環境下でアドフリくんSDK、AdMob及び導入するアドネットワークSDKを導入する手順は下記になります。詳細内容は上記のマニュアルページを参考にしてください。

1. [こちら](https://github.com/glossom-dev/AdfurikunSDK-Unity/tags)のGitHubリポジトリから最新の「AdfurikunDependencies.xml」ファイルをダウンロードし、プロジェクト内に「Assets/Adfurikun/Editor」フォルダを作成してファイルをコピーします。ファイルの中身は導入するアドフリくん配下のアドネットワークに合わせて修正してください。iOSの「\<iosPods>」には、アドフリくん配下のアドネットワークとしてmaioとAfioのみを記載し、それ以外のアドネットワークは削除してください。

```xml
<iosPod name="AdfurikunSDK-iOS/Afio" minTargetSdk="13.0" version="4.4.0" />   <!-- Afio -->
<iosPod name="AdfurikunSDK-iOS/Maio" minTargetSdk="13.0" version="4.4.0" />   <!-- maio -->
```

2. アドフリくんのiOS AdMob Mediation Adapterを「AdfurikunDependencies.xml」に追記します。1でダウンロードしたファイルには既に内容があり、コメントアウトされているのでコメント処理を消してください。Androidの方は別途対応は要りません。

```xml
<iosPod name="AdfurikunSDK-iOS/AdMobMediationAdapterUnity" minTargetSdk="13.0" version="4.4.0" /> 
```

3. UnityのPackage導入環境に合わせて、AdMob SDK及びAdMobの配下で配信するアドネットワークのMediation Adapterを導入します。OpenUPMでもExternal Dependency Managerでも、アドフリくんがサポートするアドネットワークのバージョンさえ一致すれば正常動作しますので、バージョン情報を確認した上で導入をしてください。下記の内容はExternal Dependency Managerを使う場合のXMLの例です。

> [!WARNING]
> iOSではmaioのMediation Adapter（`GoogleMobileAdsMediationMaio`）は記載しないでください。maioはアドフリくん配下で導入します。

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

  <iosPods>
    <iosPod name="GoogleMobileAdsMediationAppLovin"/>    # AppLovin
    <iosPod name="GoogleMobileAdsMediationLine"/>        # Five
    <iosPod name="GoogleMobileAdsMediationFyber"/>       # Fyber
    <iosPod name="GoogleMobileAdsMediationInMobi"/>      # InMobi
    <iosPod name="GoogleMobileAdsMediationMintegral"/>   # Mintegral
    <iosPod name="GoogleMobileAdsMediationPangle"/>      # Pangle
    <iosPod name="GoogleMobileAdsMediationUnity"/>       # UnityAds
    <iosPod name="GoogleMobileAdsMediationVungle"/>      # Vungle
  </iosPods>    
```
