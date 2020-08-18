## 1-3-1. アドフリくんSDK 2.xから3.xにアップデートする場合
SDKコードがJavaScriptからC#に変わったため、アドフリくんSDK 3.0.0からのファイル名が変わりました。

そのため、Importされている2.xのファイルは一旦削除してからSDK 3.xを再度Importする必要があります。

削除対象になるファイルは下記のようになります。

/Assets/Plugins/Adfurikun/AdfurikunMovie*<br>
/Assets/Plugins/Androidの中にあるアドフリくん関連ファイル<br>
/Assets/Plugins/iOS/ADFMovie*<br>


## <a id="sdk-update-android"></a>1-3-2. SDK アップデート (Android)

① 予め、対象プロジェクト  Assets/Plugins/Android にある**AndroidManifest.xml**バックアップを取っておきます。 (各アドネットワークのSDKは、更新前に削除して下さい )  
<span style="color:red;">注意: AndroidManifest.xml unitypackage 読み込み時に上書きされます</span>  
 
② アドフリくん管理画面でダウンロードした**adfurikunSDK_Unity_moviereward_X_Y_Z.zip**に同梱されている**adfurikunPlugins_XYZ.unitypackage**を実行します。

<span style="color:red;">注意: アドフリくんをAndroidで動作させるために必須のライブラリをインポートし忘れないようにご注意ください</span><br>
[対応バージョン・要件](/requirements.md)

③ 対象プロジェクトの  Assets/Plugins/Android ディレクトリで、古いversionの  adfurikunMovieRewardSDKvx.x.jar / adfurikunMovieRewardSDKvx.x.jar.meta を削除します。
 
④ バックアップしたAndroidManifest.xmlから、開発者様側が追記した箇所を、新しい方  AndroidManifest.xml に補完してください。
  
![Sdk Setting](../images/setting/1-5-1.png)
  
## <a id="sdk-update-ios"></a>1-3-3. SDK アップデート (iOS)

① Unityプロジェクト内の**Assets/Plugins/iOS**ディレクトリ内で、ファイル名が「**ADF**」で始まるファイルを全て削除します。（ADFMovieReward.frameworkも削除します）

② Unityプロジェクト内の**Assets/Plugins/iOS/adnetworks**ディレクトリ内のファイルを全て削除します。

③ アドフリくん管理画面でダウンロードした**adfurikunSDK_Unity_moviereward_X_Y_Z.zip**に同梱されている**adfurikunPlugins_XYZ.unitypackage**を対象プロジェクトの親ディレクトリにコピーして実行します。
