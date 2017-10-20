## ForegroundDispatch 방식.
 - ForegroundDispatch 방식은 특정 Activity에서 nfc tagging을 했을 때 이를 시스템에서 처리하지 않고, 액티비티에서 이를 가로채는 방법이다. 이를 사용하면 nfc 태그의 intent를 원하는 앱으로만 인식하게 한다.
 - NFCManager class는 ForegroundDispatch 를 하기 위해 필요한 로직을 처리해주는 api를 구현해 놓았다.
 - intentFilter를 필요한 만큼 만든 후 useForegroundDispatch()의 인자에 넣어주면 된다. 첫번째 인자는 Context 객체이다.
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
    @Override
    protected void onPause() {
        super.onPause();
        NFCManager.getInstance().disuseForegroundDispatch(this);
    }

    @Override
    protected void onNewIntent(Intent intent) {
        Tag tag = intent.getParcelableExtra(NfcAdapter.EXTRA_TAG);
        //Tag 객체를 이용하여 읽은 데이터를 처리하는 로직을 작성하면 됨...
    }
</code></pre>