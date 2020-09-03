## UnityAds

■導入手順<br>

① **AndroidManifest.xmlに記述を追加**<br>
以下の内容を追加します。

■ uses-permission

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

■ activity
 
```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

② **その他**<br>
下記の条件の際に、動画の再生に失敗する場合があります。 (本番配信の広告では確認されておりません） 
 * Unity5.x
 * Android 2.x
 * テストモードがON
