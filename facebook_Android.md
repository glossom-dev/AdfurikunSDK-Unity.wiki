## Facebook Audience Network

#### 利用可能な広告種類

- リワード広告
- インタースティシャル広告
- ネイティブ広告
- レクタングル広告
- バナー広告

#### 導入手順

公式手順
https://developers.facebook.com/docs/audience-network/android?locale=ja_JP

##### ① Facebook Audience Network SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

```groovy
repositories {
    jcenter()
}

dependencies {
    implementation 'com.facebook.android:audience-network-sdk:5.11.0'
}
```

##### ② AndroidManifest.xmlに記述を追加 <a id="setting-permission"></a>

以下の内容を追加します。

■ uses-permission

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

■ activity

```
AAR内で定義されていますので、実行時にマージされて有効になります。
```

##### ③ ProGuardの設定

```
-keep class com.facebook.ads.** { *; }
```
