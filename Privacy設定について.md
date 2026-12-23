> [!NOTE]
> Privacy 設定の API は、**広告タイプを問わず、広告枠の初期化より前**に呼び出してください。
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

## GDPR関連の設定方法

アプリを EU 圏内のユーザー向けに提供する場合、個人情報の利用に関してユーザーから適切な同意を得る必要があります。<br>
アドフリくん SDK では、提供されている API を通じて、ユーザーの同意状況を GDPR に対応したアドネットワークへ通知することが可能です。

 ### API の使用方法

`AdfurikunOptions`クラスには、ユーザーの同意有無を設定できる以下のプロパティが用意されています。<br>
アプリのユーザーが EU 圏外の場合、設定する必要はありません。<br>
EU 圏内のユーザーに対してのみ、同意状況に応じてこの API を呼び出してください。

```c#
public static void SetHasUserConsent(bool hasUserConsent)
```

 `hasUserConsent` | ユーザーの個人情報使用に関する同意状況
 :--- | :---
 `null` | 未設定
 `true` | EU 圏内のユーザーが個人情報の使用に同意している
 `false` | EU 圏内のユーザーが個人情報の使用に同意していない

### GDPR に対応しているアドネットワーク

 |アドネットワーク|
 | :-: |
 |AdMob| 
 |AppLovin|
 |Fyber|
 |InMobi|
 |Mintegral|
 |Pangle|
 |UnityAds|
 |Vungle|

> [!NOTE]
> アドフリくんSDK 4.5.0 以降、Pangle への反映は OS によって異なります。<br>
> 4.5.0 で使用する Pangle SDK では、GDPR の同意状況を設定する API が提供されていないためです。
> - Android: `hasUserConsent` の設定は、Pangle に反映されません。
> - iOS: `hasUserConsent` の設定が、Pangle の「パーソナライズ広告への同意 (PAConsent)」として反映されます。


## COPPA関連の設定方法

アプリをリリースするにあたり、COPPA への対応が必要な場合は、以下の API を使用して設定を行ってください。<br>
なお、COPPA への対応が不要な場合は、本 API を呼び出さないでください。

### API の使用方法

`AdfurikunOptions`クラスには、ユーザーが 13 歳未満であるかどうかを設定できる以下のプロパティが用意されています。

```c#
public static void SetChildDirected(bool isChildDirected)
```

`isChildDirected` | ユーザーが 13 歳未満かどうかの設定
:--- | :---
`true` | COPPA に準拠し、個人情報を使用せずに広告を配信する
`false` | COPPA の対象外として、個人情報を利用した広告配信が可能になる

### 動作が無効化されるアドネットワーク

以下のアドネットワークは、`isChildDirected`を`true`に設定すると広告配信が無効化されます。

|アドネットワーク|
|:---|
|AppLovin|
|Pangle|
|Vungle|

### 個人情報を使用せずに広告を配信するアドネットワーク

以下のアドネットワークは、`isChildDirected`を`true`に設定すると個人情報を使用しない形で広告を配信します。

|アドネットワーク|
|:---|
|AdMob|
|Fyber|
|InMobi|
|Mintegral|
|UnityAds|

## Google Families Policy 関連の設定方法（Androidのみ）

アプリをリリースする際に Google Families Policy への対応が求められる場合、以下の API を使用して設定を行ってください。<br>
なお、Google Families Policy への対応が不要な場合は、この API を呼び出さないでください。

### API の使用方法

`AdfurikunOptions`クラスには、アプリが13歳未満の子供を主な対象としているかどうかを設定できるプロパティが用意されています。

```c#
public static void SetGoogleFamiliesPolicy(bool isGoogleFamiliesPolicy)
```

`isGoogleFamiliesPolicy` | アプリが 13 歳未満の子供向けであるかの設定
:--- | :---
`true` | Google Families Policy に準拠し、個人情報を使用せずに広告を配信する<br>（13 歳未満の子供向け、または子供を含むすべてのユーザー向けアプリ）
`false` | Google Families Policy の対象外として、個人情報を利用した広告配信が可能になる

### 動作が無効化されるアドネットワーク

以下のアドネットワークは、`isGoogleFamiliesPolicy`を`true`に設定すると広告配信が無効化されます。

|アドネットワーク|
|:---|
|AppLovin|
|Pangle|
|Vungle|

### 個人情報を使用せずに広告を配信するアドネットワーク

以下のアドネットワークは、`isGoogleFamiliesPolicy`を`true`に設定すると個人情報を使用しない形で広告を配信します。

|アドネットワーク|
|:---|
|AdMob|
|Fyber|
|InMobi|
|Mintegral|
|UnityAds|

## 未成年ユーザーに対する、特定アドネットワークの無効化について

ユーザーが未成年（18 歳未満）の場合、以下の API を使用して設定を行ってください。<br>
この設定により、利用規約で未成年の利用が禁止されているアドネットワークを無効化し、広告の配信を停止することができます。<br>
また、一部のアドネットワークについては、個人情報を使用しない形での広告配信に切り替わります。

### API の使用方法

`AdfurikunOptions `クラスの以下のメソッドを使用して、未成年ユーザーに対して特定アドネットワークの動作を無効化します。

```c#
public static void SetUserIsMinor()
```

### 動作が無効化されるアドネットワーク

以下のアドネットワークは、`SetUserIsMinor()` を呼び出すと広告配信が無効化されます。

|アドネットワーク|
|:---|
|AppLovin|
|Pangle|
|Vungle|

### 個人情報を使用せずに広告を配信するアドネットワーク

以下のアドネットワークは、`SetUserIsMinor()` を呼び出すと個人情報を使用しない形で広告を配信します。

|アドネットワーク|
|:---|
|AdMob|
|Fyber|
|InMobi|
|Mintegral|
|UnityAds|
