問い合わせ時など、詳細なデバッグログが必要の際は、以下の方法で出力をお願いします。<br>
<br>
アドフリくんの各広告種類のインスタンスを生成する前に、<br>
`AdfurikunOptions`クラスの`SetDebugMode`メソッドを呼び出し、デバッグログを有効化します。

```Kotlin
AdfurikunOptions.SetDebugMode(true)
```