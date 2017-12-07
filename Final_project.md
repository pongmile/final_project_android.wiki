# ภาพหน้าจอ


![](https://i.imgur.com/IfTrDBZl.png) ภาพหน้าจอหลัก ก่อน Login

--------------------------------------------------------------------------------

![](https://i.imgur.com/CzIEgH5l.png) ภาพหลังจาก Login

--------------------------------------------------------------------------------

![](https://i.imgur.com/rlAXpGtl.png) ภาพเมื่อมีการ Invite

--------------------------------------------------------------------------------

![](https://i.imgur.com/bqSJ3I8l.png) ภาพหน้าจอหลัก เมื่อเริ่มเล่นเกม

--------------------------------------------------------------------------------

![](https://i.imgur.com/MAPqOv7l.png) หน้าจอเมื่อเล่นจบ จะมีบอกว่าฝ่ายใดชนะ

--------------------------------------------------------------------------------

# การเล่น

ใช้หลักการเดียวกันกับการเล่นเกม X O แต่แทนด้วยภาพน้ำแข็งและเพนกวินแทน

# ความสามารถต่าง ๆ ของ app

- สามารถเล่น X O ได้
- แสดงว่าคุณอยู่ฝั่งใด X หรือ O 
- login ด้วย Facebook เพื่อเล่นเกม
- แสดงผู้ชนะได้
- Invite ด้วย Email เพื่อชวนให้อีกฝั่งเล่นได้
- กดยอมรับเพื่อนที่ Invite มายังฝั่งเราได้
- แสดงหน้าตา + ชื่อของผู้ login
- สามารถแชร์ภาพหน้าจอขณะเล่นหรือเมื่อแข่งจบได้

# การออกแบบหน้าจอ หรือ User Interface ในแต่ละหน้าของ app

# สรุป APIs ที่ใช้งาน ประกอบไปด้วย

## - Facebook Login API

ใช้ในการ Login ด้วย Facebook และดึงข้อมูลผู้ใช้งาน

```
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
```

## Firebase Authentication
ใช้ในการยืนยันตัวของผู้ใช้งานต่างๆ และเก็บเอาไว้

```
mAuth = FirebaseAuth.getInstance();
......
currentUser = mAuth.getCurrentUser();
......

private void handleFacebookAccessToken(AccessToken token) {
        Log.d(TAG, "handleFacebookAccessToken:" + token);

        AuthCredential credential = FacebookAuthProvider.getCredential(token.getToken());
        mAuth.signInWithCredential(credential)
                .addOnCompleteListener(this, new OnCompleteListener<AuthResult>() {
                    @Override
                    public void onComplete(@NonNull Task<AuthResult> task) {
                        if (task.isSuccessful()) {
                            // Sign in success, update UI with the signed-in user's information
                            Log.d(TAG, "signInWithCredential:success");

                            currentUser = mAuth.getCurrentUser();
                            getInfo();


                        } else {
                            // If sign in fails, display a message to the user.
                            Log.w(TAG, "signInWithCredential:failure", task.getException());
                            Toast.makeText(MainActivity.this, "Authentication failed.",
                                    Toast.LENGTH_SHORT).show();
                        }

                        // ...
                    }
                });
    }
```

## Firebase Database
ใช้ในการเก็บข้อมูลการเล่น และการจับคู่ของผู้เล่นต่างๆ

```
FirebaseDatabase database = FirebaseDatabase.getInstance();
    DatabaseReference myRef = database.getReference();

```

# UI Test

```
@Rule
    public ActivityTestRule<MainActivity> mActivityTestRule = new ActivityTestRule<>(MainActivity.class);

    @Test
    public void mainActivityTest2() {
        // Added a sleep statement to match the app's execution delay.
        // The recommended way to handle such scenarios is to use Espresso idling resources:
        // https://google.github.io/android-testing-support-library/docs/espresso/idling-resource/index.html
        try {
            Thread.sleep(60000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        ViewInteraction loginButton = onView(
                allOf(withId(R.id.login_button), withText("Continue with Facebook"),
                        childAtPosition(
                                childAtPosition(
                                        withId(android.R.id.content),
                                        0),
                                0),
                        isDisplayed()));
        loginButton.perform(click());

        // Added a sleep statement to match the app's execution delay.
        // The recommended way to handle such scenarios is to use Espresso idling resources:
        // https://google.github.io/android-testing-support-library/docs/espresso/idling-resource/index.html
        try {
            Thread.sleep(3592301);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        ViewInteraction appCompatEditText = onView(
                allOf(withId(R.id.etInviteEmal),
                        childAtPosition(
                                allOf(withId(R.id.linearLayout),
                                        childAtPosition(
                                                withClassName(is("android.support.constraint.ConstraintLayout")),
                                                3)),
                                0),
                        isDisplayed()));
        appCompatEditText.perform(replaceText("pongmile@hotmail.com"), closeSoftKeyboard());

        ViewInteraction appCompatButton = onView(
                allOf(withId(R.id.buInvite), withText("Invite"),
                        childAtPosition(
                                allOf(withId(R.id.linearLayout),
                                        childAtPosition(
                                                withClassName(is("android.support.constraint.ConstraintLayout")),
                                                3)),
                                1),
                        isDisplayed()));
        appCompatButton.perform(click());

        ViewInteraction appCompatButton2 = onView(
                allOf(withId(R.id.bu1), withText(" "),
                        childAtPosition(
                                childAtPosition(
                                        withId(R.id.tableLayout),
                                        0),
                                0),
                        isDisplayed()));
        appCompatButton2.perform(click());

        ViewInteraction appCompatButton3 = onView(
                allOf(withId(R.id.bu3), withText(" "),
                        childAtPosition(
                                childAtPosition(
                                        withId(R.id.tableLayout),
                                        0),
                                2),
                        isDisplayed()));
        appCompatButton3.perform(click());

        ViewInteraction appCompatButton4 = onView(
                allOf(withId(R.id.bu8), withText(" "),
                        childAtPosition(
                                childAtPosition(
                                        withId(R.id.tableLayout),
                                        2),
                                1),
                        isDisplayed()));
        appCompatButton4.perform(click());

    }
```

# Link ของ VDO สำหรับการนำเสนอผลงาน

# Link ของไฟล์ APK
https://1drv.ms/u/s!Aqwul1mA_SVJgfoOHcq5jVId_FLGWg

# Link ของ App บน Google Play Store
https://play.google.com/store/apps/details?id=com.pongmile.penguinicebreaker