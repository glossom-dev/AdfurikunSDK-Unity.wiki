アドフリくん Unity Plugin SDK 4.3.0からは一部広告タイプの実装方法やCallbackのパラメータに変更点があります。そのため、アプリケーションの実装で対応しないとビルドエラーが発生する恐れがあります。次の内容を確認した上でアドフリくんSDKの更新を行ってください。

## アドフリくん Unity Pluginの再導入

下記の説明にもありますが、広告関連のClassが変わりました。それで、古いClassが残ったままでは動作がうまくできない恐れがあるため、古いSDKを削除した上で最新のPlugin SDKを導入してください。SDKの更新については[こちら](SDKの更新)を参考してください。


## 広告の実装変更について

今までのバージョンでシングルトーンで管理していた広告関連のClassが今回のバージョンからObjectで管理するようになりました。そのため次のように実装変更をする必要があります。

### 広告枠IDの指定

Inspectorで広告枠IDの指定ができましたが、今回のバージョンからはInspectorでの指定は削除されて広告Objectを生成するときのみ指定ができます。

### 広告Object生成

広告を再生する際には広告枠IDをパラメータとして広告Objectを生成する必要があります。

|広告タイプ|広告クラス名|
|----|----|
|動画リワード|AdfurikunMovieReward|
|インタースティシャル|AdfurikunInterstitial|
|ネイティブ|AdfurikunNativeAd|
|レクタングル|AdfurikunRectangle|
|モバイルバナー|AdfurikunBanner|
|アプリ起動時広告|AdfurikunAppOpenAd|

```
[SerializeField] private AdfurikunMovieRewardUtility rewardUtility

↓

private AdfurikunMovieReward adfurikunReward;  
adfurikunReward = new AdfurikunMovieReward(appId);
```

### 関数名の変更

広告の読み込みや再生の流れには変更点はありません。ただ、関数名が次のように変更されました。変更前の関数名は動画リワードを例にしたもので広告タイプによって違います。

|機能|変更前|変更後|
|----|----|----|
|広告枠初期化|InitializeMovieReward|Object生成|
|広告読み込み|LoadMovieReward|Load|
|広告再生可能有無チェック|IsPreparedMovieReward|IsPrepared|
|広告再生|PlayMovieReward|Play|
|インフィード広告のViewサイズ指定|SetNativeAdView|SetView|

### Object破壊

広告再生が終わり、Sceneから遷移が発生するなど生成したObjectをもう使わなくなった場合には明示的にObjectを破壊してください。破壊する際にはObjectが提供する **Dispose()** 関数を呼び出して内部の状態などをクリアにするようにしてください。

## 再生エラーCallbackのパラメータ変更について

再生時にエラーが発生した時のCallbackにエラー内容情報が追加されました。追加されたエラー内容については[こちら](エラークラスの説明)をご参考ください。

* 動画リワード、インタースティシャル、アプリ起動時広告
 * 変更前
     * void HandleFailedPlaying(string appId, string adNetworkKey, List<AdNetworkError> adNetworkErrorList)
 * 変更後
     * void HandleFailedPlaying(string appId, string adNetworkKey, **int errorCode, string errorMessage**, List<AdNetworkError> adNetworkErrorList)

* インフィード広告
 * 変更前
     * void HandlePlayError(string appId, List<AdNetworkError> adNetworkErrorList)
 * 変更後
     * void HandlePlayError(string appId, **int errorCode, string errorMessage**, List<AdNetworkError> adNetworkErrorList)

## 子供向けアプリケーションの設定

今までのバージョンではアプリケーションが子供向けの場合一部アドネットワークの動作を停止させる機能を提供しました。今回のバージョンからはアプリケーションの単位ではなくユーザーが未成年か否かを見て一部アドネットワークを停止させるかを判断するように変わりました。

### 関数名の変更

```
AdfurikunOptions.ApplicationIsForChild()

↓

AdfurikunOptions.SetUserIsMinor()

```

### APIを呼び出すタイミング

アプリケーションが子供向けの場合必ず呼び出したのが、アプリケーションを使うユーザーが未成年の場合のみ呼び出すように変わりました。そのため、アプリケーションはユーザーの年齢、または未成年かどうかを確認して未成年の場合に上記の関数を呼び出してください。