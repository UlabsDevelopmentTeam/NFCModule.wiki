# 1. Permission
 - NFC 기능을 사용하기 위해서는 반드시 아래의 권한을 Manifest에 등록해야한다.
<pre><code>
    &lt;uses-permission android:name="android.permission.NFC" /&gt;
</code></pre>

# 2. NFCManager class
 - NdefRecord객체를 생성하고, 이를 read, write 하는 Util 클래스이다.
 - 이 클래스는 싱글톤으로 구성되어 있다. 다음과 같이 호출하면 된다.
<pre><code>
    manager = NFCManager.getInstance();
</code></pre>
## - Records 생성.
 - 다음 부터 소개되는 방법으로 Record객체를 생성하며, 이를 인식하는 Activity를 구성하기 위해서는 각 Type에 대응되는 IntentFilter를 Manifest의 Activity 태그에 intent-filter 태그를 반드시 추가해야한다.
### 1) text/plain Type
<pre><code>
    NdefRecord[] textRecords = NFCManager.getInstance().createWellKnownTextRecord("apple","banana", "strawberry", "watermelon", "melon");
</code></pre>
이에 대응되는 intentFilter는 다음과 같다.
<pre><code>
    &lt;intent-filter&gt;
      &lt;action android:name="android.nfc.action.NDEF_DISCOVERED"/&gt;
      &lt;category android:name="android.intent.category.DEFAULT"/&gt;
      &lt;data android:mimeType="text/plain"/&gt;
    &lt;/intent-filter&gt;
</code></pre>
### 2) mimeType -> 아래의 예시는 application mimeType에 대한 예시이다.
<pre><code>
    NdefRecord[] mimeTypeRecords = NFCManager.getInstance().createMimeMediaRecord(new String[]{"Ulabs Test"}, "application/com.ulabs.nfcmodulereader");
</code></pre>
※ 유의사항 - mimeTypeRecord로 App을 실행하려고 할 때는 반드시 첫 번째 record에 등록해야한다. 그렇지 않으면 작동하지 않는다.
### 3) URI Type
<pre><code>
    NdefRecord[] textRecords = NFCManager.getInstance().createWellKnownTextRecord("apple","banana", "strawberry", "watermelon", "melon");
</code></pre>
이에 대응되는 intentFilter는 다음과 같다.
<pre><code>
    &lt;intent-filter&gt;
      &lt;action android:name="android.nfc.action.NDEF_DISCOVERED"/&gt;
      &lt;category android:name="android.intent.category.DEFAULT"/&gt;
      &lt;data android:mimeType="text/plain"/&gt;
    &lt;/intent-filter&gt;
</code></pre>
### 4) External Type
<pre><code>
    NdefRecord[] textRecords = NFCManager.getInstance().createWellKnownTextRecord("apple","banana", "strawberry", "watermelon", "melon");
</code></pre>
이에 대응되는 intentFilter는 다음과 같다.
<pre><code>
    &lt;intent-filter&gt;
      &lt;action android:name="android.nfc.action.NDEF_DISCOVERED"/&gt;
      &lt;category android:name="android.intent.category.DEFAULT"/&gt;
      &lt;data android:mimeType="text/plain"/&gt;
    &lt;/intent-filter&gt;
</code></pre>
### 5)AAR (Android Application Records)
<pre><code>
    NdefRecord[] textRecords = NFCManager.getInstance().createWellKnownTextRecord("apple","banana", "strawberry", "watermelon", "melon");
</code></pre>
이에 대응되는 intentFilter는 다음과 같다.
<pre><code>
    &lt;intent-filter&gt;
      &lt;action android:name="android.nfc.action.NDEF_DISCOVERED"/&gt;
      &lt;category android:name="android.intent.category.DEFAULT"/&gt;
      &lt;data android:mimeType="text/plain"/&gt;
    &lt;/intent-filter&gt;
</code></pre>

