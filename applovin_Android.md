## Applovin

#### 利用可能な広告種類

- リワード広告
- インタースティシャル広告
- ネイティブ広告
- バナー広告

#### 配信条件に関して

- Applovinの動画広告は、現状 **Android 4.2 (API 17)** 以上の端末にのみ配信する設定になっております。こちらは動画リワード動画インタースティシャル・動画ネイティブに共通した仕様です。

#### 導入手順
[ADNW導入方法](https://git.gree-dev.net/ren-fujii/ADF_manual_Android/wiki/SDKの組み込み#2-adnetworkの導入-)既にこちらの方法で導入している場合は不要です。

##### ① Applovin SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

■ build.gradle

```groovy
repositories {
    jcenter()
}

dependencies {
    implementation 'com.applovin:applovin-sdk:9.13.4'
}
```

##### ② AndroidManifest.xmlに記述を追加 <a id="setting-permission"></a>

以下の内容を追加します。

■ meta-data

```xml
AdfurikunSDK最新バージョン3.0.0から、設定不要になりました
```

■ uses-permission

```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="18" />
```

- <span style="color:red;">uses-permission 内の他のSDKにて記述済の設定は省略して下さい。</span>

■ activity

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

##### ③ パッケージ名に関しての注意点 <a id="package_name"></a>

- アプリのパッケージ名が、管理画面側で登録したパッケージ名と一致していないとApplovin側の動画が配信できないので、必ず一致するようにしてください。
- なお、Applovin側の仕様において、パッケージ名の一致の確認の際に、小文字と大文字の区別はされておりません。

##### ④ ProGuardの設定

proguard-rules.proに以下の内容を追加します。

```
-keep interface com.applovin.sdk.**
-keep class com.applovin.** { *; }
-dontwarn com.applovin.**
```
