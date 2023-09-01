## SDKの導入

<span style="color:red;">＊アドフリくんUnity SDKは[External Dependency Manager for Unity](https://github.com/googlesamples/unity-jar-resolver#external-dependency-manager-for-unity)を利用しています。利用しない組み込み方法をご希望の際は問い合わせお願いします。</span><br>

1, アドフリくんを導入する既存のUnityプロジェクトを開きます。  

2, アドフリくん管理画面 の「ダウンロード」タブから**adfurikunSDK_Unity_moviereward.zip**をダウンロードします。  

3, adfurikunPlugins.unitypackageをダブルクリックしてUnityにSDKをインポートします。   

4, OS毎に必要な設定を行います。
- Androidの場合
  - External Dependency Managerを利用した、Android関連ライブラリを取得するために、AutoーResolutionを活性化する必要があります。
    - Assets -> External Dependency Manager -> Android Resolver -> Settings -> Enable Auto-Resolutionをチェック
  - [注意] アドフリくんをAndroidで動作させるために必須のライブラリをインポートし忘れないようにご注意ください
    - [対応バージョン・要件](対応バージョン・要件)
- iOSの場合
  - [CocoaPods](https://cocoapods.org) 1.11.2バージョン以上が必要になります。
  - Unityのメニューバーより、Assets -> External Dependency Manager -> iOS Resolver -> Settings を開き、以下項目のチェックを外してOKを押して下さい。
    - 「Add use_frameworks! to Podfile」 チェックを外す
    - 「Always add the main target to Podfile」 チェックを外す
    
    ![Sdk Setting](images/setting/1-1-1.png)

5, 広告を表示するSceneにGame Objectを作成します。

![Sdk Setting](images/setting/1-1-2.png)
 
6, 作成たGame Objectを選択し、Add Componentメニューから表示する広告種類に合わせてScriptを追加します。

広告タイプ | Script
:--- | :---
動画リワード | AdfurikunMovieRewardUtility
インタースティシャル | AdfurikunInterstitialUtility
ネイティブ | AdfurikunNativeAdViewUtility
レクタングル | AdfurikunRectangleUtility
バナー | AdfurikunBannerUtility

![Sdk Setting](images/setting/1-1-2-2.png)

7, config 「iPhone App ID」「Android App ID」に広告枠IDを入力します。

![Sdk Setting](images/setting/1-1-3.png) 


## AndroidのGradle関連に関する注意

Unityプラットホームバージョン毎にGradle方式及び中身が変わるため、パッケージのGradle関連ファイルを使うと、ビルドエラーが発生する場合があります。<br>
ビルドエラーが発生した時、[[Gradleビルド形式導入について]]を参考して、手動で導入して下さい。
