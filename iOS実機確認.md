##<a id="device-test-ios"></a>1-2-2. 実機確認 (iOS)

① File > Build Settings でビルド設定画面を開き「Player Settings」ボタンを押下します。  
② Inspector 「Target iOS Version」を iOS 7.0 以上に設定します。
 
※Xcodeでも設定可能です。TARGETS > Build Settings > Deployment の iOS Deployment Target を変更してください。  
※アドフリくん対応OSにつきまして 、本マニュアル冒頭 <span style="color:green;">[対応バージョン・要件](../requirements.md)</span>をご参照ください。

![Sdk Setting](../images/setting/1-4-1.png)   

③ 「Build」ボタンを押下し、作成されたファイルをダブルクリックして、 Xcodeを起動します。
 
※Bundle Identifierにアンダーバーが入っているとビルドエラーが発生します。  
Player Settings > Inspector 「Bundle Identifier」を変更の上、再度ビルドを行ってください。
  
![Sdk Setting](../images/setting/1-4-2.png)
  
④ XcodeのRunボタンを押下して、実機端末で起動が確認できたら完了です  
