# AdfurikunOptions

```C#
public static void SetMovieSoundState(bool state)
```

パラメータ | 説明
:--- | :---
`ture` | 音声有り
`false` | 音声無し

広告音コントロール可能なアドネットワーク(<a href="https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/広告音コントロール可能なアドネットワーク">iOS</a>, <a href="https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/広告音コントロール可能なアドネットワーク">Android</a>)の広告の、音声出力の設定を行います。<br>
デフォルトの設定は以下の通りです。
- 動画リワード広告：音声有り
- インタースティシャル広告：音声有り
- ネイティブ広告：音声無し

---

```C#
public static void SetRegion(AdfurikunOptionsRegion region)
```

パラメータ | 説明
:--- | :---
`AdfurikunOptionsRegion.DEVICE` | 端末の設定を使う
`AdfurikunOptionsRegion.JAPAN` | 地域を日本として設定
`AdfurikunOptionsRegion.FOREIGN` | 地域を海外として設定

デフォルト値に設定されている場合、端末の言語設定から判断した地域情報に基づいた広告が配信されます。<br>
`JAPAN`または`FOREIGN`に設定すると、端末設定に関係なく、指定した地域向けの広告が配信されます。<br>
詳しくは[Q.アドフリくんSDKでの言語判定はどのように行っていますか？](https://support.adfurikun.jp/hc/ja/articles/360023114033-%E3%82%A2%E3%83%89%E3%83%95%E3%83%AA%E3%81%8F%E3%82%93%E3%81%AESDK%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6-iOS-Android#:~:text=Q.%E3%82%A2%E3%83%89%E3%83%95%E3%83%AA%E3%81%8F%E3%82%93SDK%E3%81%A7%E3%81%AE%E8%A8%80%E8%AA%9E%E5%88%A4%E5%AE%9A%E3%81%AF%E3%81%A9%E3%81%AE%E3%82%88%E3%81%86%E3%81%AB%E8%A1%8C%E3%81%A3%E3%81%A6%E3%81%84%E3%81%BE%E3%81%99%E3%81%8B%EF%BC%9F)をご参照ください。

---

```C#
public static void SetTestMode(bool mode)
```

パラメータ | 説明
:--- | :---
`ture` | テストモード
`false` | 本番モード

広告をテストモードで配信するかを設定します。アプリをリリースする時はfalseにして下さい。<br>
アドネットワークによって動作が異なります。詳細は<a href="https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/テストモード#テストモードで可能な機能">iOS</a>、<a href="https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/テストモード#テストモードで可能な機能">Android</a>のドキュメントを参照ください。

> [!NOTE]
> テストモードの API は、**広告タイプを問わず、広告枠の初期化より前**に呼び出してください。
> 広告タイプごとの初期化処理は、次のとおりです。
>
> |広告タイプ|初期化処理|
> |:--|:--|
> |動画リワード|`new AdfurikunMovieReward(appId)`|
> |インタースティシャル|`new AdfurikunInterstitial(appId)`|
> |ネイティブ|`new AdfurikunNativeAd(appId)`|
> |バナー|`new AdfurikunBanner(appId)`|
> |レクタングル|`new AdfurikunRectangle(appId)`|
> |アプリ起動時|`new AdfurikunAppOpenAd(appId)`|


---

```C#
public static void SetDebugMode(bool mode)
```

パラメータ | 説明
:--- | :---
`ture` | ON
`false` | OFF

アドフリくんSDKのDebug Logを出力するかを設定します。

---

```C#
public static string Version()
```

アドフリくんSDK（iOS / Android）のバージョンを文字列で返します。<br>
iOS / Android 以外のプラットフォームでは`"unknown"`を返します。
