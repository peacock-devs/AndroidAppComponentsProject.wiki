# Fragment란?
Fragment는 FragmentActivity 내의 어떤 동작 또는 사용자 인터페이스의 일부를 나타냅니다. 여러 개의 프래그먼트를 하나의 액티비티에 결합하여 창이 여러 개인 UI를 빌드할 수 있으며, 하나의 프래그먼트를 여러 액티비티에서 재사용할 수 있습니다. 프래그먼트는 액티비티의 모듈식 섹션이라고 생각하면 됩니다. 이는 자체적인 수명 주기를 가지고, 자체 입력 이벤트를 수신하고, 액티비티 실행 중에 추가 및 삭제가 가능합니다(다른 액티비티에 재사용할 수 있는 "하위 액티비티"와 같은 개념).

# Fragment 생명주기
![246FB73355B6FDE827](https://user-images.githubusercontent.com/39053068/116029500-7730f580-a694-11eb-97a4-87a6dba8a64e.png)

## 액티비티에 프래그먼트 추가하는법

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

# Fragment 관리
액티비티 내의 프래그먼트를 관리하려면 FragmentManager를 사용해야 합니다. 이것을 가져오려면 액티비티에서 getSupportFragmentManager()를 호출하세요.
가령 FragmentManager를 가지고 할 수 있는 여러 가지 일은 다음과 같습니다.
• 액티비티 내에 존재하는 프래그먼트를 findFragmentById()로 가져오거나(액티비티 레이아웃 내에서 UI를 제공하는 프래그먼트의 경우) 또는 findFragmentByTag()로 가져옵니다(UI를 제공하거나 하지 않는 프래그먼트의 경우).
• popBackStack()을 사용하여 프래그먼트를 백 스택에서 꺼냅니다(사용자가 Back 명령을 시뮬레이션).
• 백 스택에 변경 내용이 있는지 알아보기 위해 addOnBackStackChangedListener()로 리스너를 등록합니다.
이 메서드 및 그 외에 다른 메서드에 대한 자세한 내용은 FragmentManager 클래스 문서를 참조하세요.
이전 섹션에서 설명한 바와 같이 FragmentManager를 사용해도 FragmentTransaction을 열 수 있습니다. 이렇게 하면 프래그먼트 추가, 제거 등의 트랜잭션을 수행할 수 있습니다.

## 액티비티와의 통신
Fragment는 FragmentActivity로부터 독립적인 객체로 구현되었고 여러 개의 액티비티 안에서 사용할 수 있는 것이 사실이지만, 프래그먼트의 주어진 인스턴스는 그것을 포함하고 있는 액티비티에 직접적으로 연결되어 있습니다.
구체적으로 말하면, 이 프래그먼트는 getActivity()를 사용하여 FragmentActivity 인스턴스에 액세스하고 액티비티 레이아웃에서 뷰를 찾는 등의 작업을 손쉽게 수행할 수 

```kotlin
val listView: View? = activity?.findViewById(R.id.list)
```
이와 마찬가지로 액티비티도 프래그먼트 안의 메서드를 호출할 수 있습니다. 그러려면 FragmentManager에서 Fragment에 대한 참조를 가져와야 하는데, 이때 findFragmentById() 또는 findFragmentByTag()를 사용합니다. 예를 들면 다음과 같습니다.
```kotlin
val fragment = supportFragmentManager.findFragmentById(R.id.example_fragment) as ExampleFragment
```

## 액티비티에 대한 이벤트 콜백 생성

어떤 경우에는 액티비티 및/또는 액티비티가 호스팅하는 다른 프래그먼트로 이벤트 또는 데이터를 공유하는 데 프래그먼트가 필요할 수 있습니다. 데이터를 공유하려면 공유된 ViewModel을 생성합니다. 이 내용은 ViewModel 가이드의 프래그먼트 간 데이터 공유 섹션에서 간략히 설명합니다. ViewModel로 처리할 수 없는 이벤트를 전달해야 할 경우 프래그먼트 안에서 콜백 인터페이스를 정의하고 호스트 액티비티가 이를 구현하도록 요구할 수 있습니다. 액티비티가 인터페이스를 통해 콜백을 수신하면, 필요에 따라 그 정보를 레이아웃 내의 다른 프래그먼트와 공유할 수 있습니다.
예를 들어 어떤 뉴스 애플리케이션은 액티비티 하나에 프래그먼트가 두 개 있습니다. 하나는 기사 목록을 표시(프래그먼트 A)하고 다른 하나는 기사 하나를 표시(프래그먼트 B)하는 경우, 목록 항목이 선택되면 프래그먼트 A가 액티비티에 알려야 프래그먼트 B에 해당 기사를 표시하라고 알릴 수 있습니다. 이 경우, OnArticleSelectedListener 인터페이스는 프래그먼트 A 내부에 선언됩니다.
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

그러면 프래그먼트를 호스팅하는 액티비티가 OnArticleSelectedListener 인터페이스를 구현하고 onArticleSelected()를 재정의하여 프래그먼트 A로부터 발생한 이벤트를 프래그먼트 B에 알립니다. 호스트 액티비티가 이 인터페이스를 구현하게 하려면 프래그먼트 A의 onAttach() 콜백 메서드(프래그먼트를 액티비티에 추가할 때 시스템이 호출하는 메서드)가 OnArticleSelectedListener의 인스턴스를 생성해야 합니다. 이때 Activity로 전달되는 onAttach()를 형변환하는 방법을 사용합니다.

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
액티비티가 인터페이스를 구현하지 않았다면 프래그먼트가 ClassCastException를 발생시킵니다. 성공 시에는 mListener 멤버가 액티비티의 OnArticleSelectedListener 구현에 대한 참조를 보유하므로, 프래그먼트 A가 액티비티와 이벤트를 공유할 수 있습니다. 이때 OnArticleSelectedListener 인터페이스가 정의한 메서드를 호출하는 방법을 사용합니다. 예를 들어 프래그먼트 A가 ListFragment의 확장인 경우, 사용자가 목록 항목을 클릭할 때마다 시스템이 프래그먼트 안의 onListItemClick()을 호출하고, 그러면 이것이 onArticleSelected()를 호출하여 해당 이벤트를 액티비티와 공유합니다.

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
onListItemClick()에 전달된 id 매개변수는 클릭한 항목의 행 ID이며, 액티비티(또는 다른 프래그먼트)가 이것을 사용해 애플리케이션의 ContentProvider에서 기사를 가져옵니다.
콘텐츠 제공자 사용법에 대한 자세한 내용은 콘텐츠 제공자 문서를 참조하세요.

## 앱 바에 항목 추가
프래그먼트는 onCreateOptionsMenu()를 구현하여 액티비티의 옵션 메뉴에(결과적으로 앱 바에도) 메뉴 항목을 추가할 수 있습니다. 이 메서드가 호출을 수신하게 하려면, setHasOptionsMenu() 중에 onCreate()를 호출하여 프래그먼트가 옵션 메뉴에 항목을 추가하고자 한다는 것을 나타내야 합니다. 그렇지 않으면 해당 프래그먼트가 onCreateOptionsMenu()로의 호출을 받지 못하게 됩니다.
그런 다음, 프래그먼트로부터 옵션 메뉴에 추가하는 모든 항목이 기존의 메뉴 항목에 추가됩니다. 메뉴 항목을 선택하면 해당 프래그먼트는 onOptionsItemSelected() 콜백도 수신하게 됩니다.
또한 registerForContextMenu()를 호출하는 방법으로 프래그먼트 레이아웃에 뷰를 등록하여 컨텍스트 메뉴를 제공할 수도 있습니다. 사용자가 컨텍스트 메뉴를 열면, 해당 프래그먼트는 onCreateContextMenu() 호출을 수신합니다. 사용자가 항목을 선택하면, 해당 프래그먼트는 onContextItemSelected() 호출을 수신합니다.
참고: 프래그먼트는 추가한 각 메뉴 항목이 선택될 때 콜백을 수신하지만, 사용자가 메뉴 항목을 선택할 때 그에 상응하는 콜백을 가장 처음 받는 것은 액티비티입니다. 액티비티가 구현한 항목 선택 시 콜백이 선택된 항목을 처리하지 않는 경우, 해당 이벤트는 프래그먼트의 콜백으로 전달됩니다. 이는 옵션 메뉴와 컨텍스트 메뉴에 모두 해당됩니다.
메뉴에 대한 자세한 내용은 메뉴 개발자 가이드와 앱 바 교육 과정을 참조하세요.
