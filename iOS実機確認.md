## 実機確認 (iOS)

1, File > Build Settings でビルド設定画面を開き「Player Settings」ボタンを押下します。  
2, Inspector 「Target iOS Version」を iOS 10.0 以上に設定します。
 
※Xcodeでも設定可能です。TARGETS > Build Settings > Deployment の iOS Deployment Target を変更してください。  
※アドフリくん対応OSにつきまして 、本マニュアルの <span style="color:green;">[対応バージョン・要件](../requirements.md)</span>をご参照ください。

3, 「Build」ボタンを押下し、作成された「Unity-iPhone.xcworkspace」をダブルクリックして、 Xcodeを起動します。
 
※Bundle Identifierにアンダーバーが入っているとビルドエラーが発生します。  
Player Settings > Inspector 「Bundle Identifier」を変更の上、再度ビルドを行ってください。

4, XcodeのRunボタンを押下して、実機端末で起動が確認できたら完了です  
