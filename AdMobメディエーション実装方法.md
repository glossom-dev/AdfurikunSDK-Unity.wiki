# AdMobメディエーション実装方法
AdMobメディエーションを実装するための手順です。<br>
追加情報については、[AdMob公式ガイド](https://developers.google.com/admob/unity/mediation?hl=ja)を参照してください。

## 1. AdMob管理画面でのアプリ登録・メディエーション作成<a id="admob-01"></a>

### アプリ登録

AdMob管理画面でアプリを登録してください。<br>
ストア審査前のアプリは、非公開アプリとして登録してください。詳細は[AdMobヘルプ](https://support.google.com/admob/answer/9989980?hl=ja)を参照してください。

登録したアプリのIDは、[3. アプリへのAdMob広告の実装](#3-アプリへのadmob広告の実装)で必要になります。

### メディエーション作成

[AdMob管理画面でメディエーションを作成](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/AdMob管理画面でメディエーションを作成)ページを参考に作成してください。

## 2. AdMob SDKの導入

AdMob SDKの導入は、公式のマニュアルに沿って実施してください。<br>
参考: [AdMobの実装マニュアル](https://developers.google.com/admob/unity/quick-start?hl=ja)

## 3. アプリへのAdMob広告の実装

[AdMobの実装マニュアル](https://developers.google.com/admob/unity/quick-start?hl=ja)を参考に、アプリ側でAdMob広告の初期化・読み込み・表示を実装してください。

## 4. アドフリくんの連携

> [!WARNING]
> アドフリくんの連携は、iOSのみ対応しています。Androidは対象外です。

AdMobメディエーションにアドフリくんを連携する場合は、[[AdMobメディエーションでのアドフリくん連携方法]]のページを参考に、連携の設定を行ってください。
