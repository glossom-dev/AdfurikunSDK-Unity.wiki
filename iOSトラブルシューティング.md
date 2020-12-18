## その他 (iOS)

### AdMob ネイティブ広告ロード時クラッシュする場合

Xcodeプロジェクトの TARGETS「Unity-iPhone」→「Build Phases」→「Copy Bundle Resources」にXcodeプロジェクト内の「Libraries/Plugins/iOS/adnetworks/AdMob/MovieNativeAdView6019.xib」 ファイルを追加して下さい。

![admob](images/trouble/admob.png)

### iOS 11対応

#### <a id="ios11-localizations"></a>iOS 11端末に国内向けアドネットワークの広告が配信されない事象について

##### 発生条件

下記条件を両方満たした場合に、海外配信に対応していないアドネットワークの広告が配信されない場合があります。

- ユーザー端末の言語設定に、日本語以外の言語が設定されている（1.日本語、2.英語といった場合含む）
- App Storeのローカライズ言語に日本語が含まれていない。（Localizations設定で「Japanese (ja)」が追加されていない）

##### 対応方法

アプリのLocalizations設定で「Japanese (ja)」を追加してください。

![Localization](images/setting/1-5-2.png)

もし日本のユーザーを想定したアプリに於いて、iOS11で広告が表示されない事象が発生した場合は、
App Storeに登録されているアプリの言語が「英語」のみになっていないかご確認ください。
