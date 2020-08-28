# AdfurikunOptions

```C#
public static void SetUserGender(AdfEnum.Gender gender)
```
パラメータ | 説明
:--- | :---
`ADFMovieOptions_Gender_Other ` | その他
`ADFMovieOptions_Gender_Male ` | 男性
`ADFMovieOptions_Gender_Female ` | 女性

アプリユーザーの性別を設定します。

---


```C#
public static void SetUserAge(int age)
```

アプリユーザーの年齢を設定します。

---

```C#
public static void SetMovieSoundState(bool state)
```
パラメータ | 説明
:--- | :---
`ADFMovieOptions_Sound_Default ` | デフォルト
`ADFMovieOptions_Sound_On ` | 音有り
`ADFMovieOptions_Sound_Off ` | 音無し

広告の音を出力設定をします。デフォルト設定ではリワード、インタースティシャルは音有り、ネイティブは音無しです。

---

```C#
public static void SetTestMode(bool mode)
```

広告をテストモードで配信するかを設定します。アプリをリリースする時はfalseにして下さい。