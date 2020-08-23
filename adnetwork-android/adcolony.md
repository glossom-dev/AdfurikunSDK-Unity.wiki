## AdColony

■注意点

<span style="color:red;">AdColonyの仕様上、インタースティシャル動画にて、動画をスキップした際もonFinishedPlayingが呼ばれるため、導入の際にはご確認ください。</span>  

■導入手順<br>

① **AndroidManifest.xmlに記述を追加**<br>
以下の内容を追加します。

■ uses-permission

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

■ Activity

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

<span style="color:red;">※ アプリのtargetSdkVersionが13以下の場合 、[screenSize] 指定を外してください。</span><br>

##### ② ProGuardの設定

```groovy
-keep class com.adcolony.sdk.** {*;}
-keepclassmembers class * { 
    @android.webkit.JavascriptInterface <methods>; 
}
-keepclassmembers class com.adcolony.sdk.ADCNative** { *; }

// targetSdkVersionが24以下の設定にしている場合は、以下の記述が必要です。
-dontwarn android.app.Activity
```
<span style="color:red;">※ [-keep class com.adcolony.sdk.** {*;}]が追加されています。</span>

③ **その他の制限**<br>
・アプリがメモリを32MB以上使用できる端末が必要です。それ未満となる古い端末では広告を再生できません。<br>
・Google Play Services  バージョン4.0以上が必要です。<br>