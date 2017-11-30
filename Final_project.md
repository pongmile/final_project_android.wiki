# ความสามารถต่าง ๆ ของ app

- สามารถเล่น X O ได้
- login ด้วย Facebook เพื่อเล่นเกม
- แสดงผู้ชนะได้
- Invite ด้วย Email เพื่อชวนให้อีกฝั่งเล่นได้
- แสดงหน้าตา + ชื่อของผู้ login

# การออกแบบหน้าจอ หรือ User Interface ในแต่ละหน้าของ app

# สรุป APIs ที่ใช้งาน ประกอบไปด้วย

## - Facebook Login API

ใช้ในการ Login ด้วย Facebook และดึงข้อมูลผู้ใช้

`
private void InitializeFacebook () {
        mCallbackManager = CallbackManager.Factory.create();
        loginButton = findViewById(R.id.login_button);
        loginButton.setReadPermissions("email", "public_profile");
        loginButton.registerCallback(mCallbackManager, new FacebookCallback<LoginResult>() {
            @Override
            public void onSuccess(LoginResult loginResult) {
                Log.d(TAG, "facebook:onSuccess:" + loginResult);
                Toast.makeText(MainActivity.this, "Login Success", Toast.LENGTH_LONG).show();
                IncommingRequest();
                handleFacebookAccessToken(loginResult.getAccessToken());
            }
            @Override
            public void onCancel() {
                Log.d(TAG, "facebook:onCancel");
            }
            @Override
            public void onError(FacebookException error) {
                Log.d(TAG, "facebook:onError", error);
            }
        });
    }
`

- Firebase Authentication

- Firebase Database

# ชื่อ URL ของ

# ตัวอย่างของ parameter ต่าง ๆ ที่ส่งไปยัง API

# ตัวอย่างของ response ของ API

# Link ของ VDO สำหรับการนำเสนอผลงาน

# Link ของไฟล์ APK