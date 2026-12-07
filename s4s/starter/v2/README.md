## 競技イベント（Draft）

- `warning_signal`　予告信号を実際に出した時刻。
- `start_signal`　スタート信号を実際に出した時刻。
- `general_recall`　この試行のスタートを取り消す信号。
- `race_start_confirmed`　成立したスタート試行の確認。

4種類の信号はいずれも `race/id` と `start/attempt` が必須です。設備が競技イベントに番号を付ける場合は `event/seq`（非負整数、単位 `count`）を追加できます。観測を識別する `meta/seq` は常に送信します。

Session内でrace/idとstart/attemptが一致する信号を結びます。予定の通知には従来のstarter/v1を使用できます。

## 配布例の再生順

`race-001` の例は、各ファイルの `topic` に `payload` の配列を1回ずつ送ります。表は取得時刻順です。

| 試行 | 予告 | スタート | 結果 |
| --- | --- | --- | --- |
| 1 | [予告信号](examples/warning_signal.json) | [スタート信号](examples/start_signal.json) | [リコール](examples/general_recall.json) |
| 2 | [再スタートの予告信号](examples/warning_signal_attempt_2.json) | [再スタート信号](examples/start_signal_attempt_2.json) | [スタート成立](examples/race_start_confirmed.json) |

6件は同じスターターの同一起動で記録した連番1〜6の観測です。BigAirの選手端末には別のDevice UUIDを使っています。S2Sで再生するときは、この版のS4S定義を採用し、サンプルの各Deviceに対応する `event` トピックへの送信を許可してください。第1試行の予告信号は任意項目 `event/seq` を含みます。
