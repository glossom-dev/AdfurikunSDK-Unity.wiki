## Gradleビルド方式導入について(Android)

　<span style="color:red;">＊Unity 2019.3.1〜Unity 2019.3.6までbuild.gradleが反映できない問題があるので、Unity 2019.3.7以上を利用する必要があります。</span><br>
　<span style="color:red;">＊Pangle SDK 3.4.1.1以上　または　MoPub SDK 5.16.0以上を導入する時、「com.android.tools.build:gradle」のバージョンを「3.4.0」→「3.4.3」に更新する必要があります。</span>

### 1. カスタムのbuild.gradleテンプレートを生成
「Assets/Plugins/Android/mainTemplate.gradle」を
メニュー「File -> Build Settings -> Player Settings 」から以下の画面を開き、赤い枠の様に設定

#### ●古いUnityVersion
![template](images/setting/enable-gradle-template.png)

#### ●新しいUnityVersion
![template](images/setting/new-enable-gradle-template.png)

### 2. 生成されたカスタムのbuild.gradleテンプレートに導入ライブラリを追記<br>

#### ●古いUnityVersion
① アドネットワークを設定(mainTemplate.gradle)<br>
```xml
allprojects {
    repositories {**ARTIFACTORYREPOSITORY**
        google()
        jcenter()
        flatDir {
            dirs 'libs'
        }
        // 各アドネットワーク用MavenURL
        maven {url "https://jitpack.io" }                                               // Vungle
        maven {url "https://adcolony.bintray.com/AdColony" }                            // AdColony
        maven {url "https://imobile-maio.github.io/maven" }                             // Maio
        maven {url "http://fan-adn.github.io/nendSDK-Android-lib/library" }             // Nend
        maven {url 'https://github.com/amoad/amoad-android-sdk-maven/raw/master/' }     // Afio
    }
}

dependencies {
    // 各アドネットワーク追記
    implementation 'com.adcolony:sdk:x.x.x'                             // AdColony
    implementation 'com.applovin:applovin-sdk:x.x.x'                    // AppLovin
    implementation 'com.unity3d.ads:unity-ads:x.x.x'                    // UnityAds
    implementation 'com.amoad:amoad-sdk:x.x.x'                          // Afio
    implementation 'com.maio:android-sdk:x.x.x@aar'                     // Maio
    implementation 'net.nend.android:nend-sdk:x.x.x'                    // Nend
    implementation 'com.tapjoy:tapjoy-android-sdk:x.x.x'                // Tapjoy
    implementation 'com.github.vungle:vungle-android-sdk:x.x.x'         // Vungle
    implementation 'com.facebook.android:audience-network-sdk:x.x.x'    // Fan
**DEPS**}
```
アドフリくんサンプルの「../AdfurikunSample_unity/Assets/Plugins/Android/mainTemplate_unity_low_version_only.gradle」を参考下さい。

② サポートライブラリを設定(mainTemplate.gradle)<br>
```xml
dependencies {
    // AndroidXライブラリ
    implementation 'androidx.annotation:annotation:x.x.x'
    implementation 'androidx.recyclerview:recyclerview:x.x.x'
    implementation 'androidx.appcompat:appcompat:x.x.x'
    implementation 'androidx.legacy:legacy-support-v4:x.x.x'
    implementation "androidx.constraintlayout:constraintlayout:x.x.x"
    // GoogleServiceAds
    implementation 'com.google.android.gms:play-services-ads:x.x.x'
    // Kotlin
    implementation 'org.jetbrains.kotlin:kotlin-stdlib:x.x.x'
**DEPS**}

// プロジェクトでandroidxライブラリを使用する設定
([rootProject] + (rootProject.subprojects as List)).each {
    ext {
        it.setProperty("android.useAndroidX", true)
        it.setProperty("android.enableJetifier", true)
    }
}
```
アドフリくんサンプルの「../AdfurikunSample_unity/Assets/Plugins/Android/mainTemplate_unity_low_version_only.gradle」を参考下さい。

#### ●新しいUnityVersion
① アドネットワークのMavenURLを設定(baseProjectTemplate.gradle)<br>
```xml
allprojects {
    repositories {**ARTIFACTORYREPOSITORY**
        google()
        jcenter()
        flatDir {
            dirs 'libs'
        }
        // 各アドネットワーク用MavenURL
        maven {url "https://jitpack.io" }                                               // Vungle
        maven {url "https://adcolony.bintray.com/AdColony" }                            // AdColony
        maven {url "https://imobile-maio.github.io/maven" }                             // Maio
        maven {url "http://fan-adn.github.io/nendSDK-Android-lib/library" }             // Nend
        maven {url 'https://github.com/amoad/amoad-android-sdk-maven/raw/master/' }     // Afio
    }
}
```
アドフリくんサンプルの「../AdfurikunSample_unity/Assets/Plugins/Android/baseProjectTemplate.gradle」を参考下さい。

② アドネットワークを設定(launcherTemplate.gradle)<br>
```xml
dependencies {
    // 各アドネットワーク追記
    implementation 'com.adcolony:sdk:x.x.x'                             // AdColony
    implementation 'com.applovin:applovin-sdk:x.x.x'                    // AppLovin
    implementation 'com.unity3d.ads:unity-ads:x.x.x'                    // UnityAds
    implementation 'com.amoad:amoad-sdk:x.x.x'                          // Afio
    implementation 'com.maio:android-sdk:x.x.x@aar'                     // Maio
    implementation 'net.nend.android:nend-sdk:x.x.x'                    // Nend
    implementation 'com.tapjoy:tapjoy-android-sdk:x.x.x'                // Tapjoy
    implementation 'com.github.vungle:vungle-android-sdk:x.x.x'         // Vungle
    implementation 'com.facebook.android:audience-network-sdk:x.x.x'    // Fan
**DEPS**}
```
アドフリくんサンプルの「../AdfurikunSample_unity/Assets/Plugins/Android/launcherTemplate.gradle」を参考下さい。

③ サポートライブラリを設定(launcherTemplate.gradle)<br>
```xml
dependencies {
    // AndroidXライブラリ
    implementation 'androidx.annotation:annotation:x.x.x'
    implementation 'androidx.recyclerview:recyclerview:x.x.x'
    implementation 'androidx.appcompat:appcompat:x.x.x'
    implementation 'androidx.legacy:legacy-support-v4:x.x.x'
    implementation "androidx.constraintlayout:constraintlayout:x.x.x"
    // GoogleServiceAds
    implementation 'com.google.android.gms:play-services-ads:x.x.x'
    // Kotlin
    implementation 'org.jetbrains.kotlin:kotlin-stdlib:x.x.x'
**DEPS**}
```
アドフリくんサンプルの「../AdfurikunSample_unity/Assets/Plugins/Android/launcherTemplate.gradle」を参考下さい。

④プロジェクトでandroidxライブラリを使用する設定(gradleTemplate.properties)<br>
```xml
android.useAndroidX=true
android.enableJetifier=true
```
アドフリくんサンプルの「../AdfurikunSample_unity/Assets/Plugins/Android/gradleTemplate.properties」を参考下さい。

　<span style="color:red;">＊AndroidXに基づく依存関係を含まれているアドネットワークが存在しているので、AndroidXライブラリを追記する必要があります。</span>
