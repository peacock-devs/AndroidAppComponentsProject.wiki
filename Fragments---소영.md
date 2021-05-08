<br/>

### 등장 배경 및 디자인 철학

* Android 3.0(API level 11)에 처음으로 도입

- 태블릿과 같은 대형 스크린에서 유연한 UI를 지원하기 위해
  - 아래 그림에서와 같이 태블릿에서는 2개의 Fragment를 동시에 보여줄 수 있고, 모바일에서는 1개의 Fragment씩 보임
- Fragment는 모듈식의 **재사용** 가능한 구조로 만들어야 함 => Fragment는 독립된 모듈로 재사용이 가능.
- 하나의 fragment에서 다른 fraagment를 직접 조작하게 만들면 안 된다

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

### Fragment 생명주기

![img](https://blog.kakaocdn.net/dn/cjG4Al/btqCgR02tfz/QgGnFzJHUeVLalglLiqEyk/img.png)Fragment의 생명주기 (출처: 구글 공식 문서)



Activity 생명주기와 유사해 보이지만, 자세히 보면 Activity의 생명주기 사이사이에 몇몇 함수들이 추가되어 있다. 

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

### Fragment 사용 시 주의사항  


- 생성 시 newInstance() 사용이유 + 파라미터를 생성자로 안넘기고 bundle 로 전달 이유
    - [재생성 때문](https://bsk2209.tistory.com/entry/Android-Fragment-newInstance%EB%A1%9C-%EC%83%9D%EC%84%B1%ED%95%98%EB%8A%94-%EC%9D%B4%EC%9C%A0)
    - Fragment는 기본 생성자만 사용해야 하는 이유([구글이 강력하게 권장하는](https://developer.android.com/reference/android/support/v4/app/Fragment.html?hl=ko))
        - Fragment가 재시작될 때 호출되는 것은 기본 생성자임. 따라서 데이터를 setArguments가 아닌 생성자의 변수로 넘기면 재시작 시 데이터가 복구가 안되기 때문에!!
        - Fragment가 재생성될 때 호출되는 함수 : Fragment[#instantiate(Context](https://m.blog.naver.com/BlogTagView.nhn?blogId=tpgns8488&pushNavigation=true&tagName=instantiate%28Context) context, String fname, **Bundle args**)
        - ==> 따라서, bundle을 넘겨 생성할 경우 액티비티가 파기될 때 onSaveInstance에 저장하지 않아도 데이터가 복구됨!
- 생성 시 액티비티에서 saveInstance가 null일 때만 생성하는 이유
    - configuration change가 발생할 때, fragment 내에서 화면 상태를 onSaveInstance에 저장을 하고, onViewCreated 등에서 복구를 하게되는데,
    - 만약 액티비티에서 saveinstance null 체크를 하지않게 되면 fragment가 이미 존재함에도 불구하고 새로 생성될 것임
    - ⇒ 이렇게 되면 configuration change가 발생했을 때 fragment 상태가 보존되지 않게됨.