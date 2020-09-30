## Five

#### 利用可能な広告種類

- リワード広告
- インタースティシャル広告
- ネイティブ広告

#### 導入手順

##### ① Five SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

```
dependencies {
    implementation files('libs/fivead-20200824.jar')
}
```

##### ② AndroidManifest.xmlに記述を追加

以下の内容を追加します。

■ uses-permission

```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

- <span style="color:red;">uses-permission 内の他のSDKにて記述済の設定は省略して下さい。</span>

■ activity

使用するactivityに下記を追加

```xml
<activity android:hardwareAccelerated="true">
...
</activity>
```

##### ③ ProGuardの設定

proguard-rules.proに以下の内容を追加します。

```
-keep class com.five_corp.ad.** { *; }
```
