本ページではAdMobの配下でアドフリくんSDKを導入する時の手順を説明します。

## AdMobメディエーション設定

AdMobメディエーションの設定についてはアドフリくんSDKのマニュアルを参考にしてください。<br>
iOSとAndroidの設定方法が違いますので、導入予定のOSに合わせて全ての設定を行なってください。<br>

[iOSのAdMobメディエーション設定](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/AdMobメディエーション実装方法)<br>
[AndroidのAdMobメディエーション設定](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/AdMobメディエーション実装方法)<br>


## AdMob Mediation Adapter 導入

### アドフリくんSDKの導入

[こちら](https://github.com/glossom-dev/AdfurikunSDK-Unity/tags)のGitHubリポジトリから最新の「AdfurikunDependencies.xml」ファイルをダウンロードし、プロジェクト内に「Assets/Adfurikun/Editor」フォルダを作成してファイルをコピーします。<br><br>

### 導入するアドネットワークの情報選択

上記のファイルの中には、Androidの場合はアドフリくんがサポートする全てのアドネットワーク情報が、iOSの場合には一部Dynamic FrameworkのアドネットワークとAdMob Mediation Adapterの情報がコメントアウトされています。実際に導入予定のアドネットワークの情報に合わせてファイルを修正してください。

#### Android

**androidPackages** Sectionに定義されているアドネットワークおよびアドフリくんSDKが導入されるようになります。導入予定がないアドネットワークや開発環境に合わせて必要ない内容については削除してください。<br>

また、アプリ側でProGuardを使用する場合、[Androidの導入手順](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/アドフリくんSDKの導入#5-proguardの設定)からProGuard内容の「動画リワード ProGuard設定」部分を上書きしてください。

#### iOS

**iosPods** Sectionに定義されているアドネットワークおよびアドフリくんSDKが導入されるようになります。<br>
AdfurikunDependencies.xmlファイルにはデフォルトでAdMob Mediation Adapterファイルが導入されないようにコメントアウトされています。**必ず下記のようにコメント処理を削除**してください。<br>

```
<iosPod name="AdfurikunSDK-iOS/AdMobMediationAdapter" minTargetSdk="12.0" version="3.23.1" />
```

Androidと同様、導入予定がないアドネットワークや開発環境に合わせて必要ない内容については削除してください。<br>

AppLovinとmaioなどコメントにもあるようにDynamic Framework形式のためXcode Projectの設定変更が必要です。手動で対応するか[マニュアル](https://github.com/glossom-dev/AdfurikunSDK-Unity/wiki/SDKの更新#ios)を参考にしてPostProcessファイルを修正することで自動対応ができます。

### アドフリくんSDKの更新

アドフリくんSDKを更新する時にも同じ方法で、最新のAdfurikunDependencies.xmlファイルをダウンロードして既存のファイルを差し替えることでSDKの更新ができます。

## 実装

上記の手順通りにAdMobの管理画面設定とAdMob Mediation Adapterの導入に問題なければ、アドフリくんに関する追加実装なしでアドフリくんの広告枠に設定されているアドネットワークの再生ができるようになります。
