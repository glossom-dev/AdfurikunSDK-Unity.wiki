## Five

■導入手順<br>

① **AndroidManifest.xmlに記述を追加**<br>
以下の内容を追加します。

■ uses-permission

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

■ activity

```xml
 使用するactivityに下記を追加
 android:hardwareAccelerated="true"
```

##### ② ProGuardの設定

```groovy
-keep class com.five_corp.ad.**
```