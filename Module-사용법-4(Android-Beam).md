## Android Beam
 - Android Beam은 Tag <-> Android 간 통신이 아닌, Android<->Android 간 NFC 통신을 하는 기법이다.
 - Beam을 통해 전송하는 역할을 하는 Activity는 Foreground에 있어야 한다.
 - 데이터를 보내는 장비, 데이터를 받는 장비 둘 다 스크린이 잠금해제 되어있어야 활성화된다.
### BeamingActivity
 - Module사용법에 나와 있는 대로 NdefRecord 객체를 생성한다.
 - NFCManager 에서 제공하는 beamMessage()를 이용하여 Message를 보낼 준비를 한다.
 - 아래 예시는 click event 시 Message를 생성하는 소스코드이다.
 - 메시지를 생성한 다음 장비 뒷면을 밀착시키면 Beam에 의한 데이터 전달이 시작된다.
<pre><code>
    public void onClick(View v){
        switch (v.getId()){
            case R.id.btn_set_message:{
                NdefRecord[] records = NFCManager.getInstance().createWellKnownTextRecord("beam me up Android~~!!","Hello World");
                NFCManager.getInstance().beamMessage(records, this);
                break;
            }
        }
    }
</code></pre>
### BeamReadingActivity
 - Data를 읽는 쪽에서는 tag<->Android 간 통신시 사용했던 Tag대신에 raw한 형태의 Message객체를 얻어서 이를 NdefRecord로 변환한 뒤, 데이터를 추출한다.
 - raw Message 를 NdefRecord로 변환하기 위한 readBeam(rawMsg) API를 NFCManager에서 제공한다.
<pre><code>
    @Override
    protected void onResume() {
        super.onResume();
        if(NfcAdapter.ACTION_NDEF_DISCOVERED.equals(getIntent().getAction())){
            readIntent(getIntent());
        }
    }

    @Override
    protected void onNewIntent(Intent intent) {
        setIntent(intent);
    }


    private void readIntent(Intent intent){
        Log.d("ljm2006", "Beam reading..........");
        text_beam_read = findViewById(R.id.text_read_beam);
        Tag tag = intent.getParcelableExtra(NfcAdapter.EXTRA_TAG);
        Parcelable[] rawMsgs = intent.getParcelableArrayExtra(NfcAdapter.EXTRA_NDEF_MESSAGES);
        if(tag != null){
            NdefRecord[] records = NFCManager.getInstance().readBeam(rawMsgs);
            for (NdefRecord record : records) {
                text_beam_read.append(new String(record.getType(), Charset.forName("UTF-8")) + "\n" + new String(record.getPayload(), Charset.forName("UTF-8"))
                        + "\n==============\n"
                );
            }
        }else{
            Log.d("ljm2006", "Tag is null");
        }
    }
</code></pre>

   