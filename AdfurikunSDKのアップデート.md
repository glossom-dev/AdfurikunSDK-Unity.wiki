## <a id="sdk-update-android"></a> SDK アップデート (Android)

1, 予め、対象プロジェクト  Assets/Plugins/Android にある**AndroidManifest.xml**バックアップを取っておきます。 (各アドネットワークのSDKは、更新前に削除して下さい )  
<span style="color:red;">注意: AndroidManifest.xml unitypackage 読み込み時に上書きされます</span>  
 
2, アドフリくん管理画面でダウンロードした**adfurikunSDK_Unity_moviereward.zip**に同梱されている**adfurikunPlugins.unitypackage**を実行します。

<span style="color:red;">注意: アドフリくんをAndroidで動作させるために必須のライブラリをインポートし忘れないようにご注意ください</span><br>
<a href="対応バージョン・要件">対応バージョン・要件</a>

3, 対象プロジェクトの  Assets/Plugins/Android ディレクトリで、古いversionの  adfurikunMovieRewardSDKvx.x.aar / adfurikunMovieRewardSDKvx.x.aar.meta を削除します。
 
4, バックアップしたAndroidManifest.xmlから、開発者様側が追記した箇所を、新しい方  AndroidManifest.xml に補完してください。
  
## <a id="sdk-update-ios"></a> SDK アップデート (iOS)

1, Unityプロジェクト内の**Assets/Plugins/iOS**ディレクトリ内のアドフリくん関連のファイルを全て削除します。

2, アドフリくん管理画面で**adfurikunSDK_Unity_moviereward.zip**をダウンロードし、フォルダ内の**adfurikunPlugins.unitypackage**をダブルクリックしてUnityプロジェクトにimportします。

3, Unityのメニューバーより、Assets -> External Dependency Manager -> iOS Resolver -> Settings を開き、以下項目のチェックを外してOKを押して下さい。
- 「Add use_frameworks! to Podfile」 チェックを外す
- 「Always add the main target to Podfile」 チェックを外す

![Sdk Setting](images/setting/1-1-1.png)

## アドフリくんSDK 2.xから3.xにアップデートする場合
SDKコードがJavaScriptからC#に変わったため、アドフリくんSDK 3.0.0からのファイル名が変わりました。

そのため、Importされている2.xのファイルは一旦削除してからSDK 3.xを再度Importする必要があります。

削除対象になるファイルは下記のようになります。

/Assets/Plugins/Adfurikun/AdfurikunMovie*<br>
/Assets/Plugins/Androidの中にあるアドフリくん関連ファイル<br>
/Assets/Plugins/iOS/ADFMovie*<br>
