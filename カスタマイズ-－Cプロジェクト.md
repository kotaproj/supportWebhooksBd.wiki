とりあえずのメモ（必要に応じて整理します）


[[ハンズオンセミナー2 どこでもスイッチ設計|ハンズオンセミナー2 どこでもスイッチ設計]]のソースコード仮置きに、<br>
  - webhooks_bd_rev06_coffee.zip
<br>
を配置しました。

# 標準品との違い

- web serverの登録にtimer項目を追加
  - 分(minute)で指定する
  - 5とした場合、5分後を意味する
- httpcスレッドを以下を追加
  - スイッチ1が押された場合、タイマーセット（oneshot）
　- web serverで指定された時間後に、タイマーセットしたコールバック関数がよばれる
  - コールバック関数にて、自身のスレッド（httpcスレッド）にタイマーイベントを通知
  - タイマーイベントを受け取ると、webhooks - event name : "evt_tmr1"でIFTTTへ送信

- webhooks_bd_rev06_coffee.zipとwebhooks_bd_rev06.zipのdiffをとれば、変更内容がわかるかと思います






