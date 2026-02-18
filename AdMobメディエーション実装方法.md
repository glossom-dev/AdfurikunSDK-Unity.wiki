# AdMobメディエーションを利用した実装方法
AdMobメディエーションを利用してアドフリくんの広告を表示することができます。<br>
実装手順に従い、各広告を導入してください。<br>
追加情報については、[AdMob公式ガイド](https://developers.google.com/admob/unity/mediation?hl=ja)を参照してください。

 ## AdMob管理画面でメディエーションを作成<a id="admob-01"></a>
 
 [AdMob管理画面でメディエーションを作成](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/AdMob管理画面でメディエーションを作成)ページを参考に作成してください。

## AdMob Mediation Adapter 導入

### アドフリくんSDKの導入

[こちら](https://github.com/glossom-dev/AdfurikunSDK-Unity/tags)のGitHubリポジトリから最新の「AdfurikunDependencies.xml」ファイルをダウンロードし、プロジェクト内に「Assets/Adfurikun/Editor」フォルダを作成してファイルをコピーします。<br><br>

### 導入するアドネットワークの情報選択

上記のファイルの中には、Androidの場合はアドフリくんがサポートする全てのアドネットワーク情報が、iOSの場合には一部Dynamic FrameworkのアドネットワークとAdMob Mediation Adapterの情報がコメントアウトされています。導入予定のアドネットワークの情報に合わせてファイルを修正してください。

#### Android

**androidPackages** Sectionに定義されているアドネットワークおよびアドフリくんSDKが導入されます。導入しないアドネットワークや開発環境に合わせて必要の無い内容については削除してください。<br>

また、アプリ側でProGuardを使用する場合、[Androidの導入手順](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/アドフリくんSDKの導入#5-proguardの設定)からProGuard内容の「動画リワード ProGuard設定」部分を上書きしてください。

#### iOS

**iosPods** Sectionに定義されているアドネットワークおよびアドフリくんSDKが導入されます。<br>
AdfurikunDependencies.xmlファイルにはデフォルトでAdMob Mediation Adapterファイルが導入されないようにコメントアウトされています。**必ず下記のようにコメント処理を削除**してください。<br>

```
<iosPod name="AdfurikunSDK-iOS/AdMobMediationAdapterUnity" minTargetSdk="13.0" version="x.y.z" />
```

Androidと同様、導入しないアドネットワークや開発環境に合わせて必要ない内容については削除してください。<br>

AppLovinやmaioなどは、AdfurikunDependencies.xmlファイル内のコメントにもあるようにDynamic Framework形式のためXcode Projectの設定変更が必要です。手動で対応するか[マニュアル](https://github.com/glossom-dev/AdfurikunSDK-Unity/wiki/SDKの更新#ios)を参考にしてPostProcessファイルを修正することで自動対応ができます。PostProcessファイルは[こちら](https://github.com/glossom-dev/AdfurikunSDK-Unity/blob/master/AdfurikunMovieRewardPostProcess.cs)からも確認出来ます。

### アドフリくんSDKの更新

アドフリくんSDKを更新する時にも同じ方法で、最新のAdfurikunDependencies.xmlファイルをダウンロードして既存のファイルを差し替えることでSDKの更新ができます。

## AdMobの実装

AdMobの実装方法通りにアプリケーションの方で実装をしてください。<br>
[AdMobの実装マニュアル](https://developers.google.com/admob/unity/quick-start?hl=ja)<br>
上記の手順通りにAdMobの管理画面設定とAdMob Mediation Adapterの導入、AdMobの実装に問題なければ、アドフリくんに関する追加実装なしでアドフリくんの広告枠に設定されているアドネットワークの再生ができるようになります。

## アドフリくんSDKの機能設定

AdMobメディエーションでアドフリくんSDKがサポートする機能を使う場合には、AdfurikunAdMobMediationExtrasを使うことで実装ができます。

```
var adRequest = new AdRequest();

var mediationExtras = new AdfurikunAdMobMediationExtras(AdfurikunAdMobMediationExtras.AdType.REWARD);
mediationExtras.SetDebugMode(true);
mediationExtras.SetSoundState(true);
mediationExtras.SetHasUserConsent(false);
mediationExtras.SetChildDirected(false);
mediationExtras.SetGoogleFamiliesPolicy(false);
mediationExtras.SetApplicationForChild(true);
var customParams = new Dictionary<string, string>() {
             {"custom_params_key_1", "custom_params_value_1"},
             {"custom_params_key_2", "custom_params_value_2"}
};
mediationExtras.SetCustomParams(customParams);
mediationExtras.SetLoadTimeout(3.0f);
mediationExtras.SetNativeAdSize(320, 180);

mediationExtras.SetupMediationExtras(adRequest);
```

AdfurikunAdMobMediationExtras Objectを生成して必要な設定をした後、AdMobのRequestで使うAdRequest Objectにセットアップすることでアドフリくんの機能が使えるようになります。

### AdfurikunAdMobMediationExtrasファイルをコピー

[GitHubリポジトリ](https://github.com/glossom-dev/AdfurikunSDK-Unity/tags)から最新の「AdfurikunAdMobMediationExtras.cs」ファイルをダウンロードし、プロジェクト内に「Assets」フォルダにファイルをコピーします。

### MediationExtras Object生成

AdfurikunAdMobMediationExtras Objectを生成するにはAdfurikunAdMobMediationExtras.AdType に定義されている広告タイプをパラメータとして渡します。

```cs
public enum AdType
{
            APP_OPEN_AD = 0,
            REWARD = 1,
            INTERSTITIAL = 2,
            NATIVE_AD = 3,
            RECTANGLE = 4,
            BANNER = 5
}
```

### MediationExtras Property設定

アドフリくんSDKの機能を使う場合にはAdfurikunAdMobMediationExtras Classが提供する関数を呼び出してください。関数一覧は次のようです。

```cs
Debug Log出力モードを設定（true: ON、false: OFF）

public void SetDebugMode(bool isDebugMode)
```

```cs
音をコントロールを設定（true: BGM ON、false: Mute）
端末設定に合わせる場合には、この関数を設定しないでください。

public void SetSoundState(bool soundState)
```

```cs
ユーザーGDPR同意の設定（true: 同意する、false: 同意しない）
EU地域外の場合には、この関数を設定しないでください。

public void SetHasUserConsent(bool hasUserConsent)
```

```cs
ユーザーCOPPAの設定（true: 同意する、false: 同意しない）
COPPA対応が必要ない場合には、この関数を設定しないでください。

public void SetChildDirected(bool isChildDirected)
```

```cs
Googleファミリーポリシーの設定（true: 同意する、false: 同意しない）

public void SetGoogleFamiliesPolicy(bool isGoogleFamiliesPolicy)
```

```cs
子供向けのアプリケーションで特定アドネットワークを停止の設定（true: 停止する、false: 停止しない）

public void SetApplicationForChild(bool isApplicationForChild)
```

```cs
カスタムパラメータ情報の設定

public void SetCustomParams(Dictionary<string, string> customParams)
```

```cs
広告Loadタイムアウトの設定

public void SetLoadTimeout(float timeout)
```

```cs
NativeAdのサイズの設定

public void SetNativeAdSize(int width, int height)
```

### MediationExtras ObjectをRequestに指定

設定がおわりましたらMediationExtras ObjectをAdMobのAdRequest Objectに設定します。設定するにはAdfurikunAdMobMediationExtras ClassのSetupMediationExtras関数を使います。

```cs
mediationExtras.SetupMediationExtras(adRequest);
```
例のように、AdRequest ObjectをパラメータとしてSetupMediationExtras関数を呼び出します。その後AdRequestをAdMobの広告呼び出し時に使えばアドフリくんSDKの機能が連携されて使えるようになります。

```cs
        RewardedAd.Load(AdfurikunSampleUtility.REWARD_UNIT_ID, adRequest, (RewardedAd ad, LoadAdError error) =>
        {
            if (error != null)
            {
                AddLog("準備失敗(code:" + error.GetCode() + ", message:" + error.GetMessage() + ")");
                Debug.Log("AdMobRewardScene LoadError code:" + error.GetCode() + ", message:" + error.GetMessage());
                return;
            }
            AddLog("準備完了");
            Debug.Log("AdMobRewardScene LoadSuccess");
            rewardedAd = ad;
        });

```

## アドフリくん広告の表示確認手順
 
  [AdMobメディエーション広告表示確認手順](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/AdMobメディエーション広告表示確認手順)ページを参考に広告の表示確認を行なってください。
