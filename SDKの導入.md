## SDKの導入

> [!NOTE]
> アドフリくん Unity SDK は [External Dependency Manager for Unity](https://github.com/googlesamples/unity-jar-resolver#external-dependency-manager-for-unity) を利用しています。<br>
> **バージョン 1.2.187 以上**が必要です。<br>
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
     - Unityのメニューバーより、Assets -> External Dependency Manager -> iOS Resolver -> Settings を開き、「Swift Package Manager Enabled」がONになっている事を確認してOKを押して下さい。

7. 導入するアドネットワークの指定を行います。詳細については[SDKの更新ページ](SDKの更新#adfurikundependenciesxml-の内容について)にあるアドフリくん iOS・Android SDK及びアドネットワークSDK 更新方法をご参考下さい。

8. (Androidの場合のみ) アプリ側でProGuardを使用する場合は、ProGuardの設定を行います。
   - [AndroidのProGuardの設定](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/ProGuardの設定)に記載されている内容を、プロジェクト内の`Assets/Plugins/Android/proguard-user.txt`に設定してください。