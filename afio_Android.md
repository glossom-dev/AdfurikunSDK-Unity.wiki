##AfiO

■導入手順<br>

① **AfiO SDKをアプリのプロジェクトへ導入**<br>
SDKをアプリの[libs]フォルダへコピーします。

<a id="setting-permission"></a>② **AndroidManifest.xmlに記述を追加**<br>
以下の内容を追加します。

■ uses-permission
 
```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

■ activity
 
```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

② **ライブラリの追加**<br>
Assets/Plugins/Android/libs フォルダーに下記ライブラリを追加してください。  

- appcompat-v7-x.x.x.aar
- constraint-layout-x.x.x.aar

③ **ProGuardの設定**<br>
proguard-rules.proに以下の内容を追加します。

```pro
-keep class com.amoad.** { *; }
-keep interface com.amoad.** { *; }
-dontwarn com.amoad.**
```