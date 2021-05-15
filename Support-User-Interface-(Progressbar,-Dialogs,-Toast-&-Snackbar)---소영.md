## Toast

### 개념 

토스트 메시지는 작은 팝업으로 작업에 관한 간단한 피드백을 제공한다. 메시지에 필요한 공간만 차지하며 진행 중인 활동은 그대로 표시되고 상호작용도 유지된다. 토스트 메시지는 시간이 초과하면 자동으로 사라짐.

토스트는 포커스를 받지 않는다. 사용자는 아마도 무언가를 입력하는 중일 것이다. 아이디어는 가능한 한 눈에 띄지 않게하면서 사용자에게 원하는 정보를 계속 표시하는 것.


### 특징

* 한번에 하나의 토스트가 보인다. 즉, 토스트를 여러개 동시에 호출해도 여러개가 동시에 보이지 않고, 순서대로 보여짐.
  * queue 에 쌓아서 관리하기 때문 (아래 내부 구조 참고)
* A 액티비티에서 a 토스트를 호출하고, A 액티비티를 나가도 a 토스트는 보여짐. 즉, 호출한 화면에만 표시되는게 아님. 앱을 종료해도 토스트는 보여진다. 

#### 테스트
시나리오

````kotlin
Toast.makeText(this, "TOAST 1", Toast.LENGTH_LONG).show()
Toast.makeText(this, "TOAST 2", Toast.LENGTH_LONG).show()
Toast.makeText(this, "TOAST 3", Toast.LENGTH_LONG).show()
Toast.makeText(this, "TOAST 4", Toast.LENGTH_LONG).show()
````

결과

