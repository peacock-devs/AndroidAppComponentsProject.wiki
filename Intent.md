# 인텐트란?
인텐트는 메시징 오브젝트로 앱 컴포넌트로부터 액션을 요청할때 사용한다.

# 사용처
1. 액티비티 시작하기
2. 서비스 시작하기
3. 브로드캐스트 발송하기

# 인텐트 종류

## 명시적 인텐트 
- 타겟앱의 패키지 네임이도 컴포넌트 클래스 이름을 정확히 지목해서 인텐트를 보댄다. 보통은 앱 내에서의 컴포넌트를  시작할 때 사용한다.

## 암시적 인텐트 
- 명시적 인텐트와 달리 이름 없이 일반적인 action을 선언해서 호출하면 다른 앱의 컴포넌트가 받아서 처리한다. 예를 들어 사용자 위치를 맵에 보여주고 싶을때 암시적 인텐트를 통해 맵 위에 위치를 표시해줄수 있는 앱을 호출할 수 있다.

전송된 암시적 인텐트는 먼저 시스템이 받고 다른 앱 매니페스트 파일에 선언된 인텐트 필터안에 있는 특정 액션과 같은지 확인하여 일치할 경우 그 앱을 실행시킨다. 정리하자면, 앱 매니페스트에 인텐트 필터를 설정하면 다른 앱으로부터 암시적 인텐트가 올때 해당 앱이 실행될 수 있다.

![intent](https://user-images.githubusercontent.com/39053068/107113316-9c864280-68a1-11eb-8ff1-14bf02946df1.png)

# 인텐트 구성요소

## 컴포넌트 이름
시작할 컴포넌트 이름을 넣는다. 이것이 있으면 명시적, 없으면 암시적 인텐트가 된다.
만약 인텐트로 서비스를 시작하려면 반드시 컴포넌트 이름을 명시해야만 한다.
형식은 패키지명이 포함된 클래스이름(com.example.ExampleActivity)이며 컴포넌트 이름을 [setComponent()](https://developer.android.com/reference/android/content/Intent#setComponent(android.content.ComponentName)), [setClass()](https://developer.android.com/reference/android/content/Intent#setClass(android.content.Context,%20java.lang.Class%3C?%3E)), [setClassName()](https://developer.android.com/reference/android/content/Intent#setClassName(java.lang.String,%20java.lang.String)) 아니면 인텐트 생성자를 통해 지정할 수 있다.

## 액션(Action)
수행할 일반적인 액션을 표시한 문자열이다. 브로드캐스트 인텐트의 경우 액션 명이 시스템을 통해 전파된다. 액션은 나머지 인텐트 파라미터인 data와 extras를 어떻게 취급할지를 결정한다.
* ACTION_VIEW

    * 사용자에게 보여줄 화면을 요청할때 쓰이는 액션이다.

* ACTION_SEND

    * 공유 인텐트로 알려져있으며 유저가 공유할 수 잇는 데이터를 제공할떄 사용한다.
이외 에도 다른 액션들이 정의되어 잇으며 자신만의 액션을 만들수도 있다.

## Data
인텐트에 담을 데이터를 나타내는 URI 혹은 MIME 타입이다.

## Category
인텐트를 보낼 컴포넌트에게 추가적인 정보를 제공한다.

## Extras

## Flags

### 종류

* FLAG_ACTIVITY_BROUGHT_TO_FRONT
  * 시스템 디폴트값, 같은 Task에 Activity가 있을 경우에 Activity 실행모드가 singleTask이면 자동으로 설정됨


* FLAG_ACTIVITY_CLEAR_WHEN_TASK_RESET
  * Task가 리셋될 때 플래그가 사용된 Activity부터 위의 Activity가 모두 삭제됨
Ex) ABCD → B call → AB


* FLAG_ACTIVITY_RESET_TASK_IF_NEEDED
  * 시스템에 의해 홈에서 사용자에 의해 백그라운드에 있던 Task가 포그라운드로 전환될 때에 항상 붙게 됨
Intent를 이용하여 새로운 Task를 생성하거나 존재하고 있는 Task를 포그라운드로 가져오는 경우가 아닌 경우에는 아무런 효과가 없다.


* FLAG_ACTIVITY_CLEAR_TOP
  * 호출하는 Activity가 스택에 있을 경우, 해당 Activity를 최상위로 올리면서, 그 위에 있던 Activity들을 모두 삭제하는 Flag
RootActivity와 동일한 Activity만 남긴 후 Stack에 쌓여 있는 나머지 Activity를 모두 onDestroy() 시키는 Flag
속성이 적용된 Activity는 onCreate()부터 시작됨
  * Ex) ABCDE → C call → ABC
  * cf) onCreate()가 아닌 재사용만 하고 싶을 경우, FLAG_ACTIVITY_SINGLE_TOP 속성과 같이 사용하면 됨


