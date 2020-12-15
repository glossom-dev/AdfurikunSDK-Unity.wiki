## Pangle

#### 利用可能な広告種類

- リワード広告
- インタースティシャル広告
- ネイティブ広告

#### 導入手順

##### ① Pangle SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

```
dependencies {
    implementation files('libs/pangle-sdk-3.1.7.5.aar')
}
```

##### ② AndroidManifest.xmlに記述を追加

以下の内容を追加します。

■ uses-permission

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

■ activity

```
AAR内で定義されていますので、実行時にマージされて有効になります。
```

■ provider
```
<provider
    android:name="com.bytedance.sdk.openadsdk.multipro.TTMultiProvider"
    android:authorities="${applicationId}.TTMultiProvider"
    android:exported="false" />
```

##### ③ ProGuardの設定

proguard-rules.proに以下の内容を追加します。

```
-keep public class com.bytedance.sdk.openadsdk.*{ public *; }
```
