##Vungle

■導入手順<br>

① **AndroidManifest.xmlに記述を追加**<br>
以下の内容を追加します。

■ uses-permission

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

■ activity

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

##### ② ProGuardの設定

```groovy
-keep class com.vungle.** { *; }
-keep class javax.inject.*
-keep class dagger.*
-keepattributes *Annotation*
-keepattributes Signature
-dontwarn com.vungle.publisher.**
```

### その他のライブラリ

Vungleの動画広告は、下記ライブラリが必要となります。<br>
既にアプリに下記ライプラリが含まれている場合には、必要ありません。<br><br>
<b>adapter-rxjava-2.2.0.jar</b><br>
<b>converter-gson-2.2.0.jar</b><br>
<b>dagger-2.7.jar</b><br>
<b>eventbus-2.2.1.jar</b><br>
<b>gson-2.7.jar</b><br>
<b>javax.inject-1.jar</b><br>
<b>okhttp-3.6.0.jar</b><br>
<b>okio-1.11.0.jar</b><br>
<b>retrofit-2.2.0.jar</b><br>
<b>rxjava-1.2.0.jar</b><br>