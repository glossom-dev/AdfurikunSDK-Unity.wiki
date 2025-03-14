# AdfurikunOptions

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
public static void SetRegion(AdfurikunOptionsRegion region)
```
パラメータ | 説明
:--- | :---
`AdfurikunOptionsRegion.DEVICE ` | 端末の設定を使う、Default値
`AdfurikunOptionsRegion.JAPAN ` | 地域を日本として設定する
`AdfurikunOptionsRegion.FOREIGN ` | 地域を海外として設定する

アドフリくんSDKは端末の言語設定を見て地域情報を判断して配信情報で使っています。[FAQ](https://support.adfurikun.jp/hc/ja/articles/360023114033-アドフリくんのSDKについて-iOS-Android-)
ただ、端末の設定によって国内のみ配信されるアプリケーションで地域を海外だと判断されて想定している配信情報が動作しないケースなどがあります。

このように、アプリケーションが配信される地域が国内のみ、または海外のみの場合には端末の設定ではなくてアプリケーションで設定することで配信情報が正常に動くようになります。

---

```C#
public static void SetTestMode(bool mode)
```

広告をテストモードで配信するかを設定します。アプリをリリースする時はfalseにして下さい。<br>
アドネットワークによって動作が異なります。詳細は<a href="https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/テストモード#テストモードで可能な機能">iOS</a>、<a href="https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/テストモード#テストモードで可能な機能">Android</a>のドキュメントを参照ください。

---

```C#
public static void SetDebugMode(bool mode)
```

アドフリくんSDKのDebug Logを出力するかを設定します。

---

```C#
public static void ApplicationIsForChild()
```

アプリケーションが子供向けの場合、特定のAdnetworkが動作しないようにします。

現在のアドフリくんSDKでは次のアドネットワークが対象になります。

停止されるアドネットワーク | 
:--- | 
AppLovin | 

※ iOSのみ対応しています。Androidも今後対応予定です。
