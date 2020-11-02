h2. アプリが終了したときに発生する。

プラグインは他のアプリケーションが起動・終了したことを通知するよう要求できる。
そのためには、manifest.json内に 通知要求を求めるアプリケーションの一覧を記述した *ApplicationsToMonitor* を記述しなければならない。
macOSでは、アプリケーションバンドル識別子、Windowsでは、exeファイル名を記述する。

macOSを例にとると
<pre><code>"ApplicationsToMonitor": {
    "mac": [
        "com.apple.mail"
    ]
]</code></pre>

監視しているアプリケーションが終了したとき、プラグインは *applicationDidTerminate* イベントを受け取る。
<pre><code>var json = {
    "event": "applicationDidTerminate",
    "payload" : {
        "application": "com.apple.mail"
    }
};</code></pre>

h3. メンバー

|_.メンバー|_.説明|
|event|applicationDidTerminate|
|payload|jsonオブジェクト|

h3. Payload

|_.Payload|_.説明|
|application|終了したアプリケーション識別子|

