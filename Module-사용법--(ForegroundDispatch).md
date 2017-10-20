## ForegroundDispatch 방식.
 - ForegroundDispatch 방식은 특정 Activity에서 nfc tagging을 했을 때 이를 시스템에서 처리하지 않고, 액티비티에서 이를 가로채는 방법이다. 이를 사용하면 nfc 태그의 intent를 원하는 앱으로만 인식하게 한다.
 - NFCManager class는 ForegroundDispatch 를 하기 위해 필요한 로직을 처리해주는 api를 구현해 놓았다.
<pre><code>
    @Override
    protected void onResume() {
        super.onResume();
        IntentFilter filter = NFCManager.getInstance().makeIntentFilter("*/*", NfcAdapter.ACTION_NDEF_DISCOVERED);
        IntentFilter filter_url = NFCManager.getInstance().makeIntentFilter("http","developer.android.com", NfcAdapter.ACTION_NDEF_DISCOVERED);
        IntentFilter filter_url_wellKnown = NFCManager.getInstance().makeIntentFilter("http","www.google.com", NfcAdapter.ACTION_NDEF_DISCOVERED);
        IntentFilter filter_external = NFCManager.getInstance().makeIntentFilter("vnd.android.nfc", "ext", NfcAdapter.ACTION_NDEF_DISCOVERED);
        //ForegroundDispatch 사용 API
        NFCManager.getInstance().useForegroundDispatch(this, filter, filter_url, filter_url_wellKnown, filter_external);
    } 
</code></pre>