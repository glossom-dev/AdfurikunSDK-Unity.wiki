## Nend

#### 利用可能な広告種類

- リワード広告
- インタースティシャル広告
- ネイティブ広告

#### 導入手順

公式手順
https://github.com/fan-ADN/nendSDK-Android/wiki/SDK%E3%81%AE%E7%B5%84%E3%81%BF%E8%BE%BC%E3%81%BF%E6%96%B9%E6%B3%95

##### ① Nend SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

■ build.gradle

```groovy
repositories {
    jcenter()
}

dependencies {
    implementation 'net.nend.android:nend-sdk:6.0.1'
}
```

##### ② ProGuardの設定

proguard-rules.proに以下の内容を追加します。

```
-keep class net.nend.android.** { *; }
-dontwarn net.nend.android.**
```

#### その他

- 開発環境はAndroid Studioのみサポートしております。Eclipseでの開発はサポートしておりません。

#### 実装に関しての注意点

- <span style="color:red;">Nendをご利用される場合、Nend SDKのminSdkVersionが14のため、OS4.0.0未満の端末ではアプリをご利用できなくなりますので、ご確認ください。</span>
- <span style="color:red;">targetSdkVersionを 27 以上で設定されている場合で、Nend SDK 4.0.1 以下を使用している場合に、Android 0S 8でクラッシュする問題があります。</span>
- <span style="color:red;">targetSdkVersionを 27 以上で設定されている場合は、Nend SDK 4.0.3 以上をご使用ください。</span>
