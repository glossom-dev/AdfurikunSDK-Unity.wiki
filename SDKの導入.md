## SDKの導入

> [!NOTE]
> アドフリくん Unity SDK は [External Dependency Manager for Unity](https://github.com/googlesamples/unity-jar-resolver#external-dependency-manager-for-unity) を利用しています。<br>
> 利用しない導入方法をご希望の際は問い合わせお願いします。

1. アドフリくんを導入する Unity プロジェクトを開きます。 
2. アドフリくん管理画面の[ダウンロードページ](https://adfurikun.jp/adfurikun/download)から`adfurikunSDK_Unity_moviereward_{バージョン番号}.zip`をダウンロードしてください。 
3. ダウンロードした zip を解凍し、`adfurikunPlugin_googlelib/adfurikunPlugins.unitypackage`を実行し、プロジェクトに SDK をインポートします。
4. [こちら](https://github.com/glossom-dev/AdfurikunSDK-Unity/tags)の github リポジトリから最新バージョンの zip をダウンロードします。 
5. ダウンロードした zip を解凍し、格納されている`AdfurikunDependencies.xml`を、プロジェクト内の既存の`Assets/Editor/AdfurikunDependencies.xml`と入れ替えます。
   - (iOSの場合のみ)`Assets/Editor/AdfurikunMovieRewardPostProcess.cs`ファイルを参考にして、PostProcess ファイルを作成してください。
   - アドフリくんUnity SDK内部で利用するアドフリくんiOS/Android SDKを更新する為に必要な作業です。詳細については[こちら](SDKの更新)をご参照下さい。
6. OS毎に必要な設定を行います。
   - Androidの場合
     - External Dependency Managerを利用した、Android関連ライブラリを取得するために、Auto-Resolutionを活性化する必要があります。
       - Assets -> External Dependency Manager -> Android Resolver -> Settings -> Enable Auto-Resolutionをチェック
   - iOSの場合
     - [CocoaPods](https://cocoapods.org) 1.14.2バージョン以上が必要になります。
       - Unityのメニューバーより、Assets -> External Dependency Manager -> iOS Resolver -> Settings を開き、以下項目のチェックを外してOKを押して下さい。
         - 「Add use_frameworks! to Podfile」 チェックする
         - 「Link frameworks statically」 チェックする
         - 「Always add the main target to Podfile」 チェックを外す
    
![Sdk Setting](images/setting/1-1-1.png)

7. 導入するアドネットワークの指定を行います。詳細については[こちら](SDKの更新#アドフリくん-iosandroid-sdk及びアドネットワークsdk-更新方法)をご参考下さい。
8. 広告を表示するSceneにGame Objectを作成します。

![Sdk Setting](images/setting/1-1-2.png)
 
9. 作成したGame Objectを選択し、Add Componentメニューから表示する広告種類に合わせてScriptを追加します。

広告タイプ | Script
:--- | :---
動画リワード | AdfurikunMovieRewardUtility
インタースティシャル | AdfurikunInterstitialUtility
ネイティブ | AdfurikunNativeAdViewUtility
レクタングル | AdfurikunRectangleUtility
バナー | AdfurikunBannerUtility
アプリ起動時広告|AdfurikunAppOpenAdUtility

![Sdk Setting](images/setting/1-1-2-2.png)

10. Config 「iPhone App ID」「Android App ID」に広告枠IDを入力します。

![Sdk Setting](images/setting/1-1-3.png) 
