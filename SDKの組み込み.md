## 1-1. SDK導入方法

<span style="color:red;">＊アドフリくんUnity SDKは[External Dependency Manager for Unity](https://github.com/googlesamples/unity-jar-resolver#external-dependency-manager-for-unity)を利用しています。利用しない組み込み方法をご希望の際は問い合わせお願いします。</span><br>

1, アドフリくんを導入する既存のUnityプロジェクトを開きます。  

2, アドフリくん管理画面 の「ダウンロード」タブから**adfurikunSDK_Unity_moviereward.zip**をダウンロードします。  

3, adfurikunPlugins.unitypackageをダブルクリックしてUnityにSDKをインポートします。

4, [こちら](https://github.com/glossom-dev/AdfurikunSDK-Unity/tags)のgithubリポジトリから最新の「AdfurikunDependencies.xml」ファイルをダウンロードし、プロジェクト内の既存の「Assets/Editor/AdfurikunDependencies.xml」ファイルと入れ替えます。
    <br>（アドフリくんUnity SDK内部で利用するアドフリくんiOS/Android SDKを更新する為に必要な作業です。詳細については[こちら](https://github.com/glossom-dev/AdfurikunSDK-Unity/wiki/AdfurikunSDKのアップデート#adfurikun-iosandroid-sdk及びアドネットワークsdk-更新方法)をご参考下さい）

5, OS毎に必要な設定を行います。
- Androidの場合
  - External Dependency Managerを利用した、Android関連ライブラリを取得するために、AutoーResolutionを活性化する必要があります。
    - Assets -> External Dependency Manager -> Android Resolver -> Settings -> Enable Auto-Resolutionをチェック
  - [注意] アドフリくんをAndroidで動作させるために必須のライブラリをインポートし忘れないようにご注意ください
    - [対応バージョン・要件](対応バージョン・要件)
- iOSの場合
  - [CocoaPods](https://cocoapods.org) 1.10.2バージョン以上が必要になります。
  - Unityのメニューバーより、Assets -> External Dependency Manager -> iOS Resolver -> Settings を開き、以下項目のチェックを外してOKを押して下さい。
    - 「Add use_frameworks! to Podfile」 チェックを外す
    - 「Always add the main target to Podfile」 チェックを外す
    
    ![Sdk Setting](images/setting/1-1-1.png)

6, 広告を表示するSceneにGame Objectを作成します。

![Sdk Setting](images/setting/1-1-2.png)
 
7, 作成たGame Objectを選択し、Add Componentメニューから表示する広告種類に合わせてScriptを追加します。

広告タイプ | Script
:--- | :---
動画Reward | AdfurikunMovieRewardUtility
動画&静止画Interstitial | AdfurikunInterstitialUtility
動画&静止画Native | AdfurikunNativeAdViewUtility
静止画Rectangle | AdfurikunRectangleUtility
静止画Banner | AdfurikunBannerUtility

![Sdk Setting](images/setting/1-1-2-2.png)

8, config 「iPhone App ID」「Android App ID」に広告枠IDを入力します。

![Sdk Setting](images/setting/1-1-3.png) 

## <a id="about-unitypackage"></a>1-1-2. unitypackage 違いについて

#### <span style="color:green;">Google Play services SDK同梱版</span>

**adfurikunPlugin_googlelib/adfurikunPlugins_[version].unitypackage**
  
Google Play services SDKをインクルードした動画リワード Unity版です。こちらを使用すると、広告用デバイスIDとしてAndroid広告ID(Google Advertising ID)を取得します。
動画リワード Unity版 サンプル こちらに準拠しています。  
  
※「Google Play デベロッパー プログラム ポリシー」に基づいた広告ID 使用をします。  
  https://play.google.com/intl/ALL_jp/about/developer-content-policy.html  
  
#### <span style="color:green;">Google Play services SDK無し版</span>

**adfurikunPlugin_nogooglelib/adfurikunPlugins_[version].unitypackage**
    
既にGoogle Play services SDKを導入したアプリを開発していて、新たに動画リワード SDKを導入する際にこちらをご利用ください。 Google Play services SDKが既に対象のプロジェクトに導入されて いれ 、アドフリくんはAndroid広告ID(Google Advertising ID)を取得します。

## インポートに関する注意

### インポート時のエラーについて

Macで開発する場合、初回インポート時にTapjoyのリソースに関して以下のようなエラーが出力される可能性がありますが、ビルドまたはエクスポートに影響を及ぼすものではございません。ログをClearして開発を続けていただくか、エラーを出力しているリソースをMacで一度保存し直していただくとエラーが出力されなくなります。

![import error](images/setting/1-1-4.png)


## AndroidのGradle関連に関する注意

Unityプラットホームバージョン毎にGradle方式及び中身が変わるため、パッケージのGradle関連ファイルを使うと、ビルドエラーが発生する場合があります。<br>
ビルドエラーが発生した時、[[Gradleビルド方式に変更]]を参考して、手動で導入して下さい。
