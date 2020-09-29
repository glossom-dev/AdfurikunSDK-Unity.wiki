## MoPub

#### 利用可能な広告種類

- リワード広告
- インタースティシャル広告
- ネイティブ広告
- レクタングル広告
- バナー広告

#### 導入手順

公式手順
https://developers.mopub.com/publishers/android/integrate/

##### ① MoPub SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

```groovy
repositories {
    jcenter()
    maven { url "https://s3.amazonaws.com/moat-sdk-builds" }
}

dependencies {
    implementation ('com.mopub:mopub-sdk:5.13.1@aar') { // AndroidXで使う場合
    implementation ('com.mopub:mopub-sdk:5.8.0@aar') {  // レガシーなSupport Libraryで使う場合
        transitive = true
        exclude module: 'libAvid-mopub'
        exclude module: 'moat-mobile-app-kit'
    }
}
```

- <span style="color:red;">AndroidXに基づく依存関係を含まれているため、レガシーなSupport Libraryで使う場合は5.8.0以下のバージョンを利用してください。</span>

##### ② AndroidManifest.xmlに記述を追加 <a id="setting-permission"></a>

以下の内容を追加します。

■ uses-permission
```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

■ activity<br>
・バージョン5.8.0以下を導入する時に定義する必要があります。
```
<activity
    android:name="com.mopub.mobileads.MoPubActivity"
    android:configChanges="keyboardHidden|orientation|screenSize"
    android:theme="@android:style/Theme.Black.NoTitleBar.Fullscreen"/>
<activity
    android:name="com.mopub.mobileads.MraidActivity"
    android:configChanges="keyboardHidden|orientation|screenSize"
    android:theme="@android:style/Theme.Black.NoTitleBar.Fullscreen"/>
<activity
    android:name="com.mopub.common.MoPubBrowser"
    android:configChanges="keyboardHidden|orientation|screenSize"/>
<activity
    android:name="com.mopub.mobileads.MraidVideoPlayerActivity"
    android:configChanges="keyboardHidden|orientation|screenSize"
    android:theme="@android:style/Theme.Black.NoTitleBar.Fullscreen"/>
<activity
    android:name="com.mopub.mobileads.RewardedMraidActivity"
    android:configChanges="keyboardHidden|orientation|screenSize"
    android:theme="@android:style/Theme.Black.NoTitleBar.Fullscreen"/>
```

##### ③ ProGuardの設定

```
# Keep public classes and methods.
-keepclassmembers class com.mopub.** { public *; }
-keep public class com.mopub.**
-keep public class android.webkit.JavascriptInterface {}

# Explicitly keep any custom event classes in any package.
-keep class * extends com.mopub.mobileads.CustomEventBanner {}
-keep class * extends com.mopub.mobileads.CustomEventInterstitial {}
-keep class * extends com.mopub.mobileads.CustomEventRewardedAd {}
-keep class * extends com.mopub.nativeads.CustomEventNative {}

# Keep methods that are accessed via reflection
-keepclassmembers class ** { @com.mopub.common.util.ReflectionTarget *; }
```
