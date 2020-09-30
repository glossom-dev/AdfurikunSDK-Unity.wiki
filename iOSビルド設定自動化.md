## iOSビルド設定自動化

バージョン2.0より、Xcodeのビルド設定（標準フレームワーク / Other Linker Flags 等）の追加作業を自動化する**AdfurikunMovieRewardPostProcess**クラスが、パッケージの**Assets/Editor**ディレクトリに 同梱されています。こちらのスクリプトをご利用になることで、ビルド後のXcodeでの追加作業が不要になります。

デフォルトでは**全アドネットワークの追加設定が有効**になっていますが、導入されるアドネットワークに応じて、Unityでのビルド前に①スクリプト内のフラグの変更と②アドネットワークSDKの削除をお願いいたします。

#### ①スクリプト内のフラグの変更

![Sdk Setting](images/setting/1-7-1.png)

```cs
//Xcode7以上 + iOS9 SDK以上で開発か?(端末 OSバージョン 無関係)
private static bool is_iOS9orOver = false;

//各アドネットワークが依存する標準フレームワークをリンクするかどうか
//利用しないアドネットワークに関してはfalseを指定してください
private static bool use_AppLovin = true; //AppLovinを有効にしたい場合はtrue
private static bool use_AdColony = true; //AdColonyを有効にしたい場合はtrue
private static bool use_UnityAds = true; //UnityAdsを有効にしたい場合はtrue
private static bool use_Maio = true; //Maioを有効にしたい場合はtrue
private static bool use_Tapjoy = true; //Tapjoyを有効にしたい場合はtrue
private static bool use_Vungle = true; //Vungleを有効にしたい場合はtrue
private static bool use_Five = true; //Fiveを有効にしたい場合はtrue
private static bool use_Nend = true; //nendを有効にしたい場合はtrue
private static bool use_Afio = true; //AfiOを有効にしたい場合はtrue
private static bool use_Pangle = true; //Pangleを有効にしたい場合はtrue
private static bool use_AdMob = true; //AdMobを有効にしたい場合はtrue
```

#### ②アドネットワークSDKの削除

バージョン2.10より、弊社が提供するunitypackageに各社のアドネットワークSDKも含まれていますので、①のスクリプト変更を行う場合は、合わせてアドネットワークのSDKを削除してください。<br>
アドネットワークSDKのパスは**Assets/Plugins/iOS/adnetworks**にあります。
