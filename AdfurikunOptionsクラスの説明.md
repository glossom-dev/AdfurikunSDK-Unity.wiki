# AdfurikunOptions

```C#
public static void SetHasUserConsent(bool hasUserConsent)
```
パラメータ | 説明
:--- | :---
`true` | EU圏内のユーザが個人情報使用について同意している
`false` | EU圏内のユーザが個人情報使用について同意してない

EU圏内のみユーザの同意状況に合わせて関数を呼び出してください。
アプリケーションを使うユーザがEU圏外の場合には、この関数を呼び出す必要はありません。

---


```C#
public static void SetMovieSoundState(bool state)
```
パラメータ | 説明
:--- | :---
`ADFMovieOptions_Sound_Default ` | デフォルト
`ADFMovieOptions_Sound_On ` | 音有り
`ADFMovieOptions_Sound_Off ` | 音無し

広告の音を出力設定をします。デフォルト設定ではリワード、インタースティシャルは音有り、ネイティブは音無しです。

---

```C#
public static void SetTestMode(bool mode)
```

広告をテストモードで配信するかを設定します。アプリをリリースする時はfalseにして下さい。