![toast-test](https://user-images.githubusercontent.com/24906264/118343230-a2f01e80-b562-11eb-81a5-95451cfb2728.gif)



### 대안

앱이 포그라운드에 있다면 토스트 메시지 대신 [스낵바](https://material.io/components/snackbars)를 사용하는 것이 좋다. 스낵바에는 사용자가 실행할 수 있는 옵션이 포함되어 있으며 이를 통해 더 나은 앱 환경을 제공할 수 있다.

앱이 백그라운드에 있고 사용자가 어떤 조치를 취하게 하려면 토스트 메시지 대신 [알림](https://developer.android.com/guide/topics/ui/notifiers/notifications)을 사용하자.

### 구현

```kotlin
val text = "Hello toast!"
val duration = Toast.LENGTH_SHORT

val toast = Toast.makeText(applicationContext, text, duration)
toast.show()
```

### 속성

* ```kotlin
  cancel()
  ```

* [setDuration](https://developer.android.com/reference/android/widget/Toast#setDuration(int))(int duration)
* [setGravity](https://developer.android.com/reference/android/widget/Toast#setGravity(int, int, int))(int gravity, int xOffset, int yOffset) : 토스트를 화면 어디에 띄울지 위치를 정할 수 있음
* [setMargin](https://developer.android.com/reference/android/widget/Toast#setMargin(float, float))(float horizontalMargin, float verticalMargin)
* [setView](https://developer.android.com/reference/android/widget/Toast#setView(android.view.View))([View](https://developer.android.com/reference/android/view/View) view)
  * *This method was deprecated in API level 30. Custom toast views are deprecated.*



### 내부 구조

`Toast.makeText()`

```java
    /**
     * Make a standard toast to display using the specified looper.
     * If looper is null, Looper.myLooper() is used.
     *
     * @hide
     */
    public static Toast makeText(@NonNull Context context, @Nullable Looper looper,
            @NonNull CharSequence text, @Duration int duration) {
        // Text toasts will be rendered by SystemUI
        if (Compatibility.isChangeEnabled(CHANGE_TEXT_TOASTS_IN_THE_SYSTEM)) {
            Toast result = new Toast(context, looper);
            result.mText = text;
            result.mDuration = duration;
            return result;
        } 
        // by in-app -> 그래서 getTextToastView 로 직접 view 를 생성해주는 듯 
        else {
            Toast result = new Toast(context, looper);
            View v = ToastPresenter.getTextToastView(context, text);
            result.mNextView = v;
            result.mDuration = duration;

            return result;
        }
    }
```



`Toast constructor()`

```java
    /**
     * Constructs an empty Toast object.  If looper is null, Looper.myLooper() is used.
     * @hide
     */
    public Toast(@NonNull Context context, @Nullable Looper looper) {
        mContext = context;
        mToken = new Binder();
        looper = getLooper(looper);
        mHandler = new Handler(looper);
        mCallbacks = new ArrayList<>();
        mTN = new TN(context, context.getPackageName(), mToken,
                mCallbacks, looper);
        mTN.mY = context.getResources().getDimensionPixelSize(
                com.android.internal.R.dimen.toast_y_offset);
        mTN.mGravity = context.getResources().getInteger(
                com.android.internal.R.integer.config_toastDefaultGravity);
    }
```

`TN constructor()`

```
/**
         * Creates a {@link ITransientNotification} object.
         *
         * The parameter {@code callbacks} is not copied and is accessed with itself as its own
         * lock.
         */
        TN(Context context, String packageName, Binder token, List<Callback> callbacks,
                @Nullable Looper looper) {
            IAccessibilityManager accessibilityManager = IAccessibilityManager.Stub.asInterface(
                    ServiceManager.getService(Context.ACCESSIBILITY_SERVICE));
            mPresenter = new ToastPresenter(context, accessibilityManager, getService(),
                    packageName);
            mParams = mPresenter.getLayoutParams();
            mPackageName = packageName;
            mToken = token;
            mCallbacks = callbacks;

            mHandler = new Handler(looper, null) {
                @Override
                public void handleMessage(Message msg) {
                    switch (msg.what) {
                        case SHOW: {
                            IBinder token = (IBinder) msg.obj;
                            handleShow(token);
                            break;
                        }
                        case HIDE: {
                            handleHide();
                            // Don't do this in handleHide() because it is also invoked by
                            // handleShow()
                            mNextView = null;
                            break;
                        }
                        case CANCEL: {
                            handleHide();
                            // Don't do this in handleHide() because it is also invoked by
                            // handleShow()
                            mNextView = null;
                            try {
                                getService().cancelToast(mPackageName, mToken);
                            } catch (RemoteException e) {
                            }
                            break;
                        }
                    }
                }
            };
        }
```



`show()`

아래 코드 내 try-catch 문을 보면, service.enqueToast 로 표시할 토스트를 queue 에서 관리하는 듯. 그래서 한 화면에 토스트는 하나씩 보이는 것 같다.

```java
/**
 * Show the view for the specified duration.
 */
public void show() {
    if (Compatibility.isChangeEnabled(CHANGE_TEXT_TOASTS_IN_THE_SYSTEM)) {
        checkState(mNextView != null || mText != null, "You must either set a text or a view");
    } else {
        if (mNextView == null) {
            throw new RuntimeException("setView must have been called");
        }
    }

    INotificationManager service = getService();
    String pkg = mContext.getOpPackageName();
    TN tn = mTN;
    tn.mNextView = mNextView;
    final int displayId = mContext.getDisplayId();

    try {
        if (Compatibility.isChangeEnabled(CHANGE_TEXT_TOASTS_IN_THE_SYSTEM)) {
            if (mNextView != null) {
                // It's a custom toast
                service.enqueueToast(pkg, mToken, tn, mDuration, displayId);
            } else {
                // It's a text toast
                ITransientNotificationCallback callback =
                        new CallbackBinder(mCallbacks, mHandler);
                service.enqueueTextToast(pkg, mToken, mText, mDuration, displayId, callback);
            }
        } else {
            service.enqueueToast(pkg, mToken, tn, mDuration, displayId);
        }
    } catch (RemoteException e) {
        // Empty
    }
}
```



#### Reference

* https://developer.android.com/reference/android/widget/Toast
* https://developer.android.com/guide/topics/ui/notifiers/toasts



----



## Snackbar

### 개념

스낵바는 작업에 대한 가벼운 피드백을 제공한다. 모바일에서는 화면 하단에, 큰 기기에서는 왼쪽 하단에 간단한 메시지를 표시한다. 스낵바는 **화면의 다른 모든 요소 위에 표시되며 한 번에 하나만 표시 할 수 있다**.

시간 초과 후 또는 화면의 다른 곳에서 사용자 상호 작용 후, 특히 새로운 표면 또는 활동을 호출하는 상호 작용 후에 자동으로 사라진다. 스낵바는 스와이프로 제거될 수 있다.


![Example of snackbar on a mobile screen](https://lh3.googleusercontent.com/-osHhhWWYPzLb8UmhUU1pmmd2q-bUj1vU8raFKcPtAxDPMdRlGixw31rhd1EcOiW6guvgFZAflH7rFF1b-D45Pk-SFmPGiBg9BpazQ=w1064-v0)


### 구현

```kotlin
Snackbar.make(contextView, R.string.text_label, Snackbar.LENGTH_LONG)
    .setAction(R.string.action_text) {
        // Responds to click on the action
    }
    .show()
```



### 속성

* [isShown](https://developer.android.com/reference/com/google/android/material/snackbar/Snackbar#isShown())()
* [setAction](https://developer.android.com/reference/com/google/android/material/snackbar/Snackbar#setAction(int, android.view.View.OnClickListener))(int resId, View.OnClickListener listener)
* [setActionTextColor](https://developer.android.com/reference/com/google/android/material/snackbar/Snackbar#setActionTextColor(android.content.res.ColorStateList))(ColorStateList colors)
* [setBackgroundTint](https://developer.android.com/reference/com/google/android/material/snackbar/Snackbar#setBackgroundTint(int))(int color)
* [setCallback](https://developer.android.com/reference/com/google/android/material/snackbar/Snackbar#setCallback(com.google.android.material.snackbar.Snackbar.Callback))([Snackbar.Callback](https://developer.android.com/reference/com/google/android/material/snackbar/Snackbar.Callback) callback)
* [setMaxInlineActionWidth](https://developer.android.com/reference/com/google/android/material/snackbar/Snackbar#setMaxInlineActionWidth(int))(int width)
* [setText](https://developer.android.com/reference/com/google/android/material/snackbar/Snackbar#setText(int))(int resId)
* [setTextColor](https://developer.android.com/reference/com/google/android/material/snackbar/Snackbar#setTextColor(int))(int color)



### Reference

* https://material.io/components/snackbars
* https://developer.android.com/reference/com/google/android/material/snackbar/Snackbar

