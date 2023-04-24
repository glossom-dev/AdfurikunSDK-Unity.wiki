## アドネットワークFyber導入方法

1. 「Assets/Editor」フォルダ内のAdfurikunDependencies.xmlファイルの以下コメントアウトを外してFyberの導入を有効にします。<br>

```
修正前
<!--    <iosPod name="AdfurikunSDK-iOS/Fyber" minTargetSdk="x.y.z" version="x.y.z"/>-->

↓ コメントアウトを外す

修正後
<iosPod name="AdfurikunSDK-iOS/Fyber" minTargetSdk="x.y.z" version="x.y.z"/>
```

2. Unityビルドし、生成されたプロジェクトをXcodeで開きます

3. 「Unity-iPhone」targetの「General」→「Frameworks, Libraries, and Embedded Content」の「＋」ボタンを押下します。<br>
![Fyber](images/adnetwork-ios/fyber/1-1-1.png)

4. 「IASDKCore.xcframework」を選択して「Add」を押下します。<br>
![Fyber](images/adnetwork-ios/fyber/1-1-2.png)

5. Embeddedの設定が「Embed & Sign」になっている事を確認して下さい。Fyberの導入は以上で完了です。<br>
![Fyber](images/adnetwork-ios/fyber/1-1-3.png)
