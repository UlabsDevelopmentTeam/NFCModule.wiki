## Write
### 1. 만들 NdefMessage가 단일 타입의 Record로 구성되는 경우
 - 액티비티 소스에서 NdefRecord 객체를 만들 필요가 없다.
 - NFCManager class에서 제공하는 write API를 활용하면 된다.
<pre><code>
    protected void onNewIntent(Intent intent) {
         super.onNewIntent(intent);
         tag = intent.getParcelableExtra(NfcAdapter.EXTRA_TAG);
         NFCManager.getInstance().writeWellKnownTextFormat(tag,"apple","banana", "strawberry", "watermelon", "melon");
    }
</code></pre>
write API는 예시의 text/plain 방식 외에 mimeType, AbsoluteURI, WellKnownURI, ExternalType API도 제공한다.
### 2. 만들 NdefMessage가 여러가지 타입의 record로 구성되는 경우
 - 이전 페이지의 내용을 활용하여 NdefRecord 객체를 생성한다.
 - Module에서 제공하는 NdefRecordFactory class를 이용하여 record 들을 하나로 합친다.
 - Module에서 제공하는 write()메소드로 write한다.
<pre><code>
    @Override
    protected void onNewIntent(Intent intent) {
        super.onNewIntent(intent);
        tag = intent.getParcelableExtra(NfcAdapter.EXTRA_TAG);
        NdefRecord[] textRecords = NFCManager.getInstance().createWellKnownTextRecord("apple","banana", "strawberry", "watermelon", "melon");
        NdefRecord[] AAR_Record = NFCManager.getInstance().createAndroidApplicationRecord("com.ulabs.oh_edu_kma.ms");

        NdefRecordFactory factory = new NdefRecordFactory();
        factory.append(textRecords);
        factory.append(AAR_Record);
        NdefRecord[] totalRecords = factory.getAll();
        NFCManager.getInstance().write(tag, totalRecords);
        Toast.makeText(this, "Write Complete!", Toast.LENGTH_LONG).show();
        finish();
    }
</code></pre>
## Read
 - NFC Tag 정보가 들어있는 intent를 이용하여 Tag객체를 얻는다.
 - NFCManager 에서 제공하는 read() api를 활용하여 NdefRecord 객체를 얻을 수 있다.
<pre><code>
    @Override
    protected void onNewIntent(Intent intent) {
        Tag tag = intent.getParcelableExtra(NfcAdapter.EXTRA_TAG);
        NdefRecord[] records = NFCManager.getInstance().read(tag);
        
        //읽은 데이터를 처리하는 예시
        if(records != null){
            for (NdefRecord record : records) {
                text_nfc_records.append(new String(record.getType(), Charset.forName("UTF-8")) + "\n" + new String(record.getPayload(), Charset.forName("UTF-8"))
                        + "\n==============\n"
                );
            }
        }
    }
</code></pre>