## <a id="other"></a>1-6. その他 (Android)

### <a id="setting-inspection"></a>SDK 検証
  
SDK導入後、テストモードにてSDKが正常に導入されているかを、下記手順にてチェックすることができます。<br>
  
① AndroidManifest.xmlのテストモード設定を**true**にします。
 
```xml
<!-- アドフリくんデバッグログ -->
<meta-data
	android:name="adfurikun_test"
	android:value="true" />
```
 
② アプリを実行してログを確認します。
 
![Sdk Setting](../images/setting/1-9-1.png)
  
③ アプリで使用するアドネットワークの「**Result**」 の箇所の「** Adapter** 」、「** Activity** 」、「**MetaData** 」、「**Permission**」が全て** OK **になっていることをご確認ください。<br>
 
![Sdk Setting](../images/setting/1-9-2.png)
  
NGの場合は、下記をご確認ください。<br>
 
|項目|  対応方法  |
|:------------:|:------------|
|Adapter| libs 以下に該当のアドネットワークのjarを配置してください。|
|Activity| ** Activities **の項目に必須なActivityが表示されます。<br> **-- MISSING**となっているActivityをAndroidManifest.xml追加してください。
|MetaData| ** MetaData **の項目に必須なMetaDataが表示されます。<br> **-- MISSING**となっているMetaDataをAndroidManifest.xml追加してください。|
|Permission| ** Permission **の項目に必須なPermissionが表示されます。<br> **-- MISSING**となっているPermissionをAndroidManifest.xml追加してください。|
 
<span style="color:red;">※ アドフリくんで使用できる全てのアドネットワークの検証がされます。<br>
アプリでご使用されないアドネットワークの結果がNGでも問題ございません。
