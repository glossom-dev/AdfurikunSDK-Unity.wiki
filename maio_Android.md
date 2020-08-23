##Maio

■導入手順<br>

① **Maio SDKをアプリのプロジェクトへ導入**<br>
Maio SDKはAAR形式での配布なので、Android Studioへインポートして導入します。

1. Android Studioのメニューから [File] - [New] - [New Module] と選択して、モジュールの作成ダイアログを表示します。
2. [Import .JAR / .AAR Package] を選択して次へ進みます。
3. ファイル選択ダイアログが表示されるので、サンプルに同梱している「maio-X.Y.Z.aar」を選択して[Finish]を押下するとインポートが始まります。
4. インポート後、アプリのプロジェクト内に「maio-X.Y.Z」というモジュールが増えていることを確認してください。

② **AndroidManifest.xmlに記述を追加**<br>
以下の内容を追加します。

■ uses-permission
 
```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

■ activity
 
```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```


③ **ProGuardの設定**<br>
proguard-rules.proに以下の内容を追加します。

```pro
-keep interface jp.maio.sdk.android.**
-keep class jp.maio.sdk.android.** {*;}
-dontwarn jp.maio.sdk.android.**
```
