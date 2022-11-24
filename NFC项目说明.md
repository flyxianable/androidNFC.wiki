Welcome to the androidNFC wiki!
因工作中涉及NFC 银行卡读取，将nfc相关操作提取出来，供大家参考。

nfc通用代码，见NfcBaseActivity

## 一、ncf判断

### 第1步：先判断手机是否支持nfc

    public static boolean isOpenNfc(Context context) {
        boolean bRet = false;
        if (context == null) {
            return bRet;
        }
        NfcManager manager = (NfcManager) context.getSystemService(Context.NFC_SERVICE);

        NfcAdapter adapter = manager.getDefaultAdapter();

        if (adapter != null && adapter.isEnabled()) {

            // adapter存在，能启用

            bRet = true;
        }

        return bRet;
    }


### 第2步：如果手机支持nfc，再判断手机是否打开了nfc开关

    public static boolean isSupportNfc(Context context){

        boolean bRet = false;

        PackageManager packageManager = context.getPackageManager();

        boolean isSupprt = packageManager.hasSystemFeature(PackageManager.FEATURE_NFC);

        NfcManager manager = (NfcManager) context.getSystemService(Context.NFC_SERVICE);

        NfcAdapter adapter = manager.getDefaultAdapter();

        bRet = isSupprt && adapter != null;

        return bRet;

    }

### 第3步：如果手机没有打开nfc开关，则跳转到nfc设置页面，让用户操作

    public static void goNfcSetPage(Activity activity, int requestCode){

        Intent intent =  new Intent(Settings.ACTION_NFC_SETTINGS);

        activity.startActivityForResult(intent, requestCode);
    }

### 第4步：如果用户在nfc设置页面进行了操作，并返回了app页面，则在返回时进行判断

    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {

        super.onActivityResult(requestCode, resultCode, data);


        if(requestCode == CODE_REQUEST_OPEN_NFC){

            if(NfcUtils.isOpenNfc(NfcBaseActivity.this)){

                initNFC();
            }
        }
    }

## 二、初始化

### 如果打开了nfc开关，则初始化nfc，指定你要通信的nfc卡支持的数据格式
    也可以在manifest中制定，见https://www.jianshu.com/p/82d90c2f88b3，不过我感觉代码设置我感觉更直观
         

    protected void initNFC(){

        nfcAdapter = ((NfcManager) this.getSystemService(Context.NFC_SERVICE))
                .getDefaultAdapter();

        pi = PendingIntent.getActivity(this, 0,

                new Intent(this, getClass()).addFlags(Intent.FLAG_ACTIVITY_SINGLE_TOP), 0);

        IntentFilter techFilter = new IntentFilter(NfcAdapter.ACTION_NDEF_DISCOVERED);

        try {

            techFilter.addDataType("*/*");

        } catch (IntentFilter.MalformedMimeTypeException e) {

            throw new RuntimeException("fail", e);
        }

        //使用过滤器对卡支持的数据协议进行制定，这里是IsoDep
        intentFiltersArray = new IntentFilter[]{techFilter};

        techListsArray = new String[][]{

                new String[]{IsoDep.class.getName()}

        };
    }

## 三、贴卡，获取数据

### 完成以上初始化操作，就可以贴卡了。在onNewIntent中拦截nfc卡数据

    @Override

    protected void onNewIntent(final Intent data) {

        super.onNewIntent(data);

        doTagOperation(data);
    }

    private void doTagOperation(Intent data) {

        try {

            String action = data.getAction();

            Tag tag = data.getParcelableExtra(NfcAdapter.EXTRA_TAG);

            String cardId = NfcDataUtils.ByteArrayToHexString(tag.getId());

            isoDep = IsoDep.get(tag);

            isoDep.connect();

            //设置nfc连接超时时间

            isoDep.setTimeout(5000);

            int timeout = isoDep.getTimeout();

            if (isoDep.isConnected()) {

              //读取数据
            }


        } catch (Exception ex) {

            ex.printStackTrace();
        }
    }

## 四、数据通信示例

          if (isoDep.isConnected()) {

                //读取数据，示例

                //发送指令，并接收卡的返回值,cmd指令由卡厂家提供

                String cmd = "00xxxxxxxxxxxxx";

                byte[] cmd = NfcDataUtils.hexToByteArray(cmdSelectMoney);

                byte[] respone1 = isoDep.transceive(cmd);

                String selectMoneyResult = NfcDataUtils.bytesToHexString(respone1);

            }


