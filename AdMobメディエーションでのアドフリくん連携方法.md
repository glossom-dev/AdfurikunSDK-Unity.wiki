# AdMobメディエーションでのアドフリくん連携方法

> [!WARNING]
> AdMobメディエーションへのアドフリくんの連携は、iOSのみ対応しています。Androidは対象外です。

AdMobメディエーションにアドフリくんを連携する場合の手順です。<br>
事前に[[AdMobメディエーション実装方法]]の手順を実施してください。

## 1. アドフリくんSDK及びアドネットワークの導入

[[AdMobメディエーションでのSDK導入方法]]ページを参考に、アドフリくんSDK、AdMob SDK及びアドネットワークの導入を行ってください。<br>
同ページの手順を実施することで、以下の必要なSDK・アダプタの導入がすべて完了します。
- アドフリくんSDK
- 各アドネットワークSDK（および メディエーションアダプタ）

上記の手順と[[AdMobメディエーション実装方法]]の手順通りにAdMobの管理画面設定とAdMob Mediation Adapterの導入、AdMobの実装に問題なければ、アドフリくんに関する追加実装なしでアドフリくんの広告枠に設定されているアドネットワークの再生ができるようになります。

## 2. アドフリくんSDKの機能設定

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
var adnetworkInformation = new Dictionary<string, int>() {
             {"6000", 10},
             {"6001", 20}
};
mediationExtras.SetAdnetworkInformation(adnetworkInformation);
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
アドネットワーク配信比率の上書き設定（キー: アドネットワークキー、値: 配信比率）
AdMobのテストモードが有効な場合のみ動作します。指定したアドネットワークの配信比率が管理画面の設定によらず上書きされ、指定していないアドネットワークの配信比率は0になります。
※ 本番リリース時は削除してください。

public void SetAdnetworkInformation(Dictionary<string, int> adnetworkInformation)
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

## 3. アドフリくん広告の表示確認手順

[AdMobメディエーション広告表示確認手順](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/AdMobメディエーション広告表示確認手順)ページを参考に広告の表示確認を行なってください。
