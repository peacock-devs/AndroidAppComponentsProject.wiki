<br/>

## 개념 및 정의  

### Fragment란?
Fragment는 FragmentActivity 내의 어떤 동작 또는 사용자 인터페이스의 일부를 나타낸다. 여러 개의 프래그먼트를 하나의 액티비티에 결합하여 창이 여러 개인 UI를 빌드할 수 있으며, 하나의 프래그먼트를 여러 액티비티에서 재사용할 수 있다. 프래그먼트는 액티비티의 모듈식 섹션이라고 생각하면 된다. 이는 자체적인 수명 주기를 가지고, 자체 입력 이벤트를 수신하고, 액티비티 실행 중에 추가 및 삭제가 가능(다른 액티비티에 재사용할 수 있는 "하위 액티비티"와 같은 개념).

<br/>

### 등장 배경 및 디자인 철학

* Android 3.0(API level 11)에 처음으로 도입
* 태블릿과 같은 대형 스크린에서 유연한 UI를 지원하기 위해
    * 아래 그림에서와 같이 태블릿에서는 2개의 Fragment를 동시에 보여줄 수 있고, 모바일에서는 1개의 Fragment씩 보임
* Fragment는 모듈식의 **재사용** 가능한 구조로 만들어야 함 => Fragment는 독립된 모듈로 재사용이 가능.
* 하나의 fragment에서 다른 fraagment를 직접 조작하게 만들면 안 된다

