h2. PropertyInspectorにPayloadを送信する。

<pre><code>var json = {
  "action": "com.elgato.example.action1", 
  "event": "sendToPropertyInspector", 
  "context": opaqueValue, 
  "payload": {<json data>}
};</code></pre>

h3. メンバー

|_.メンバー|_.説明|
|action|アクションID|
|event|sendToPropertyInspector|
|context|An opaque value identifying the instance's action.|
|payload|jsonオブジェクト|

PropertyInspectorは、非同期イベント [[r:sendToPropertyInspector]] を受け取る。

