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

 ### GDPR に対応しているアドネットワー

 |アドネットワーク|
 | :-: |
 |AdMob| 
 |AppLovin|
 |Fyber|
 |InMobi|
 |IronSource|
 |Mintegral|
 |Pangle|
 |UnityAds|
 |Vungle|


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

### COPPA に対応しているアドネットワーク

|アドネットワーク| 補足
|:---|:---
|AdMob|
|AppLovin|※`true`の場合は機能が無効化され、一切配信のない状態になります。
|Fyber|
|InMobi|
|IronSource|
|Mintegral|
|Pangle|
|UnityAds|
|Vungle|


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

### Google Families Policy 対応するアドネットワーク

アドネットワーク| 補足
:--- | :---
AdMob|
AppLovin|※`true`の場合は機能が無効化され、一切配信のない状態になります。
Fyber|
InMobi|
IronSource|
UnityAds|
Vungle|

## 子供向けアプリケーションに対する、特定アドネットワークの無効化について

アプリが主に13歳未満の子供向けに設計されている場合、以下の API を使用して設定を行ってください。<br>
アドフリくん SDK では、提供されている API を通じて、子供向けアプリでは利用できないアドネットワークの動作を封鎖することができます。

### API の使用方法

`AdfurikunOptions`クラスの以下のメソッドを使用して、子供向けアプリでの特定アドネットワークの動作を無効化します。

```c#
public static void ApplicationIsForChild()
```

### 対応するアドネットワーク

アドネットワーク| 補足
:--- | :---
AppLovin|[AppLovinの利用規約](https://www.applovin.com/terms/) に従い、子供向けアプリでは無効化