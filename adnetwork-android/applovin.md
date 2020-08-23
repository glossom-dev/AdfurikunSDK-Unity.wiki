##Applovin

■導入手順<br>

 ① **AndroidManifest.xmlに記述を追加**<br>
 以下の内容を追加します。

  ■ meta-data

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

■ uses-permission

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

<a id="applovin-config-changes"></a>
■ activity

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```  
<a id="package_name"></a>②<b>パッケージ名に関しての注意点</b><br> アプリのパッケージ名が、管理画面側で登録したパッケージ名と一致していないとApplovin側の動画が配信できないので、必ず一致するようにしてください。<br> なお、Applovin側の仕様において、パッケージ名の一致の確認の際に、小文字と大文字の区別はされておりません。<br>

##### ③ ProGuardの設定

```groovy
-keep interface com.applovin.sdk.**
-keep class com.applovin.** { *; }
-dontwarn com.applovin.**
```

### 配信条件に関して

Applovinの動画広告は、現状 **Android 4.2** 以上の端末にのみ配信する設定になっております。こちらは動画リワード・動画インタースティシャル・動画ネイティブに共通した仕様です。
