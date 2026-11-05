# アドフリくん管理画面で広告枠を発行
アドフリくん管理画面で広告枠の追加をする際に、バナー種類「オファーウォール」を選択します。<br>
追加した広告枠の設定画面に入り、「オファーウォール利用申請」を選択する事でTapjoyオファーウォールの広告枠が発行されます。

# Tapjoyオファーウォール広告を実装
Tapjoy SDKの導入、オファーウォール広告表示の実装を行います。詳細は、[Tapjoyのドキュメント](https://dev.tapjoy.com/jp/unity-plugin/Quickstart)を参考にして下さい。<br>
また、サーバー間の成果通知の実装については、[こちら](https://dev.tapjoy.com/jp/support/Self-Managed-Currency)を参考にして下さい。<br>
※ 本ドキュメントの動作確認TapjoySDKバージョン: 14.0.1

## Tapjoy SDK導入

1. [Tapjoy Unity SDK](https://ltv.tapjoy.com/d/sdks/unity/download)をダウンロードします。
2. Unityプロジェクトを開きます。
3. UnityでAssets > Import Package > Custom Packageを選択します。
4. 1でダウンロードしたフォルダ内の「TapjoyUnityPlugin.unitypackage」ファイルを指定します。
5. インポートファイルの一覧を確認し、競合などの問題がないか確認します。
6. "Import" ボタンを押してファイルをインポートします。

## Tapjoyオファーウォール広告表示の実装
### 1. Tapjoy Connectを実装
Tapjoy connect をアプリに実装します｡ これにより、アプリからTapjoy SDK を"起動"します。
Tapjoy SDK Keyはアドフリくん管理画面で発行された「sdk_key」を使用して下さい。

実装例

```cs
using TapjoyUnity;

public class MainScreen : MonoBehaviour
{
    TJPlacement offerwallPlacement;
    
    void Start()
    {
        Tapjoy.OnConnectSuccess += HandleConnectSuccess;
        Tapjoy.OnConnectFailed += HandleConnectFailed;
        Tapjoy.OnConnectWarning += HandleConnectWarning;
        
        Dictionary<string,string> connectFlags = new Dictionary<string,string>();
        //Self‑Managed 通貨を使用する場合は、connect フラグを使ってユーザー ID を設定する必要があります。
        connectFlags.Add("TJC_OPTION_USER_ID", "<USER_ID_HERE>");

        Tapjoy.Connect("Tapjoy SDK Key", connectFlags);
    }
    
    void HandleConnectSuccess()
    {
        Debug.Log("Tapjoy connect succeeded");
    }
    
    void HandleConnectFailed(int code, string message)
    {
        Debug.Log($"Tapjoy SDK failed to connect. Code: {code} Message: {message}");
    }

    void HandleConnectWarning(int code, string message)
    {
        Debug.Log($"Tapjoy SDK connect succeeded with warning Code: {code} Message: {message}");
    }
```

### 2. プレイスメントをリクエストする実装
Tapjoy.Connectによる初期化が完了後、TJPlacementクラスにプレイスメント名を指定してインスタンスを作成します｡ プレイスメント名はアドフリくん管理画面で発行された「placement_id」を使用して下さい。

```cs
offerwallPlacement = TJPlacement.CreatePlacement("プレイスメント名");
offerwallPlacement.RequestContent();
```

### 3. TJPlacementのコールバックを実装
コールバックを受け取るには、下記の実装を行います。

```cs
TJPlacement.OnRequestSuccess += HandlePlacementRequestSuccess;
TJPlacement.OnRequestFailure += HandlePlacementRequestFailure;
TJPlacement.OnContentReady += HandlePlacementContentReady;
TJPlacement.OnContentShow += HandlePlacementContentShow;
TJPlacement.OnContentDismiss += HandlePlacementContentDismiss;
...

void HandlePlacementRequestSuccess(TJPlacement placement)
{
    // プレイスメント送信自体が成功した時にコールされます。表示する広告有無ではありません。
}

void HandlePlacementRequestFailure(TJPlacement placement, string error)
{
}
    
void HandlePlacementContentReady(TJPlacement placement)
{
    //コンテンツが表示可能になって時にコールされます。
}

void HandlePlacementContentShow(TJPlacement placement)
{
}
    
void HandlePlacementContentDismiss(TJPlacement placement)
{
}
```

### 4. プレイスメントの表示
コンテンツを表示するには、ShowContent メソッドを呼び出します。

```cs
offerwallPlacement.ShowContent();
```
