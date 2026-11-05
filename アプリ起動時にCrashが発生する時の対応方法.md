# 概要

導入するアドネットワークによってはSPM(Swift Package Manager)経由で導入したDynamic Frameworkが正しくEmbedされておらず、アプリ起動時にCrashが発生する恐れがあります。<br>

次のアドネットワークはDynamic Frameworkのため、アプリのFrameworksフォルダへのEmbed設定が必要です。

* AfiO
* AppLovin
* InMobi
* Maio
* Vungle

[SDK更新方法](SDKの更新#iOS)にもあるように、`AdfurikunMovieRewardPostProcess.cs` のPost Processを使って自動的にEmbed Framework設定ができますので、手順を確認してください。

Post Processではなくて手動対応をする場合には下記手順を参考してください。


## アドネットワーク FrameworkのEmbed手動設定方法

2. Unityビルド後、生成されたプロジェクトをXcodeで開きます

3. 「Unity-iPhone」targetの「General」→「Frameworks, Libraries, and Embedded Content」の「＋」ボタンを押下します。<br>

4. 対象アドネットワークの xcframework を選択して「Add」を押下します。<br>

5. Embeddedの設定が「Embed & Sign」になっている事を確認して下さい。<br>
