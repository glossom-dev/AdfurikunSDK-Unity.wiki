## SDKの導入

<span style="color:red;">＊アドフリくんUnity SDKは[External Dependency Manager for Unity](https://github.com/googlesamples/unity-jar-resolver#external-dependency-manager-for-unity)を利用しています。利用しない組み込み方法をご希望の際は問い合わせお願いします。</span><br>

1, アドフリくんを導入する既存のUnityプロジェクトを開きます。  

2, アドフリくん管理画面 の「ダウンロード」タブから**adfurikunSDK_Unity_moviereward.zip**をダウンロードします。  

3, adfurikunPlugins.unitypackageをダブルクリックしてUnityにSDKをインポートします。

4, [こちら](https://github.com/glossom-dev/AdfurikunSDK-Unity/tags)のgithubリポジトリから最新の「AdfurikunDependencies.xml」ファイルをダウンロードし、プロジェクト内の既存の「Assets/Editor/AdfurikunDependencies.xml」ファイルと入れ替えます。また、iOSの場合には「Assets/Editor/AdfurikunMovieRewardPostProcess.cs」ファイルを参考にしてPostProcessファイルを作成してください。
    <br>（アドフリくんUnity SDK内部で利用するアドフリくんiOS/Android SDKを更新する為に必要な作業です。詳細については[こちら](SDKの更新)をご参考下さい）

5, OS毎に必要な設定を行います。
- Androidの場合
  - External Dependency Managerを利用した、Android関連ライブラリを取得するために、AutoーResolutionを活性化する必要があります。
    - Assets -> External Dependency Manager -> Android Resolver -> Settings -> Enable Auto-Resolutionをチェック
- iOSの場合
  - [CocoaPods](https://cocoapods.org) 1.14.2バージョン以上が必要になります。
  - Unityのメニューバーより、Assets -> External Dependency Manager -> iOS Resolver -> Settings を開き、以下項目のチェックを外してOKを押して下さい。
    - 「Add use_frameworks! to Podfile」 チェックする
    - 「Link frameworks statically」 チェックする
    - 「Always add the main target to Podfile」 チェックを外す
    
![Sdk Setting](images/setting/1-1-1.png)

6, 導入するアドネットワークの指定を行います。詳細については[こちら](SDKの更新#アドフリくん-iosandroid-sdk及びアドネットワークsdk-更新方法)をご参考下さい。

7, 広告を表示するSceneにGame Objectを作成します。

![Sdk Setting](images/setting/1-1-2.png)
 
8, 作成したGame Objectを選択し、Add Componentメニューから表示する広告種類に合わせてScriptを追加します。

広告タイプ | Script
:--- | :---
動画リワード | AdfurikunMovieRewardUtility
インタースティシャル | AdfurikunInterstitialUtility
ネイティブ | AdfurikunNativeAdViewUtility
レクタングル | AdfurikunRectangleUtility
バナー | AdfurikunBannerUtility
アプリ起動時広告|AdfurikunAppOpenAdUtility


![Sdk Setting](images/setting/1-1-2-2.png)

9, config 「iPhone App ID」「Android App ID」に広告枠IDを入力します。

![Sdk Setting](images/setting/1-1-3.png) 


## AndroidのGradle関連に関する注意

Unityプラットホームバージョン毎にGradle方式及び中身が変わるため、パッケージのGradle関連ファイルを使うと、ビルドエラーが発生する場合があります。<br>
ビルドエラーが発生した時、[[Gradleビルド形式導入について]]を参考して、手動で導入して下さい。
