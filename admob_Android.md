## AdMob

#### 利用可能な広告種類

- リワード広告
- インタースティシャル広告
- ネイティブ広告
- レクタングル広告
- バナー広告

#### 注意点

<span style="color:red;">「play-services-ads」のバージョンを17.2.0以上から提供するため、すでに導入している「play-services-ads」が下位バージョンの場合はアップデータする必要があります。</span>

#### 導入手順

公式手順
https://developers.google.com/admob/android/quick-start?hl=ja

##### ① AdMob SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

```groovy
repositories {
    jcenter()
}

dependencies {
    implementation 'com.google.android.gms:play-services-ads:19.5.0'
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
-keep class com.google.ads.** { *; }
-keep class com.google.android.gms.ads.** { *; }
```
