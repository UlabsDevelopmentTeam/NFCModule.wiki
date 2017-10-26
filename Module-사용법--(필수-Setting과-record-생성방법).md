# 1. 사용하기 위해 반드시 필요한 Setting
 - NFC 기능을 사용하기 위해서는 반드시 아래의 권한을 Manifest에 등록해야한다.
<pre><code>
    &lt;uses-permission android:name="android.permission.NFC" /&gt;
</code></pre>
 - NFC tag, Android Beam을 read/write 하는 Activity에 반드시 NFC 기능을 제공하는 지에 대한 Checking을 수행해야 한다.<br>
(onCreate()에서 수행하는 것이 좋다.)
<pre><code>
    if(!NFCManager.getInstance().checkNFCFeature(this)){
            Toast.makeText(this, "No NFC feature...", Toast.LENGTH_LONG).show();
            finish();
            return;
        }
</code></pre>

# 2. NFCManager class를 이용한 record 생성
 NFCManager class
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
 - URI Type의 경우 두가지 형식으로 record를 설정할 수 있다.<br>
(1) AbsoluteURI 형식
<pre><code>
NdefRecord[] uriRecords = NFCManager.getInstance().createAbsoluteUriRecord("http://developer.android.com/index.html");
</code></pre>
 이에 대응되는 intentFilter는 다음과 같다.
<pre><code>
    &lt;intent-filter&gt;
      &lt;action android:name="android.nfc.action.NDEF_DISCOVERED"/&gt;
      &lt;category android:name="android.intent.category.DEFAULT"/&gt;
      &lt;data android:scheme="http"
               android:host="developer.android.com"
               android:pathPrefix="/index.html"/&gt;
    &lt;/intent-filter&gt;
</code></pre>
(2) WellKnownURI 형식
<pre><code>
NdefRecord[] wellKnownURIRecords 
             = NFCManager.getInstance().createWellKnownURIRecord(NFCManager.URI_PREFIX[1], "google.com");
</code></pre>
 createWellKnownURIRecord() 의 첫번째 parameter에는 URI_PREFIX 라는 int형 배열 상수의 index중 하나가 들어가며, index의 값은 아래에서 확인 할 수 있다.
<pre><code>
    public static final int[] URI_PREFIX = new int[] {
     0x00 , /**-empty-*/
     0x01 , /**http://www.*/
     0x02 , /**https://www.*/
     0x03  ,/**http://*/
     0x04 , /**https://*/
     0x05 , /**tel:*/
     0x06 , /**mailto:*/
     0x07 , /**ftp://anonymous:anonymous@*/
     0x08 , /**ftp://ftp.*/
     0x09 , /**ftps://*/
     0x0A , /**sftp://*/
     0x0B , /**smb://*/
     0x0C , /**nfs://*/
     0x0D , /**ftp://*/
     0x0E , /**dav://*/
     0x0F , /**news:*/
     0x10 , /**telnet://*/
     0x11 , /**imap:*/
     0x12 , /**rtsp://*/
     0x13 , /**urn:*/
     0x14 , /**pop:*/
     0x15 , /**sip:*/
     0x16 , /**sips:*/
     0x17 , /**tftp:*/
     0x18  ,/**btspp://*/
     0x19  ,/**btl2cap://*/
     0x1A  ,/**btgoep://*/
     0x1B  ,/**tcpobex://*/
     0x1C  ,/**irdaobex://*/
     0x1D  ,/**file://*/
     0x1E  ,/**urn:epc:id:*/
     0x1F  ,/**urn:epc:tag:*/
     0x20  ,/**urn:epc:pat:*/
     0x21  ,/**urn:epc:raw:*/
     0x22  ,/**urn:epc:*/
     0x23  ,/**urn:nfc:*/
    };
</code></pre>
 이에 대응되는 intentFilter는 다음과 같다. uri를 핸들링하지만 위의 absoluteURI방식과는 조금 다르다.
<pre><code>
    &lt;intent-filter&gt;
      &lt;action android:name="android.nfc.action.NDEF_DISCOVERED"/&gt;
      &lt;category android:name="android.intent.category.DEFAULT"/&gt;
      &lt;data android:scheme="http"
               android:host="www.google.com
               android:pathPrefix=""/&gt;
    &lt;/intent-filter&gt;
</code></pre>
※ 유의사항 - 이 방식으로 만든 uri로 web browser를 띄우려면 반드시 첫 번째 record에 등록해야한다. 그렇지 않으면 작동하지 않는다.
### 4) External Type
 - External Type은 안드로이드 간 통신 또는 tag <-> 안드로이드 간 통신이 아닌 external Hardware <-> android 간의 통신에 사용된다.
 - 일반적인 방식의 NFC Tag 배포 방식이라고 볼 수 있다.
<pre><code>
    NdefRecord[] externalTypeRecords = NFCManager.getInstance()
                                      .createExternalTypeRecord("payload...", "example.com:externalType");
</code></pre>
이에 대응되는 intentFilter는 다음과 같다.
<pre><code>
    &lt;intent-filter&gt;
      &lt;action android:name="android.nfc.action.NDEF_DISCOVERED"/&gt;
      &lt;category android:name="android.intent.category.DEFAULT"/&gt;
      &lt;data android:scheme="vnd.android.nfc"
               android:host="ext"
               android:pathPrefix="/example.com:externalType"
               /&gt;
    &lt;/intent-filter&gt;</code></pre>
### 5)AAR (Android Application Records)
 - AAR은 앱을 실행하는 NFC Tag를 만드는데 유용하게 사용된다.
 - AAR은 Record의 순서가 상관없다. 안드로이드 시스템상 NdefMessage 객체 전체에서 AAR을 찾아내기 때문이다.
 - NFC Tag가 AAR을 포함하고 있는 경우 다음과 같은 방법으로 태그 정보를 전달한다.<br>
  (1) 인텐트 필터를 사용하는 액티비티를 시작하도록 시도, 매칭시 해당 액티비티 실행<br>
  (2) AAR이 매칭되지 않으며, 여러 액티비티가 태그를 처리할 수 있거나 반대로 어떠한 액티비티도 처리할 수 없다면, AAR에 명시된 앱의 메인 액티비티 실행<br>
  (3) 앱 자체가 없다면, AAR에 해당되는 앱을 다운로드 받기 위한 안드로이드 마켓으로 이동.
<pre><code>
    NdefRecord[] AAR_Record = NFCManager.getInstance().createAndroidApplicationRecord("com.ulabs.oh_edu_kma.ms");
</code></pre>
AAR의 경우 intentFilter를 적용하지 않아도 작동한다. 그런데 만약에 AAR을 Activity 레벨에서 처리하고 싶다면 mimeType으로 다음과 같이 설정하면 된다.
<pre><code>
    &lt;intent-filter&gt;
      &lt;action android:name="android.nfc.action.NDEF_DISCOVERED"/&gt;
      &lt;category android:name="android.intent.category.DEFAULT"/&gt;
      &lt;data android:mimeType="application/com.ulabs.oh_edu_kma.ms"/&gt;
    &lt;/intent-filter&gt;
</code></pre>
※ 유의사항 - 만약 Tag정보에 AAR뿐만 아니라 다른 종류의 record가 포함되는 경우(예를 들어, text/plain 방식) AAR record를 첫번째로 등록하면 안된다. 이런 경우 가장 마지막 record로 AAR을 추가하는 것을 추천한다.