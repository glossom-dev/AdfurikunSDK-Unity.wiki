## Maio

#### 利用可能な広告種類

- リワード広告
- インタースティシャル広告

#### 導入手順

公式手順
https://github.com/imobile-maio/maio-Android-SDK

##### ① Maio SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

■ build.gradle

```groovy
repositories {
    maven {url "https://imobile-maio.github.io/maven" }
}

dependencies {
    implementation 'com.maio:android-sdk:1.1.11@aar'
}
```

##### ② AndroidManifest.xmlに記述を追加

以下の内容を追加します。

■ uses-permission

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

- <span style="color:red;">uses-permission 内の他のSDKにて記述済の設定は省略して下さい。</span>

■ activity

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

##### ③ ProGuardの設定

proguard-rules.proに以下の内容を追加します。

```
-keep class jp.maio.** { *; }
-keep interface jp.maio.** { *; }
-dontwarn jp.maio.**
```
