## GDPR関連設定方法

アプリケーションをEU圏内のユーザにリリースする際には個人情報の使用についてユーザから同意を得る必要があります。

アドフリくんSDKが提供するAPIを呼び出すことで、ユーザからの同意有無をGDPR対応をしているアドネットワークに設定することができます。

### APIの呼び出し

**AdfurikunOptions**　Classには下記の関数があり、ユーザからの同意有無を引数として設定することができます。

```c#
public static void SetHasUserConsent(bool hasUserConsent)
```

`hasUserConsent ` | ユーザが個人情報使用について同意しているか
:--- | :---
`true` | EU圏内のユーザが個人情報使用について同意している
`false` | EU圏内のユーザが個人情報使用について同意してない

アプリケーションを使うユーザがEU圏外の場合には、この関数を呼び出す必要はありません。
**EU圏内のみユーザの同意状況に合わせて関数を呼び出してください。**

### GDPR対応するアドネットワーク

iOS, Android共に以下アドネットワークで対応しております。

|アドネットワーク|
| :-: |
|AppLovin|
|AdColony|
|UnityAds|
|Tapjoy|
|Vungle|
|Five|
|Pangle|
|AdMob|

