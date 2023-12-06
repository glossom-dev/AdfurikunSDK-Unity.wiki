## その他 (Android)

### Fiveでクラッシュする場合

「Five」をご利用時にアプリがクラッシュしてしまう事象が発生する恐れがあります。
#### クラッシュ内容

```
java.lang.AbstractMethodError: abstract method "void androidx.lifecycle.DefaultLifecycleObserver.onCreate(androidx.lifecycle.LifecycleOwner)"
```
#### 対象アプリ
- minSdkVersionが23Ver以下でかつ、Fiveバージョン「20230215」「20230607」が導入されているアプリ
#### 対応方法
Fiveのバージョンを「20221226」に変更する必要があります。<br>
変更方法は「Assets/Editor/AdfurikunDependencies.xml」ファイルのAndroidのFiveを導入する以下の行を、

```
    <androidPackage spec="com.linecorp.adsnetwork:fivead:2.6.20230607@aar"/>    <!-- Five -->
```

以下のように「2.5.20221226」バージョンに変更する必要があります。


```
    <androidPackage spec="com.linecorp.adsnetwork:fivead:2.5.20221226@aar"/>    <!-- Five -->
```

### targetSdkVersion 34以上のアプリでビルドエラーが発生する場合

### 対象アプリ

「Assets/Editor/AdfurikunDependencies.xml」に以下のライブラリの記載があり、かつtargetSdkVersionが34の場合はビルドエラーが発生します。

```
・<androidPackage spec="androidx.legacy:legacy-support-v4:1.0.0"/>
・<androidPackage spec="net.zucks:zucks-ad-network-sdk:6.0.0"/>               <!-- Zucks -->
・<androidPackage spec="com.fyber:marketplace-sdk:8.2.3"/>                    <!-- Fyber -->
```

### 対応方法
「Assets/Editor/AdfurikunDependencies.xml」ファイル内の上記ライブラリ記述の削除をお願いします。

### SDK 検証
  
SDK導入後、テストモードにてSDKが正常に導入されているかを、下記手順にてチェックすることができます。<br>
  
1, AndroidManifest.xmlのテストモード設定を**true**にします。
 
```xml
<!-- アドフリくんデバッグログ -->
<meta-data
	android:name="adfurikun_test"
	android:value="true" />
```
 
2, アプリを実行してログを確認します。
 
![Sdk Setting](images/setting/1-9-1.png)
  
3, アプリで使用するアドネットワークの「**Result**」 の箇所の「** Adapter** 」、「** Activity** 」、「**MetaData** 」、「**Permission**」が全て** OK **になっていることをご確認ください。<br>
 
![Sdk Setting](images/setting/1-9-2.png)
  
NGの場合は、下記をご確認ください。<br>
 
|項目|  対応方法  |
|:------------:|:------------|
|Adapter| libs 以下に該当のアドネットワークのjarを配置してください。|
|Activity| ** Activities **の項目に必須なActivityが表示されます。<br> **-- MISSING**となっているActivityをAndroidManifest.xml追加してください。
|MetaData| ** MetaData **の項目に必須なMetaDataが表示されます。<br> **-- MISSING**となっているMetaDataをAndroidManifest.xml追加してください。|
|Permission| ** Permission **の項目に必須なPermissionが表示されます。<br> **-- MISSING**となっているPermissionをAndroidManifest.xml追加してください。|
 
<span style="color:red;">※ アドフリくんで使用できる全てのアドネットワークの検証がされます。<br>
アプリでご使用されないアドネットワークの結果がNGでも問題ございません。
