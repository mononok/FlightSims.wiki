h2. 1. "プラグイン" と "Property Inspector"の両方がStreamDeckアプリケーションに送信できるイベント

|_.イベント|_.説明|
|[[setSettings]]|action instanceの固有データを保存する。|
|[[getSettings]]|action instanceの固有データを読み出す。|
|[[setGlobalSettings]]|プラグインに関するデータを保存する。|
|[[getGlobalSettings]]|プラグインに関するデータを読み出す。|
|[[openUrl]]|デフォルトブラウザーでURLを開く。|
|[[logMessage]]|デバッグログをログファイルに出力する。|

h2. 2. "プラグイン"が送信できるイベント

|_.イベント|_.説明|
|[[setTitle]]|動的にactionのタイトルを変更する。|
|[[setImage]]|動的にactionのイメージを変更する。|
|[[showAlert]]|一時的にaction上に警告アイコンを表示する。|
|[[showOk]]|一時的にaction上にOKアイコンを表示する。|
|[[setState]]|Multiple stateをサポートしている場合のstateを変更する。|
|[[switchToProfile]]|設定済みのプロファイルにスイッチする。|
|[[sendToPropertyInspector]]|PropertyInspectorにPayloadを送信する。|

h2. 3. "PropertyInspector"が送信できるイベント

|_.イベント|_.説明|
|[[sendToPlugin]]|プラグインにPayloadを送信する。|
