## Google Mobile Ads (GMA) SDK のバージョンに関する警告について

### 事象の概要
Google 側の審査時に、アプリで利用されている Google Mobile Ads (GMA) SDK のバージョンに関する警告が検出されています。<br>
`com.google.android.gms:play-services-ads:21.3.0`のサポート終了に伴い、Google Play Console 上で
「古い GMA SDK を使用している」として警告が表示され、アプリの更新・公開時に修正を求められている状況です。

### 対応方法
#### アドネットワーク「AdMob」を現在ご利用中の場合
- `AndroidDependencies.xml`内の`play-services-ads:`のバージョンを 21.3.0 -> 23.2.0 に更新してください。
- 更新後は、[こちら](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/アドフリくんSDKの導入#4-admob関連の設定)の「4. AdMob 関連の設定」内「AdMobを利用する場合」を参考に`AndroidManifest.xml`に必要な記述を追記してください。

#### アドネットワーク「AdMob」を現在ご利用でない場合
- `AndroidDependencies.xml`内の以下をコメントアウトしてください。
```
<androidPackage spec="com.google.android.gms:play-services-ads:21.3.0"/>
```
- 代わりに`AndroidDependencies.xml`内に以下を記載してください。
```
<androidPackage spec="com.google.android.gms:play-services-ads-identifier:18.1.0"/>
```

ビルドが正常に通り、広告の再生が問題なく行えるようであれば、対応完了となります。<br>
お手数をおかけいたしますが、ご確認のほどよろしくお願いいたします。
