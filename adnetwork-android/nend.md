## 6-10. nend

### 導入手順

<span style="color:red;">※ nendをご利用される場合、nend SDKのminSdkVersionが14のため、OS4.0.0未満の端末ではアプリをご利用できなくなりますので、ご確認ください。</span>

#### ライブラリの追加
Assets/Plugins/Android/libs フォルダーに下記ライブラリを追加してください。  

- cardview-v7-x.x.x.aar
- recyclerview-v7-x.x.x.aar
- constraint-layout-x.x.x.aar

#### ProGuardの設定

```groovy
-keep class net.nend.android.** { *; }
-dontwarn net.nend.android.**
```

### その他

- Eclipseでの開発はサポートしておりません。