## UnityAds

#### 利用可能な広告種類

- リワード広告
- インタースティシャル広告
- バナー広告

#### 導入手順

公式手順
https://github.com/Unity-Technologies/unity-ads-android/wiki/sdk_android_integration_guide

##### ① UnityAds SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

```groovy
repositories {
    jcenter()
}

dependencies {
    implementation 'com.unity3d.ads:unity-ads:3.4.8'
}
```

##### ② AndroidManifest.xmlに記述を追加 <a id="setting-permission"></a>

以下の内容を追加します。

■ uses-permission

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

- <span style="color:red;">2.11.1より前のバージョンのマニュアルに記載してある"WRITE_EXTERNAL_STORAGE"は不要のため、削除しました</span>
- <span style="color:red;">uses-permission 内の他のSDKにて記述済の設定は省略して下さい。</span>

■ activity

```
AAR内で定義されていますので、実行時にマージされて有効になります。
```

##### ③ ProGuardの設定

```
AARに含まれています。
```
