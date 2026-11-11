# AdMobメディエーションでのアドフリくん連携方法

> [!WARNING]
> AdMobメディエーションへのアドフリくんの連携は、iOSのみ対応しています。Androidは対象外です。

AdMobメディエーションを経由して、アドフリくんの広告を配信するための連携手順です。<br>
事前に[[AdMobメディエーション実装方法]]の手順を実施してください。<br>
以下の手順に従って、連携の設定を進めてください。

## 1. AdMobメディエーションでのSDK導入
[[AdMobメディエーションでのSDK導入方法]]のページを参考に導入してください。<br>
同ページの手順を実施することで、以下の必要なSDK・アダプタの導入がすべて完了します。
- アドフリくんSDK
- 各アドネットワークSDK（および メディエーションアダプタ）

## 2. 広告のロード

### ① オプションの生成とリクエストへの付与
[GitHubリポジトリ](https://github.com/glossom-dev/AdfurikunSDK-Unity/tags)から最新の `AdfurikunAdMobMediationExtras.cs` ファイルをダウンロードし、プロジェクト内の `Assets` フォルダにコピーします。<br>
その後、`AdfurikunAdMobMediationExtras` のインスタンスを生成し、`AdRequest` にセットアップします。<br>
生成時には、`AdfurikunAdMobMediationExtras.AdType` に定義されている広告タイプを渡します。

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

```cs
var adRequest = new AdRequest();

var mediationExtras = new AdfurikunAdMobMediationExtras(AdfurikunAdMobMediationExtras.AdType.REWARD);
// ※各プロパティの個別設定は任意です（詳細は手順②を参照）
// mediationExtras.SetLoadTimeout(3.0f);

mediationExtras.SetupMediationExtras(adRequest);
```

### ② 拡張プロパティの設定（任意）
アドフリくん独自の機能（プライバシー設定やデバッグモードなど）を利用する場合は、生成した `AdfurikunAdMobMediationExtras` インスタンスに対して以下の関数を任意で呼び出してください。<br>
設定は、手順①の `SetupMediationExtras` を呼び出す前に行います。

<details>
<summary><u><b>利用可能な関数一覧</b></u></summary>

```cs
public void SetDebugMode(bool isDebugMode)
```
Debug Logの出力有無を設定します（`true`: ON、`false`: OFF）。
```cs
public void SetSoundState(bool soundState)
```
広告の音声出力について設定します（`true`: BGM ON、`false`: Mute）。<br>
端末設定に合わせる場合は、この関数を呼び出さないでください。
```cs
public void SetHasUserConsent(bool hasUserConsent)
```
GDPR関連の設定を行います（`true`: 同意する、`false`: 同意しない）。<br>
EU圏外の場合は、この関数を呼び出さないでください。
```cs
public void SetChildDirected(bool isChildDirected)
```
COPPA関連の設定を行います（`true`: 同意する、`false`: 同意しない）。<br>
COPPA対応が必要ない場合は、この関数を呼び出さないでください。
```cs
public void SetGoogleFamiliesPolicy(bool isGoogleFamiliesPolicy)
```
Googleファミリーポリシーの設定を行います（`true`: 同意する、`false`: 同意しない）。
```cs
public void SetApplicationForChild(bool isApplicationForChild)
```
子供向けのアプリケーションで、特定のアドネットワークを停止するかを設定します（`true`: 停止する、`false`: 停止しない）。
```cs
public void SetCustomParams(Dictionary<string, string> customParams)
```
カスタムパラメータ情報を設定します。
```cs
public void SetLoadTimeout(float timeout)
```
広告読み込みのタイムアウト時間を設定します。
```cs
public void SetAdnetworkInformation(Dictionary<string, int> adnetworkInformation)
```
アドネットワークの配信比率を上書きします（キー: アドネットワークキー、値: 配信比率）。<br>
指定したアドネットワークの配信比率が管理画面の設定によらず上書きされ、指定していないアドネットワークの配信比率は0になります。

- AdMobのテストモードが有効な場合のみ動作します。
- ※ 本番のリリースビルド時には、必ず削除やコメントアウトをお願いいたします。

```cs
// 6000の配信比率を10、6001の配信比率を20に設定する場合
var adnetworkInformation = new Dictionary<string, int>() {
    {"6000", 10},
    {"6001", 20}
};
mediationExtras.SetAdnetworkInformation(adnetworkInformation);
```
```cs
public void SetNativeAdSize(int width, int height)
```
ネイティブ広告のサイズを設定します。
```cs
// 設定の例
mediationExtras.SetDebugMode(true);
mediationExtras.SetSoundState(true);
mediationExtras.SetHasUserConsent(false);
mediationExtras.SetChildDirected(false);
mediationExtras.SetGoogleFamiliesPolicy(false);
mediationExtras.SetApplicationForChild(true);
mediationExtras.SetCustomParams(new Dictionary<string, string>() {
    {"custom_params_key_1", "custom_params_value_1"},
    {"custom_params_key_2", "custom_params_value_2"}
});
mediationExtras.SetLoadTimeout(3.0f);
mediationExtras.SetNativeAdSize(320, 180);
```
</details>

### ③ パラメーターを利用した広告の読み込み
手順①でオプションが付与された `AdRequest` インスタンス（下記例では「adRequest」変数）を利用して、広告のロード処理を行います。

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
[AdMobメディエーション広告表示確認手順](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/AdMobメディエーション広告表示確認手順)のページを参考に、広告の表示確認を行ってください。

## 4. 補足

### テストモードに関する補足
AdMob側がテストモードで動作している場合、アドフリくん側のSDKも自動的に連動してテストモードとして動作する仕様になっています。

### ネイティブ広告に関する注意
Google Mobile Ads (GMA) SDK 12.6.0以降で、AdMobメディエーション経由でアドフリくんのネイティブ広告を表示した場合、インプレッション計測時のコールバック (`NativeOverlayAd` の `OnAdImpressionRecorded` イベント) が呼ばれません。

なお、インプレッションはAdMob管理画面で正常に計測されます。

そのため、このイベントのハンドラ内には、アプリの動作に必要な処理を実装しないでください。