![img](https://blog.kakaocdn.net/dn/sgzLR/btqClxNztmH/zaCd8P8xwYgLyqHV1C9kek/img.png)

<br/>

### Fragment는 언제 사용할 수 있을까?

* 태블릿과 같은 큰 화면에서
- Tab layouts
- BottomBar Navigation
- Dialog Fragment
- 재사용되는 화면일 경우
- 등등 

<br/>

## 생명주기

### Fragment 생명주기

![img](https://developer.android.com/images/guide/fragments/fragment-view-lifecycle.png)

![img](https://developer.android.com/images/guide/fragments/stop-save-order.png)


일반적으로 Fragment를 사용할 때 `onCreate()`, `onCreateView()`, `onPause()`는 아래와 같은 이유로 구현해주는 것이 좋다.


**`onCreate()`**

: Fragment를 생성할 때 호출됨.

Fragment가 멈추고(paused or stopped) 새로 시작(resumed)될 때

유지하고 싶은 것들은 여기에서 초기화를 해야 함.

(예를 들어, 화면 회전이나 process kill 당했을 때 등)

 

**`onCreateView()`**

: Fragment에 레이아웃을 그리고 싶다면 여기서 반드시 view를 리턴해야 한다. 만약 fragment에서 UI가 필요 없다면 null을 리턴하면 된다.

```
override fun onCreateView(
            inflater: LayoutInflater,
            container: ViewGroup?,
            savedInstanceState: Bundle?
    ): View {
        // Inflate the layout for this fragment
        val view = inflater.inflate(R.layout.example_fragment, container, false)
        return view
    }
```

 

**`onPause()`** 

: 사용자가 fragment를 떠날 때 호출됨. 

onPause에서는 fragment가 일부 보임. 즉 화면의 일부만 가려졌을 때.

사용자가 그대로 화면을 떠날 수도 있기 때문에 유지해야 하는 변경 사항들은 여기서 처리해줘야 함.

<br/>

### Activity 와 Fragment 의 생명주기 차이 

![img](https://blog.kakaocdn.net/dn/zsxkm/btqCn119RKM/viPHXWOHgkBGJzVsiWbYUK/img.png)


위 그림은 Activity와 Fragment의 생명주기의 관계를 잘 나타내고 있다. Activity와 Fragment의 생명주기는 거의 비슷하지만, Fragment에만 존재하는 생명주기는 아래와 같다.
 
* **`onAttach()`** : Fragment가 Activity에 추가되었을 때 호출됨 (Activity가 전달됨)
* **`onCreateView()`** : Fragment의 view를 그릴 때 호출됨
* **`onActivityCreated()`** : 함수명 그대로 Activity의 onCreate()가 리턴됐을 때 호출됨
* **`onDestroyView()`** : onCreateView()와 반대로 Fragment의 view가 지워질 때 호출됨
* **`onDetach()`** : onAttach()와 반대로 Activity에서 제거될 때 호출됨
 
추가로 Activity와 Fragment의 backstack 처리에는 아래와 같은 차이점이 있다.

* Activity는 back stack(뒤로 가기)을 알아서 저장해주는 반면, Fragment는 addBackStack() 함수를 써서 back stack을 저장해줘야 한다. Fragment에서 addBackStack()을 사용하지 않으면 back stack은 저장되지 않음. 즉, 뒤로 가기가 자동으로 안 된다는 거.

<br/>

### 직접 Activity와 Fragment의 생명주기가 어떻게 동작하는지 로그로 찍어보자

#### 시나리오

![img](https://blog.kakaocdn.net/dn/MoB9U/btqCn0iNQ3Q/GlZi8uOWU5sBK0pIRenHPK/img.png)


#### 1️⃣ 1번 과정 : MainActivity 시작

![img](https://blog.kakaocdn.net/dn/wQOCq/btqClxVJscY/NvR8LyXgumcYXu2CK1EjTk/img.png)1번 과정에서 발생한 로그


#### 2️⃣ 2번 과정 : FragmentAcvity로 이동, FragmentAcvity에서는 FragmentA 시작

아래 로그를 보면, 예상과는 달랐던 것은 FragmentActivity와 FragmentA모두 resume() 된 후에 MainActivity의 onStop()이 호출된다는 점이다. 

![img](https://blog.kakaocdn.net/dn/onBIV/btqCpRFF3MK/7GWyqHD0rRqV21CXhfxQ3k/img.png)2번 과정에서 발생한 로그
 

#### 3️⃣ 3번 과정 : FragmentActivity에서 FragmentA를 FragmentB로 교체

FragmentB로 교체하면 FragmentA가 모두 종료되고 이동하는 것이 아닌, FragmentB의 onAttach, onCreate()가 먼저 호출되고 FragmentA가 종료되는 것을 볼 수 있다. 

![img](https://blog.kakaocdn.net/dn/wiau4/btqCjRUD5sp/yx3Wm9Qh1PZH8bfuqXEfB1/img.png)3번 과정에서 발생한 로그


#### 4️⃣ 4번 과정 : FragmentActivity에서 뒤로 가기 버튼을 눌러 다시 MainActivity로 돌아감

이 과정 역시, MainActivity가 다시 시작된 후에 FragmentActivity와 FragmentB가 완전히 종료된다. 잘 알아두자.

![img](https://blog.kakaocdn.net/dn/bKaoP6/btqCjQ9dsjL/I2aBbrKcbvvKkrMVma82C0/img.png)4번 과정에서 발생한 로그


<br/>

## 사용 및 관리

### 액티비티에 프래그먼트 추가하는법

1. 액티비티 레이아웃안에 프래그먼트 선언
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="horizontal"
    android:layout_width="match_parent"
    android:layout_height="match_parent">
    <fragment android:name="com.example.news.ArticleListFragment"
            android:id="@+id/list"
            android:layout_weight="1"
            android:layout_width="0dp"
            android:layout_height="match_parent" />
    <fragment android:name="com.example.news.ArticleReaderFragment"
            android:id="@+id/viewer"
            android:layout_weight="2"
            android:layout_width="0dp"
            android:layout_height="match_parent" />
</LinearLayout>
```
2. 프로그래밍 방식으로 시존 ViewGroup에 프래그먼트 추가
```kotlin
val fragmentManager = supportFragmentManager
val fragmentTransaction = fragmentManager.beginTransaction()

val fragment = ExampleFragment()
fragmentTransaction.add(R.id.fragment_container, fragment)
fragmentTransaction.commit()
```

<br/>

### Fragment 관리
Activity 내의 fragment를 관리하려면 `FragmentManager`를 사용해야 한다. 이것을 가져오려면 activity에서 `getSupportFragmentManager()`를 호출
`FragmentManager`를 가지고 할 수 있는 여러 가지 일은 아래와 같다.
* 액티비티 내에 존재하는 프래그먼트를 `findFragmentById()`로 가져오거나(액티비티 레이아웃 내에서 UI를 제공하는 프래그먼트의 경우) 또는 findFragmentByTag()로 가져온다(UI를 제공하거나 하지 않는 프래그먼트의 경우)
* `popBackStack()`을 사용하여 프래그먼트를 백 스택에서 꺼냄
* 백 스택에 변경 내용이 있는지 알아보기 위해 addOnBackStackChangedListener()로 리스너를 등록
이전 섹션에서 설명한 바와 같이 `FragmentManager`를 사용해도 `FragmentTransaction`을 열 수 있다. 이렇게 하면 프래그먼트 추가, 제거 등의 트랜잭션을 수행할 수 있다.

<br/>

### Activity와의 통신
Fragment는 FragmentActivity로부터 독립적인 객체로 구현되었고 여러 개의 액티비티 안에서 사용할 수 있는 것이 사실이지만, 프래그먼트의 주어진 인스턴스는 그것을 포함하고 있는 액티비티에 직접적으로 연결되어 있다.
구체적으로 말하면, 이 프래그먼트는 getActivity()를 사용하여 FragmentActivity 인스턴스에 액세스하고 액티비티 레이아웃에서 뷰를 찾는 등의 작업을 손쉽게 수행할 수 있다 

```kotlin
val listView: View? = activity?.findViewById(R.id.list)
```
이와 마찬가지로 액티비티도 프래그먼트 안의 메서드를 호출할 수 있다. 그러려면 FragmentManager에서 Fragment에 대한 참조를 가져와야 하는데, 이때 `findFragmentById()` 또는 `findFragmentByTag()`를 사용. 
```kotlin
val fragment = supportFragmentManager.findFragmentById(R.id.example_fragment) as ExampleFragment
```

<br/>

### Activity에 대한 이벤트 콜백 생성

어떤 경우에는 액티비티 및/또는 액티비티가 호스팅하는 다른 프래그먼트로 이벤트 또는 데이터를 공유하는 데 프래그먼트가 필요할 수 있다. 데이터를 공유하려면 공유된 `ViewModel`을 생성한다.  ViewModel로 처리할 수 없는 이벤트를 전달해야 할 경우 프래그먼트 안에서 콜백 인터페이스를 정의하고 호스트 액티비티가 이를 구현하도록 요구할 수 있다. 액티비티가 인터페이스를 통해 콜백을 수신하면, 필요에 따라 그 정보를 레이아웃 내의 다른 프래그먼트와 공유할 수 있다.
예를 들어 어떤 뉴스 애플리케이션은 액티비티 하나에 프래그먼트가 두 개 있다. 하나는 기사 목록을 표시(프래그먼트 A)하고 다른 하나는 기사 하나를 표시(프래그먼트 B)하는 경우, 목록 항목이 선택되면 프래그먼트 A가 액티비티에 알려야 프래그먼트 B에 해당 기사를 표시하라고 알릴 수 있다. 이 경우, `OnArticleSelectedListener` 인터페이스는 프래그먼트 A 내부에 선언된다.
```kotlin
public class FragmentA : ListFragment() {
    ...
    // Container Activity must implement this interface
    interface OnArticleSelectedListener {
        fun onArticleSelected(articleUri: Uri)
    }
    ...
}

```

그러면 프래그먼트를 호스팅하는 액티비티가 `OnArticleSelectedListener` 인터페이스를 구현하고 `onArticleSelected()`를 재정의하여 프래그먼트 A로부터 발생한 이벤트를 프래그먼트 B에 알린다. 호스트 액티비티가 이 인터페이스를 구현하게 하려면 프래그먼트 A의 `onAttach()` 콜백 메서드(프래그먼트를 액티비티에 추가할 때 시스템이 호출하는 메서드)가 `OnArticleSelectedListener`의 인스턴스를 생성해야 한다. 이때 Activity로 전달되는 `onAttach()`를 형변환하는 방법을 사용합니다.

```kotlin
public class FragmentA : ListFragment() {

    var listener: OnArticleSelectedListener? = null
    ...
    override fun onAttach(context: Context) {
        super.onAttach(context)
        listener = context as? OnArticleSelectedListener
        if (listener == null) {
            throw ClassCastException("$context must implement OnArticleSelectedListener")
        }

    }
    ...
}
```
액티비티가 인터페이스를 구현하지 않았다면 프래그먼트가 ClassCastException를 발생시킨다. 성공 시에는 mListener 멤버가 액티비티의 OnArticleSelectedListener 구현에 대한 참조를 보유하므로, 프래그먼트 A가 액티비티와 이벤트를 공유할 수 있습니다. 이때 OnArticleSelectedListener 인터페이스가 정의한 메서드를 호출하는 방법을 사용한다. 예를 들어 프래그먼트 A가 ListFragment의 확장인 경우, 사용자가 목록 항목을 클릭할 때마다 시스템이 프래그먼트 안의 onListItemClick()을 호출하고, 그러면 이것이 onArticleSelected()를 호출하여 해당 이벤트를 액티비티와 공유한다.

```kotlin
public class FragmentA : ListFragment() {

    var listener: OnArticleSelectedListener? = null
    ...
    override fun onListItemClick(l: ListView, v: View, position: Int, id: Long) {
        // Append the clicked item's row ID with the content provider Uri
        val noteUri: Uri = ContentUris.withAppendedId(ArticleColumns.CONTENT_URI, id)
        // Send the event and Uri to the host activity
        listener?.onArticleSelected(noteUri)
    }
    ...
}

```
onListItemClick()에 전달된 id 매개변수는 클릭한 항목의 행 ID이며, 액티비티(또는 다른 프래그먼트)가 이것을 사용해 애플리케이션의 `ContentProvider`에서 기사를 가져온다.

<br/>

## 주의사항  

#### 생성 시 newInstance() 사용이유 + 파라미터를 생성자로 안넘기고 bundle 로 전달 이유
- [재생성 때문](https://bsk2209.tistory.com/entry/Android-Fragment-newInstance%EB%A1%9C-%EC%83%9D%EC%84%B1%ED%95%98%EB%8A%94-%EC%9D%B4%EC%9C%A0)
- Fragment는 기본 생성자만 사용해야 하는 이유([구글이 강력하게 권장하는](https://developer.android.com/reference/android/support/v4/app/Fragment.html?hl=ko))
    - Fragment가 재시작될 때 호출되는 것은 기본 생성자임. 따라서 데이터를 setArguments가 아닌 생성자의 변수로 넘기면 재시작 시 데이터가 복구가 안되기 때문에!!
    - Fragment가 재생성될 때 호출되는 함수 : Fragment[#instantiate(Context](https://m.blog.naver.com/BlogTagView.nhn?blogId=tpgns8488&pushNavigation=true&tagName=instantiate%28Context) context, String fname, **Bundle args**)
    - ==> 따라서, bundle을 넘겨 생성할 경우 액티비티가 파기될 때 onSaveInstance에 저장하지 않아도 데이터가 복구됨!
#### 생성 시 액티비티에서 saveInstance가 null일 때만 생성하는 이유
- configuration change가 발생할 때, fragment 내에서 화면 상태를 onSaveInstance에 저장을 하고, onViewCreated 등에서 복구를 하게되는데,
- 만약 액티비티에서 saveinstance null 체크를 하지않게 되면 fragment가 이미 존재함에도 불구하고 새로 생성될 것임
- ⇒ 이렇게 되면 configuration change가 발생했을 때 fragment 상태가 보존되지 않게됨.

----

### Reference
* https://developer.android.com/guide/fragments
* https://bsk2209.tistory.com/entry/Android-Fragment-newInstance%EB%A1%9C-%EC%83%9D%EC%84%B1%ED%95%98%EB%8A%94-%EC%9D%B4%EC%9C%A0
* https://developer.android.com/reference/android/support/v4/app/Fragment.html?hl=ko