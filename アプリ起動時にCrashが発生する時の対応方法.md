# 概要

導入するアドネットワークによってはCocoaPodsの設定でアプリ起動時にCrashが発生する恐れがあります。<br>

アドフリくんでは基本的にStatic Libraryとしてアドネットワークを導入していますが、次のアドネットワークはDynamicにしないとアプリ起動時にCrashが発生します。

* maio


## アドネットワークFyber、maio導入方法

1. 「Assets/Editor」フォルダ内のAdfurikunDependencies.xmlファイルの以下コメントアウトを外してFyberの導入を有効にします。<br>

```
修正前
<!--    <iosPod name="AdfurikunSDK-iOS/maio" minTargetSdk="x.y.z" version="x.y.z"/>-->

↓ コメントアウトを外す

修正後
<iosPod name="AdfurikunSDK-iOS/maio" minTargetSdk="x.y.z" version="x.y.z"/>
```

2. Unityビルドし、生成されたプロジェクトをXcodeで開きます

3. 「Unity-iPhone」targetの「General」→「Frameworks, Libraries, and Embedded Content」の「＋」ボタンを押下します。<br>
![Fyber](images/adnetwork-ios/fyber/1-1-1.png)

4. 「maio.xcframework」を選択して「Add」を押下します。<br>
![Fyber](images/adnetwork-ios/maio/1-1-4.png)

5. Embeddedの設定が「Embed & Sign」になっている事を確認して下さい。<br>
![Fyber](images/adnetwork-ios/maio/1-1-5.png)
