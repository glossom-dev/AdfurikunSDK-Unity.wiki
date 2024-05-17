# その他 (Android)

## Fiveでクラッシュする場合

「Five」をご利用時にアプリがクラッシュしてしまう事象が発生する恐れがあります。
### クラッシュ内容

```
java.lang.AbstractMethodError: abstract method "void androidx.lifecycle.DefaultLifecycleObserver.onCreate(androidx.lifecycle.LifecycleOwner)"
```
### 対象アプリ
- minSdkVersionが23Ver以下のメディア様
- Unity環境/アドフリくんSDK3.21.1Ver/FIVE SDK「20230215」「20230607」「20240214」を導入されているメディア様


### 対応方法
以下のいずれかの修正を行って頂く必要がございます。<br>

- アドフリくん Unity SDK 3.21.1.1Verに更新
  - クラッシュが発生しないFIVEバージョン「20221226」を利用します
- minSdkVersionが24Ver以上にアップデート

## targetSdkVersion 34以上のアプリでビルドエラーが発生する場合

### 対象アプリ

「Assets/Editor/AdfurikunDependencies.xml」に以下のライブラリの記載があり、かつtargetSdkVersionが34の場合はビルドエラーが発生します。

```
・<androidPackage spec="androidx.legacy:legacy-support-v4:1.0.0"/>
・<androidPackage spec="net.zucks:zucks-ad-network-sdk:6.0.0"/>               <!-- Zucks -->
・<androidPackage spec="com.fyber:marketplace-sdk:8.2.3"/>                    <!-- Fyber(Unity Platformバージョン2022.2.2以上で導入可能) -->
```

### 対応方法
「Assets/Editor/AdfurikunDependencies.xml」ファイル内の上記ライブラリ記述の削除をお願いします。
