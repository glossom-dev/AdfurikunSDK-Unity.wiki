## AdMob

■導入手順<br>

① **AdMob SDKをアプリのプロジェクトへ導入**<br>
SDKをアプリの[libs]フォルダへコピーします。

<a id="setting-permission"></a>② **AndroidManifest.xmlに記述を追加**<br>
以下の内容を追加します。

■ uses-permission
 
```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

■ activity
 
```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

② **ライブラリの追加**<br>
Assets/Plugins/Android/libs フォルダーに下記ライブラリを追加してください。  

- play-services-ads-17.2.0.aar
- play-services-ads-base-17.2.0.aar
- play-services-ads-lite-17.2.0.aar
- play-services-basement-16.0.1.aar

③ **ProGuardの設定**<br>
proguard-rules.proに以下の内容を追加します。

```pro
-keep class com.google.ads.** { *; }
-keep class com.google.android.gms.ads.** { *; }
```

#### 注意点

<span style="color:red;">「play-services-ads」のバージョンを17.2.0以上から提供するため、すでに導入している「play-services-ads」が下位バージョンの場合はアップデータする必要があります。</span>