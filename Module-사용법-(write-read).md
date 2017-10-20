## Write
### 1. 만들 NdefMessage가 단일 타입의 Record로 구성되는 경우
 - NdefRecord 객체를 만들 필요가 없다.
 - NFCManager class에서 제공하는 write API를 활용하면 된다.
<pre><code>
     NFCManager.getInstance().writeWellKnownTextFormat(tag)
</code></pre>