* FLAG_ACTIVITY_EXCLUDE_FROM_RECENTS
  * 최근 실행목록에 표시하지 않길 원하는 Activity가 있을 경우 사용하면 표시되지 않음


* FLAG_ACTIVITY_FORWARD_RESULT
  * startActivityForResult를 이용해서 Activity를 호출한 이후, 호출하는 쪽이 아닌 한번 더 거쳐서 Result를 받고 싶은 경우에 쓰임
  * Ex) A → B → C , C에서 setResult 설정, B에서 finish 하게 되면 A → C 로 값을 받을 수 있게 됨


* FLAG_ACTIVITY_LAUNCHED_FROM_HISTORY
  * 시스템에 의해서 설정되는 Flag, 최근 실행목록에서 실행되게 되면 자동으로 설정됨


* FLAG_ACTIVITY_MULTIPLE_TASK
  * FLAG_ACTIVITY_NEW_TASK와 함께 사용하여야 하며, 두 개의 Flag를 동시에 사용할 경우 Task는 재활용되지 않고 무조건 새로 생성되며, 피호출되는 Activity는 새로운 Task의 최상위 Activity가 됨


* FLAG_ACTIVITY_NEW_TASK
  * 새로운 Task를 생성하여 그 Task 안에 Activity를 추가할 때 사용
동일한 affinity가 있다면 그 task에 들어가게 됨
else 새로운 task에 들어감
단, FLAG_ACTIVITY_MULTIPLE_TASK와 같이 사용된다면 무조건 새로운 task에 들어가게 됨.

* FLAG_ACTIVITY_NO_ANIMATION
  * Activity 전환 시 애니메이션 무시


* FLAG_ACTIVITY_NO_HISTORY
  * Activity가 Stack에 쌓이지 않게 함, 로딩 화면(SplashActivity) 등에 사용
  * ⇒ 근데 이렇게 사용하면, 정말 stack에 남지않아서, 해당 액티비티에서 홈버튼을 눌러 홈화면으로 가면 stack에 해당 액티비티에 대한 기록이 없어 기존 화면으로 돌아갈 수가 없음 ....
  * ** Flag 외에, Manifest.xml 파일에서 아래와 같이 "noHistory=true"를 사용하는 것.
```
<activity  
            android:name=".login.SplashActivity"  
            android:theme="@style/SplashTheme"   
            android:noHistory="true"  
            android:screenOrientation="portrait">   
</activity>
```


* FLAG_ACTIVITY_SINGLE_TOP
  * 호출되는 Activity가 최상위에 있을 경우 해당 Activity를 다시 생성하지 않고, 있던 Activity를 다시 사용
cf) 동일한 Activity가 연속적으로 사용되어야만 Flag Activity가 적용됨
재사용 Activity는 onPause(), onNewIntent(), onResume() 순서로 동작하게 됨
Ex) ABC → C call → ABC


* FLAG_ACTIVITY_REORDER_TO_FRONT
  * 실행하고자 하는 Activity가 Task에 있으면생성하는 대신 순서를 가장 위로 올림
순서를 역전해서 올리기 때문에 잘못 사용하게 되면 Activity의 흐름이 꼬일 수 있는 문제점이 있다.


