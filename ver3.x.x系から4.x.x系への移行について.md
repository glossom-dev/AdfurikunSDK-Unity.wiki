# ver3.x.x系から4.x.x系への移行について
ver3.x.x系から4.x.x系への移行に際して、一部のAPIが変更または廃止されました。<br>
以下の内容を確認し、必要に応じてコードの修正を行ってください。

## リワード広告
### 廃止されるAPI
`AdfurikunMovieRewardUtility`
- `Start()`
- `OnApplicationPause(bool pause)`
- `OnApplicationQuit()`

[Androidのみ] `AdfMovieReward` および親クラス `AdfMovieAd`
- `Start()`
- `OnApplicationPause(bool pause)`
- `OnApplicationQuit()`

> [!CAUTION]
> ver 4.0.0 ではこれらの関数がコード上に残っていますが、呼び出すとクラッシュする可能性があります。<br>
> 4.0.0 より前の ver で実装した呼び出し部分が残っている場合、必ず削除やコメントアウトをお願いいたします。<br>
> また、今後のバージョンで完全に削除される予定です。

### 変更されるAPI
`AdfurikunMovieRewardUtility`
- `onAdClose(string appId , string adnetworkKey, bool isRewarded)`
  - 報酬付与の有無を示す`isRewarded`パラメータが追加されました。
  - 詳細は[[動画リワード広告クラスの説明]]をご参照ください。
- 呼び出す関数名の先頭文字が小文字から大文字に変更されました。
- `AdfurikunMovieRewardAdConfig`に広告枠IDが設定されている場合も、初期化関数を呼び出す必要があります。詳細は[[動画リワード実装方法]]をご参照ください。

## インタースティシャル広告
### 廃止されるAPI
`AdfurikunInterstitialUtility`
- `Start()`
- `OnApplicationPause(bool pause)`
- `OnApplicationQuit()`

[Androidのみ] `AdfInterstitial` および親クラス `AdfMovieAd`
- `Start()`
- `OnApplicationPause(bool pause)`
- `OnApplicationQuit()`

> [!CAUTION]
> ver 4.0.0 ではこれらの関数がコード上に残っていますが、呼び出すとクラッシュする可能性があります。<br>
> 4.0.0 より前の ver で実装した呼び出し部分が残っている場合、必ず削除やコメントアウトをお願いいたします。<br>
> また、今後のバージョンで完全に削除される予定です。

### 変更されるAPI
`AdfurikunInterstitialUtility`
- 呼び出す関数名の先頭文字が小文字から大文字に変更されました。
- `AdfurikunInterstitialAdConfig`に広告枠IDが設定されている場合も、初期化関数を呼び出す必要があります。詳細は[[インタースティシャル実装方法]]をご参照ください。

## アプリ起動時広告
### 変更されるAPI
`AdfurikunAppOpenAdUtility`
- 呼び出す関数名の先頭文字が小文字から大文字に変更されました。
- `AdfurikunMovieRewardAdConfig`に広告枠IDが設定されている場合も、初期化関数を呼び出す必要があります。詳細は[[アプリ起動時広告実装方法]]をご参照ください。

## ネイティブ広告
### 廃止されるAPI
`AdfurikunNativeAdUtility`
- `Start()`
- `OnApplicationPause(bool pause)`
- `OnApplicationQuit()`

[Androidのみ] `AdfNativeAd`
- `Start()`
- `OnApplicationPause(bool pause)`
- `OnApplicationQuit()`
- `Remove()`
- `Pause()`

> [!CAUTION]
> ver 4.0.0 ではこれらの関数がコード上に残っていますが、呼び出すとクラッシュする可能性があります。<br>
> 4.0.0 より前の ver で実装した呼び出し部分が残っている場合、必ず削除やコメントアウトをお願いいたします。<br>
> また、今後のバージョンで完全に削除される予定です。

### 変更されるAPI
`AdfurikunNativeAdUtility`
- 呼び出す関数名の先頭文字が小文字から大文字に変更されました。
- `AdfurikunNativeAdAdConfig`に広告枠IDが設定されている場合も、初期化関数を呼び出す必要があります。詳細は[[インフィード広告実装方法]]をご参照ください。

## レクタングル広告
### 廃止されるAPI
`AdfurikunRectangleUtility`
- `Start()`
- `OnApplicationPause(bool pause)`
- `OnApplicationQuit()`

[Androidのみ] `AdfRectangle`
- `Start()`
- `OnApplicationPause(bool pause)`
- `OnApplicationQuit()`
- `Remove()`
- `Pause()`

> [!CAUTION]
> ver 4.0.0 ではこれらの関数がコード上に残っていますが、呼び出すとクラッシュする可能性があります。<br>
> 4.0.0 より前の ver で実装した呼び出し部分が残っている場合、必ず削除やコメントアウトをお願いいたします。<br>
> また、今後のバージョンで完全に削除される予定です。

### 変更されるAPI
`AdfurikunRectangleUtility`
- 呼び出す関数名の先頭文字が小文字から大文字に変更されました。
- `AdfurikunRectangleConfig`に広告枠IDが設定されている場合も、初期化関数を呼び出す必要があります。詳細は[[インフィード広告実装方法]]をご参照ください。

## バナー広告
### 廃止されるAPI
`AdfurikunBannerUtility`
- `Start()`
- `OnApplicationPause(bool pause)`
- `OnApplicationQuit()`

[Androidのみ] `AdfBanner`
- `Start()`
- `OnApplicationPause(bool pause)`
- `OnApplicationQuit()`
- `Remove()`
- `Pause()`

> [!CAUTION]
> ver 4.0.0 ではこれらの関数がコード上に残っていますが、呼び出すとクラッシュする可能性があります。<br>
> 4.0.0 より前の ver で実装した呼び出し部分が残っている場合、必ず削除やコメントアウトをお願いいたします。<br>
> また、今後のバージョンで完全に削除される予定です。

### 変更されるAPI
`AdfurikunBannerUtility`
- 呼び出す関数名の先頭文字が小文字から大文字に変更されました。
- `AdfurikunBannerConfig`に広告枠IDが設定されている場合も、初期化関数を呼び出す必要があります。詳細は[[インフィード広告実装方法]]をご参照ください。
