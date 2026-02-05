# その他 (iOS)

## AdMob ネイティブ広告ロード時クラッシュする場合

Xcodeプロジェクトの TARGETS「Unity-iPhone」→「Build Phases」→「Copy Bundle Resources」にXcodeプロジェクト内の「Pods/AdfurikunSDK-iOS/adnetworks/AdMob/MovieNativeAdView6019.xib」 ファイルを追加して下さい。

![Localization](images/setting/ios_admob_native.png)

## bitcodeのビルドエラーについて
以下のようなbitcodeについてのビルドエラーが出力される場合は、XcodeのTARGETSから、「Unity-iPhone」と「UnityFramework」のBuild Settings内の「Enable Bitcode」をNOに設定して下さい。

```
〜 does not contain bitcode. You must rebuild it with bitcode enabled (Xcode setting ENABLE_BITCODE),
obtain an updated library from the vendor, or disable bitcode for this target. file ~
```


## Unityビルド時の詳細なログを出力する方法

Unityのメニューバーより、Assets -> External Dependency Manager -> iOS Resolver -> Settingsを開き、Verbose Loggingチェックを入れます。

![Localization](images/setting/verbose_logging_ios.png)

UnityでiOS向きにビルドをすると、Consoleにログが出力されます。

![Localization](images/setting/console_log.png)

## 実行時の詳細なログを出力する方法
[[DebugLogの出力方法]]をご参照ください。