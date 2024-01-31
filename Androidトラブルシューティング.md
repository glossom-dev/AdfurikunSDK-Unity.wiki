# その他 (Android)

## Fiveでクラッシュする場合

「Five」をご利用時にアプリがクラッシュしてしまう事象が発生する恐れがあります。
### クラッシュ内容

```
java.lang.AbstractMethodError: abstract method "void androidx.lifecycle.DefaultLifecycleObserver.onCreate(androidx.lifecycle.LifecycleOwner)"
```
### 対象アプリ
- minSdkVersionが23Ver以下でかつ、Fiveバージョン「20230215」「20230607」が導入されているアプリ

### 対応方法
Fiveのバージョンを「20221226」に変更する必要があります。<br>
変更方法は「Assets/Editor/AdfurikunDependencies.xml」ファイルのAndroidのFiveを導入する以下の行を、

```
    <androidPackage spec="com.linecorp.adsnetwork:fivead:2.6.20230607@aar"/>    <!-- Five -->
```

以下のように「2.5.20221226」バージョンに変更する必要があります。


```
    <androidPackage spec="com.linecorp.adsnetwork:fivead:2.5.20221226@aar"/>    <!-- Five -->
```

## targetSdkVersion 34以上のアプリでビルドエラーが発生する場合

### 対象アプリ

「Assets/Editor/AdfurikunDependencies.xml」に以下のライブラリの記載があり、かつtargetSdkVersionが34の場合はビルドエラーが発生します。

```
・<androidPackage spec="androidx.legacy:legacy-support-v4:1.0.0"/>
・<androidPackage spec="net.zucks:zucks-ad-network-sdk:6.0.0"/>               <!-- Zucks -->
・<androidPackage spec="com.fyber:marketplace-sdk:8.2.3"/>                    <!-- Fyber(Unity Platformバージョン「2021.3.31、2022.2.10、2023.1.17」以上で導入可能) -->
```

### 対応方法
「Assets/Editor/AdfurikunDependencies.xml」ファイル内の上記ライブラリ記述の削除をお願いします。
