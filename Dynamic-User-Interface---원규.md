# Recycler View
안드로이드 5.0부터 생겼으며 여러개의 데이터를 스크롤 가능한 목록으로 보여준다.
개별 요소를 재활용한다. 아이템이 스크롤로 화면을 벗어나면 RecyclerView는 그것을 파괴하지 않는 대신 화면에 위치한 새로운 아이템을 위한 뷰로 재사용한다. 
이것은 성능을 향상시키고 앱의 응답성과 배터리 소모를 줄인다.

## 쓰는 이유

기존 ListView는 어뎁터에서 아이템 View 안에 요소를 findViewById()를 써서 자주 호출했다. 그래서 성능이 좋지 않았다.
Recycler View는 ViewHolder 패턴을 쓴다. ViewHolder 클래스를 생성하여 아이템 View와 그 안에 View까지 한번의 관리한다.

## 키 클래스
* RecyclerView는 데이터에 해당하는 뷰를 포함하는 ViewGroup이다. 그것은 뷰이기도해서 다른 UI요소를 추가하는 방식으로 레이아웃에 추가합니다.
* 목록의 각 개별 요소는 뷰 홀더 객체에 의해 정의됩니다. 뷰 홀더가 생성될때는 연결된 데이터가 없습니다. 뷰 홀더가 생성되면 Recycler View는 뷰 홀더를 데이터에 바인딩합니다. RecyclerView.ViewHolder를 상속하여 뷰 홀더를 정의합니다.
* RecyclerView는 어댑터에서 메서드를 호출하여 이러한 뷰를 요청하고 뷰를 데이터에 바인딩합니다. RecyclerView.Adapter를 확장하여 어댑터를 정의합니다.
* 레이아웃 매니저는 목록의 개별 요소를 정렬합니다. RecyclerView 라이브러리에서 제공하는 레이아웃 매니저 중 하나를 사용하거나 직접 정의 할 수 있습니다. 레이아웃 매니저는 모두 라이브러리의 LayoutManager 추상 클래스를 기반으로합니다.

## RecyclerView 구현하는법
* 우선, 목록이나 그리드가 어떻게 보일지 결정하십시오. 일반적으로 RecyclerView 라이브러리의 표준 레이아웃 매니저 중 하나를 사용할 수 있습니다.
* 각각의 요소가 목록안에서 어떻게 보이고 기능할지 디자인한다. 이에 따라 ViewHolder 클래스를 상속한다. 리스트 아이템에 관한 모든 기능을 제공 받을 수 있다.
view holder는 view를 감싸고 이 뷰는 RecyclerView가 관리한다.

## 레이아웃 매니저
* LinearLayoutManager는 항목을 1 차원 목록으로 정렬합니다
* GridLayoutManager는 모든 항목을 2 차원 격자로 정렬합니다.
  * 그리드가 세로로 배열 된 경우 GridLayoutManager는 각 행의 모든 ​​요소가 동일한 너비와 높이를 갖도록 시도하지만 다른 행은 서로 다른 높이를 가질 수 있습니다.
  * 그리드가 가로로 배열 된 경우 GridLayoutManager는 각 열의 모든 요소가 동일한 너비와 높이를 갖도록 시도하지만 다른 열은 서로 다른 너비를 가질 수 있습니다.
* StaggeredGridLayoutManager는 LinearLayoutManager와 비슷하지만 세로 그리드에서 아이템 행이 같은 높이를 가져야만 하는 제한이 없습니다. 또 가로 그리드에서 같은 열에서 같은 너비를 가져야만 한다는 제한도 없습니다.

## 어뎁터와 뷰홀더 구현하기

레이아웃을 결정한 후에는 Adapter 및 ViewHolder를 구현해야합니다. 이 두 클래스는 함께 작동하여 데이터가 표시되는 방식을 정의합니다. ViewHolder는 목록의 개별 항목에 대한 레이아웃을 포함하는 View를 둘러싼 래퍼입니다. **어댑터는 필요에 따라 ViewHolder 개체를 만들고 이러한 View에 대한 데이터도 설정합니다.** 뷰를 데이터에 연결하는 프로세스를 바인딩이라고합니다. 어댑터를 정의 할 때 세 가지 주요 방법을 재정의해야합니다.

* onCreateViewHolder () : RecyclerView는 새 ViewHolder를 만들어야 할 때마다 이 메서드를 호출합니다. 이 메서드는 ViewHolder 및 관련 뷰를 만들고 초기화하지만 뷰의 내용을 채우지 않습니다. ViewHolder는 아직 특정 데이터에 바인딩되지 않았습니다.
* onBindViewHolder () : RecyclerView는이 메서드를 호출하여 ViewHolder를 데이터와 연결합니다. 이 메서드는 적절한 데이터를 가져오고 데이터를 사용하여 뷰 홀더의 레이아웃을 채 웁니다. 예를 들어 RecyclerView가 이름 목록을 표시하는 경우 메서드는 목록에서 적절한 이름을 찾아 뷰 홀더의 TextView 위젯을 채울 수 있습니다. * ㅎ* * * getItemCount () : RecyclerView는이 메서드를 호출하여 데이터 세트의 크기를 가져옵니다. 예를 들어 주소록 앱에서 이것은 총 주소 수일 수 있습니다. RecyclerView는이를 사용하여 표시 할 수있는 항목이 더 이상 없을 때를 결정합니다. 

다음은 데이터 목록을 표시하는 중첩 된 ViewHolder가있는 간단한 어댑터의 일반적인 예입니다. 이 경우 RecyclerView는 간단한 텍스트 요소 목록을 표시합니다. 어댑터에는 ViewHolder 요소에 대한 텍스트가 포함 된 문자열 배열이 전달됩니다.

```kotlin
class CustomAdapter(private val dataSet: Array<String>) :
        RecyclerView.Adapter<CustomAdapter.ViewHolder>() {

    /**
     * Provide a reference to the type of views that you are using
     * (custom ViewHolder).
     */
    class ViewHolder(view: View) : RecyclerView.ViewHolder(view) {
        val textView: TextView

        init {
            // Define click listener for the ViewHolder's View.
            textView = view.findViewById(R.id.textView)
        }
    }

    // Create new views (invoked by the layout manager)
    override fun onCreateViewHolder(viewGroup: ViewGroup, viewType: Int): ViewHolder {
        // Create a new view, which defines the UI of the list item
        val view = LayoutInflater.from(viewGroup.context)
                .inflate(R.layout.text_row_item, viewGroup, false)

        return ViewHolder(view)
    }

    // Replace the contents of a view (invoked by the layout manager)
    override fun onBindViewHolder(viewHolder: ViewHolder, position: Int) {

        // Get element from your dataset at this position and replace the
        // contents of the view with that element
        viewHolder.textView.text = dataSet[position]
    }

    // Return the size of your dataset (invoked by the layout manager)
    override fun getItemCount() = dataSet.size

}
```


각각의 뷰 아이템은 평소와 같이 XML 레이아웃 파일에 정의됩니다. 이 경우 앱에는 다음과 같은 text_row_item.xml 파일이 있습니다.


```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="@dimen/list_item_height"
    android:layout_marginLeft="@dimen/margin_medium"
    android:layout_marginRight="@dimen/margin_medium"
    android:gravity="center_vertical">

    <TextView
        android:id="@+id/textView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/element_text"/>
</FrameLayout>
```

# 더 나아가서...
특정 요구에 맞게 RecyclerView 개체를 커스텀할 수 있습니다. RecyclerView로 동적 목록 만들기에 설명 된 표준 클래스는 대부분의 개발자가 필요로하는 모든 기능을 제공합니다. 많은 경우에 필요한 유일한 사용자 지정은 각 뷰 홀더에 대한 뷰를 디자인하고 해당 뷰를 적절한 데이터로 업데이트하는 코드를 작성하는 것입니다. 그러나 앱에 특정 요구 사항이있는 경우 다양한 방법으로 표준 동작을 수정할 수 있습니다.

## 레이아웃 수정ayoutManager는 각 행의 모든 ​​요소가 동일한 너비와 높이를 갖도록 시도하지만 다른 행은 서로 다른 높이를 가질 수 있습니다.
  * 그리드가 가로로 배열 된 경우 GridLayoutManager는 각 열의 모든 요소가 동일한 너비와 높이를 갖도록 시도하지만 다른 열은 서로 다른 너비를 가질 수 있습니다.
* StaggeredGridLayoutManager는 LinearLayoutManager와 비슷하지만 세로 그리드에서 아이템 행이 같은 높이를 가져야만 하는 제한이 없습니다. 또 가로 그리드에서 같은 열에서 같은 너비를 가져야만 한다는 제한도 없습니다.

## 어뎁터와 뷰홀더 구현하기

레이아웃을 결정한 후에는 Adapter 및 ViewHolder를 구현해야합니다. 이 두 클래스는 함께 작동하여 데이터가 표시되는 방식을 정의합니다. ViewHolder는 목록의 개별 항목에 대한 레이아웃을 포함하는 View를 둘러싼 래퍼입니다. **어댑터는 필요에 따라 ViewHolder 개체를 만들고 이러한 View에 대한 데이터도 설정합니다.** 뷰를 데이터에 연결하는 프로세스를 바인딩이라고합니다. 어댑터를 정의 할 때 세 가지 주요 방법을 재정의해야합니다.

* onCreateViewHolder () : RecyclerView는 새 ViewHolder를 만들어야 할 때마다 이 메서드를 호출합니다. 이 메서드는 ViewHolder 및 관련 뷰를 만들고 초기화하지만 뷰의 내용을 채우지 않습니다. ViewHolder는 아직 특정 데이터에 바인딩되지 않았습니다.
* onBindViewHolder () : RecyclerView는이 메서드를 호출하여 ViewHolder를 데이터와 연결합니다. 이 메서드는 적절한 데이터를 가져오고 데이터를 사용하여 뷰 홀더의 레이아웃을 채 웁니다. 예를 들어 RecyclerView가 이름 목록을 표시하는 경우 메서드는 목록에서 적절한 이름을 찾아 뷰 홀더의 TextView 위젯을 채울 수 있습니다. * ㅎ* * * getItemCount () : RecyclerView는이 메서드를 호출하여 데이터 세트의 크기를 가져옵니다. 예를 들어 주소록 앱에서 이것은 총 주소 수일 수 있습니다. RecyclerView는이를 사용하여 표시 할 수있는 항목이 더 이상 없을 때를 결정합니다. 

다음은 데이터 목록을 표시하는 중첩 된 ViewHolder가있는 간단한 어댑터의 일반적인 예입니다. 이 경우 RecyclerView는 간단한 텍스트 요소 목록을 표시합니다. 어댑터에는 ViewHolder 요소에 대한 텍스트가 포함 된 문자열 배열이 전달됩니다.

```kotlin
class CustomAdapter(private val dataSet: Array<String>) :
        RecyclerView.Adapter<CustomAdapter.ViewHolder>() {

    /**
     * Provide a reference to the type of views that you are using
     * (custom ViewHolder).
     */
    class ViewHolder(view: View) : RecyclerView.ViewHolder(view) {
        val textView: TextView

        init {
            // Define click listener for the ViewHolder's View.
            textView = view.findViewById(R.id.textView)
        }
    }

    // Create new views (invoked by the layout manager)
    override fun onCreateViewHolder(viewGroup: ViewGroup, viewType: Int): ViewHolder {
        // Create a new view, which defines the UI of the list item
        val view = LayoutInflater.from(viewGroup.context)
                .inflate(R.layout.text_row_item, viewGroup, false)

        return ViewHolder(view)
    }

    // Replace the contents of a view (invoked by the layout manager)
    override fun onBindViewHolder(viewHolder: ViewHolder, position: Int) {

        // Get element from your dataset at this position and replace the
        // contents of the view with that element
        viewHolder.textView.text = dataSet[position]
    }

    // Return the size of your dataset (invoked by the layout manager)
    override fun getItemCount() = dataSet.size

}
```


각각의 뷰 아이템은 평소와 같이 XML 레이아웃 파일에 정의됩니다. 이 경우 앱에는 다음과 같은 text_row_item.xml 파일이 있습니다.


```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="@dimen/list_item_height"
    android:layout_marginLeft="@dimen/margin_medium"
    android:layout_marginRight="@dimen/margin_medium"
    android:gravity="center_vertical">

    <TextView
        android:id="@+id/textView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/element_text"/>
</FrameLayout>
```

# 더 나아가서...
특정 요구에 맞게 RecyclerView 개체를 커스텀할 수 있습니다. RecyclerView로 동적 목록 만들기에 설명 된 표준 클래스는 대부분의 개발자가 필요로하는 모든 기능을 제공합니다. 많은 경우에 필요한 유일한 사용자 지정은 각 뷰 홀더에 대한 뷰를 디자인하고 해당 뷰를 적절한 데이터로 업데이트하는 코드를 작성하는 것입니다. 그러나 앱에 특정 요구 사항이있는 경우 다양한 방법으로 표준 동작을 수정할 수 있습니다.

## 레이아웃 수정
RecyclerView는 레이아웃 관리자를 사용하여 화면에 개별 항목을 배치하고 더 이상 사용자에게 표시되지 않는 항목보기를 재사용 할시기를 결정합니다. 뷰를 재사용 (또는 재활용)하기 위해 레이아웃 관리자는 어댑터에게 뷰의 내용을 데이터 세트의 다른 요소로 대체하도록 요청할 수 있습니다. 이러한 방식으로 뷰를 재활용하면 불필요한 뷰 생성을 피하거나 값 비싼 findViewById () 조회를 수행하여 성능이 향상됩니다. Android 지원 라이브러리에는 세 가지 표준 레이아웃 관리자가 포함되어 있으며 각 관리자는 다양한 사용자 지정 옵션을 제공합니다. 
* LinearLayoutManager는 항목을 1 차원 목록으로 정렬합니다. LinearLayoutManager와 함께 RecyclerView를 사용하면 이전 ListView 레이아웃과 같은 기능이 제공됩니다. * GridLayoutManager는 바둑판의 사각형과 같은 2 차원 격자로 항목을 정렬합니다. GridLayoutManager와 함께 RecyclerView를 사용하면 이전 GridView 레이아웃과 같은 기능이 제공됩니다. 
* StaggeredGridLayoutManager는 미국 국기의 별처럼 각 열이 이전 열과 약간 오프셋 된 2 차원 격자로 항목을 정렬합니다.
 이러한 레이아웃 관리자가 필요에 맞지 않으면 RecyclerView.LayoutManager 추상 클래스를 확장하여 직접 만들 수 있습니다.

## 아이템 애니메이션 추가하기클래스
* RecyclerView는 데이터에 해당하는 뷰를 포함하는 ViewGroup이다. 그것은 뷰이기도해서 다른 UI요소를 추가하는 방식으로 레이아웃에 추가합니다.
* 목록의 각 개별 요소는 뷰 홀더 객체에 의해 정의됩니다. 뷰 홀더가 생성될때는 연결된 데이터가 없습니다. 뷰 홀더가 생성되면 Recycler View는 뷰 홀더를 데이터에 바인딩합니다. RecyclerView.ViewHolder를 상속하여 뷰 홀더를 정의합니다.
* RecyclerView는 어댑터에서 메서드를 호출하여 이러한 뷰를 요청하고 뷰를 데이터에 바인딩합니다. RecyclerView.Adapter를 확장하여 어댑터를 정의합니다.
* 레이아웃 매니저는 목록의 개별 요소를 정렬합니다. RecyclerView 라이브러리에서 제공하는 레이아웃 매니저 중 하나를 사용하거나 직접 정의 할 수 있습니다. 레이아웃 매니저는 모두 라이브러리의 LayoutManager 추상 클래스를 기반으로합니다.

## RecyclerView 구현하는법
* 우선, 목록이나 그리드가 어떻게 보일지 결정하십시오. 일반적으로 RecyclerView 라이브러리의 표준 레이아웃 매니저 중 하나를 사용할 수 있습니다.
* 각각의 요소가 목록안에서 어떻게 보이고 기능할지 디자인한다. 이에 따라 ViewHolder 클래스를 상속한다. 리스트 아이템에 관한 모든 기능을 제공 받을 수 있다.
view holder는 view를 감싸고 이 뷰는 RecyclerView가 관리한다.

## 레이아웃 매니저
* LinearLayoutManager는 항목을 1 차원 목록으로 정렬합니다
* GridLayoutManager는 모든 항목을 2 차원 격자로 정렬합니다.
  * 그리드가 세로로 배열 된 경우 GridLayoutManager는 각 행의 모든 ​​요소가 동일한 너비와 높이를 갖도록 시도하지만 다른 행은 서로 다른 높이를 가질 수 있습니다.
  * 그리드가 가로로 배열 된 경우 GridLayoutManager는 각 열의 모든 요소가 동일한 너비와 높이를 갖도록 시도하지만 다른 열은 서로 다른 너비를 가질 수 있습니다.
* StaggeredGridLayoutManager는 LinearLayoutManager와 비슷하지만 세로 그리드에서 아이템 행이 같은 높이를 가져야만 하는 제한이 없습니다. 또 가로 그리드에서 같은 열에서 같은 너비를 가져야만 한다는 제한도 없습니다.

## 어뎁터와 뷰홀더 구현하기

레이아웃을 결정한 후에는 Adapter 및 ViewHolder를 구현해야합니다. 이 두 클래스는 함께 작동하여 데이터가 표시되는 방식을 정의합니다. ViewHolder는 목록의 개별 항목에 대한 레이아웃을 포함하는 View를 둘러싼 래퍼입니다. **어댑터는 필요에 따라 ViewHolder 개체를 만들고 이러한 View에 대한 데이터도 설정합니다.** 뷰를 데이터에 연결하는 프로세스를 바인딩이라고합니다. 어댑터를 정의 할 때 세 가지 주요 방법을 재정의해야합니다.

* onCreateViewHolder () : RecyclerView는 새 ViewHolder를 만들어야 할 때마다 이 메서드를 호출합니다. 이 메서드는 ViewHolder 및 관련 뷰를 만들고 초기화하지만 뷰의 내용을 채우지 않습니다. ViewHolder는 아직 특정 데이터에 바인딩되지 않았습니다.
* onBindViewHolder () : RecyclerView는이 메서드를 호출하여 ViewHolder를 데이터와 연결합니다. 이 메서드는 적절한 데이터를 가져오고 데이터를 사용하여 뷰 홀더의 레이아웃을 채 웁니다. 예를 들어 RecyclerView가 이름 목록을 표시하는 경우 메서드는 목록에서 적절한 이름을 찾아 뷰 홀더의 TextView 위젯을 채울 수 있습니다. * ㅎ* * * getItemCount () : RecyclerView는이 메서드를 호출하여 데이터 세트의 크기를 가져옵니다. 예를 들어 주소록 앱에서 이것은 총 주소 수일 수 있습니다. RecyclerView는이를 사용하여 표시 할 수있는 항목이 더 이상 없을 때를 결정합니다. 

다음은 데이터 목록을 표시하는 중첩 된 ViewHolder가있는 간단한 어댑터의 일반적인 예입니다. 이 경우 RecyclerView는 간단한 텍스트 요소 목록을 표시합니다. 어댑터에는 ViewHolder 요소에 대한 텍스트가 포함 된 문자열 배열이 전달됩니다.

```kotlin
class CustomAdapter(private val dataSet: Array<String>) :
        RecyclerView.Adapter<CustomAdapter.ViewHolder>() {

    /**
     * Provide a reference to the type of views that you are using
     * (custom ViewHolder).
     */
    class ViewHolder(view: View) : RecyclerView.ViewHolder(view) {
        val textView: TextView

        init {
            // Define click listener for the ViewHolder's View.
            textView = view.findViewById(R.id.textView)
        }
    }

    // Create new views (invoked by the layout manager)
    override fun onCreateViewHolder(viewGroup: ViewGroup, viewType: Int): ViewHolder {
        // Create a new view, which defines the UI of the list item
        val view = LayoutInflater.from(viewGroup.context)
                .inflate(R.layout.text_row_item, viewGroup, false)

        return ViewHolder(view)
    }

    // Replace the contents of a view (invoked by the layout manager)
    override fun onBindViewHolder(viewHolder: ViewHolder, position: Int) {

        // Get element from your dataset at this position and replace the
        // contents of the view with that element
        viewHolder.textView.text = dataSet[position]
    }

    // Return the size of your dataset (invoked by the layout manager)
    override fun getItemCount() = dataSet.size

}
```


각각의 뷰 아이템은 평소와 같이 XML 레이아웃 파일에 정의됩니다. 이 경우 앱에는 다음과 같은 text_row_item.xml 파일이 있습니다.


```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="@dimen/list_item_height"
    android:layout_marginLeft="@dimen/margin_medium"
    android:layout_marginRight="@dimen/margin_medium"
    android:gravity="center_vertical">

    <TextView
        android:id="@+id/textView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/element_text"/>
</FrameLayout>
```

# 더 나아가서...
특정 요구에 맞게 RecyclerView 개체를 커스텀할 수 있습니다. RecyclerView로 동적 목록 만들기에 설명 된 표준 클래스는 대부분의 개발자가 필요로하는 모든 기능을 제공합니다. 많은 경우에 필요한 유일한 사용자 지정은 각 뷰 홀더에 대한 뷰를 디자인하고 해당 뷰를 적절한 데이터로 업데이트하는 코드를 작성하는 것입니다. 그러나 앱에 특정 요구 사항이있는 경우 다양한 방법으로 표준 동작을 수정할 수 있습니다.

## 레이아웃 수정ayoutManager는 각 행의 모든 ​​요소가 동일한 너비와 높이를 갖도록 시도하지만 다른 행은 서로 다른 높이를 가질 수 있습니다.
  * 그리드가 가로로 배열 된 경우 GridLayoutManager는 각 열의 모든 요소가 동일한 너비와 높이를 갖도록 시도하지만 다른 열은 서로 다른 너비를 가질 수 있습니다.
* StaggeredGridLayoutManager는 LinearLayoutManager와 비슷하지만 세로 그리드에서 아이템 행이 같은 높이를 가져야만 하는 제한이 없습니다. 또 가로 그리드에서 같은 열에서 같은 너비를 가져야만 한다는 제한도 없습니다.

## 어뎁터와 뷰홀더 구현하기

레이아웃을 결정한 후에는 Adapter 및 ViewHolder를 구현해야합니다. 이 두 클래스는 함께 작동하여 데이터가 표시되는 방식을 정의합니다. ViewHolder는 목록의 개별 항목에 대한 레이아웃을 포함하는 View를 둘러싼 래퍼입니다. **어댑터는 필요에 따라 ViewHolder 개체를 만들고 이러한 View에 대한 데이터도 설정합니다.** 뷰를 데이터에 연결하는 프로세스를 바인딩이라고합니다. 어댑터를 정의 할 때 세 가지 주요 방법을 재정의해야합니다.

* onCreateViewHolder () : RecyclerView는 새 ViewHolder를 만들어야 할 때마다 이 메서드를 호출합니다. 이 메서드는 ViewHolder 및 관련 뷰를 만들고 초기화하지만 뷰의 내용을 채우지 않습니다. ViewHolder는 아직 특정 데이터에 바인딩되지 않았습니다.
* onBindViewHolder () : RecyclerView는이 메서드를 호출하여 ViewHolder를 데이터와 연결합니다. 이 메서드는 적절한 데이터를 가져오고 데이터를 사용하여 뷰 홀더의 레이아웃을 채 웁니다. 예를 들어 RecyclerView가 이름 목록을 표시하는 경우 메서드는 목록에서 적절한 이름을 찾아 뷰 홀더의 TextView 위젯을 채울 수 있습니다. * ㅎ* * * getItemCount () : RecyclerView는이 메서드를 호출하여 데이터 세트의 크기를 가져옵니다. 예를 들어 주소록 앱에서 이것은 총 주소 수일 수 있습니다. RecyclerView는이를 사용하여 표시 할 수있는 항목이 더 이상 없을 때를 결정합니다. 

다음은 데이터 목록을 표시하는 중첩 된 ViewHolder가있는 간단한 어댑터의 일반적인 예입니다. 이 경우 RecyclerView는 간단한 텍스트 요소 목록을 표시합니다. 어댑터에는 ViewHolder 요소에 대한 텍스트가 포함 된 문자열 배열이 전달됩니다.

```kotlin
class CustomAdapter(private val dataSet: Array<String>) :
        RecyclerView.Adapter<CustomAdapter.ViewHolder>() {

    /**
     * Provide a reference to the type of views that you are using
     * (custom ViewHolder).
     */
    class ViewHolder(view: View) : RecyclerView.ViewHolder(view) {
        val textView: TextView

        init {
            // Define click listener for the ViewHolder's View.
            textView = view.findViewById(R.id.textView)
        }
    }

    // Create new views (invoked by the layout manager)
    override fun onCreateViewHolder(viewGroup: ViewGroup, viewType: Int): ViewHolder {
        // Create a new view, which defines the UI of the list item
        val view = LayoutInflater.from(viewGroup.context)
                .inflate(R.layout.text_row_item, viewGroup, false)

        return ViewHolder(view)
    }

    // Replace the contents of a view (invoked by the layout manager)
    override fun onBindViewHolder(viewHolder: ViewHolder, position: Int) {

        // Get element from your dataset at this position and replace the
        // contents of the view with that element
        viewHolder.textView.text = dataSet[position]
    }

    // Return the size of your dataset (invoked by the layout manager)
    override fun getItemCount() = dataSet.size

}
```


각각의 뷰 아이템은 평소와 같이 XML 레이아웃 파일에 정의됩니다. 이 경우 앱에는 다음과 같은 text_row_item.xml 파일이 있습니다.


```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="@dimen/list_item_height"
    android:layout_marginLeft="@dimen/margin_medium"
    android:layout_marginRight="@dimen/margin_medium"
    android:gravity="center_vertical">

    <TextView
        android:id="@+id/textView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/element_text"/>
</FrameLayout>
```

# 더 나아가서...
특정 요구에 맞게 RecyclerView 개체를 커스텀할 수 있습니다. RecyclerView로 동적 목록 만들기에 설명 된 표준 클래스는 대부분의 개발자가 필요로하는 모든 기능을 제공합니다. 많은 경우에 필요한 유일한 사용자 지정은 각 뷰 홀더에 대한 뷰를 디자인하고 해당 뷰를 적절한 데이터로 업데이트하는 코드를 작성하는 것입니다. 그러나 앱에 특정 요구 사항이있는 경우 다양한 방법으로 표준 동작을 수정할 수 있습니다.

## 레이아웃 수정
RecyclerView는 레이아웃 관리자를 사용하여 화면에 개별 항목을 배치하고 더 이상 사용자에게 표시되지 않는 항목보기를 재사용 할시기를 결정합니다. 뷰를 재사용 (또는 재활용)하기 위해 레이아웃 관리자는 어댑터에게 뷰의 내용을 데이터 세트의 다른 요소로 대체하도록 요청할 수 있습니다. 이러한 방식으로 뷰를 재활용하면 불필요한 뷰 생성을 피하거나 값 비싼 findViewById () 조회를 수행하여 성능이 향상됩니다. Android 지원 라이브러리에는 세 가지 표준 레이아웃 관리자가 포함되어 있으며 각 관리자는 다양한 사용자 지정 옵션을 제공합니다. 
* LinearLayoutManager는 항목을 1 차원 목록으로 정렬합니다. LinearLayoutManager와 함께 RecyclerView를 사용하면 이전 ListView 레이아웃과 같은 기능이 제공됩니다. * GridLayoutManager는 바둑판의 사각형과 같은 2 차원 격자로 항목을 정렬합니다. GridLayoutManager와 함께 RecyclerView를 사용하면 이전 GridView 레이아웃과 같은 기능이 제공됩니다. 
* StaggeredGridLayoutManager는 미국 국기의 별처럼 각 열이 이전 열과 약간 오프셋 된 2 차원 격자로 항목을 정렬합니다.
 이러한 레이아웃 관리자가 필요에 맞지 않으면 RecyclerView.LayoutManager 추상 클래스를 확장하여 직접 만들 수 있습니다.

## 아이템 애니메이션 추가하기
항목이 변경 될 때마다 RecyclerView는 애니메이터를 사용하여 모양을 변경합니다. 이 애니메이터는 추상 RecyclerView.ItemAnimator 클래스를 확장하는 객체입니다. 기본적으로 RecyclerView는 DefaultItemAnimator를 사용하여 애니메이션을 제공합니다. 사용자 지정 애니메이션을 제공하려면 RecyclerView.ItemAnimator를 확장하여 고유 한 애니메이터 개체를 정의 할 수 있습니다.

## 목록 아이템 선택 가능하게 하기
recyclerview-selection 라이브러리를 사용하면 사용자가 터치 또는 마우스 입력을 사용하여 RecyclerView 목록에서 항목을 선택할 수 있습니다. 선택한 항목의 시각적 표현을 제어 할 수 있습니다. 또한 선택할 수있는 항목 및 선택할 수있는 항목 수와 같은 선택 동작을 제어하는 정책을 계속 제어 할 수 있습니다.

RecyclerView에 선택기능을 추가하기 위해선 다음 과정을 따라야 합니다.
1. 사용할 선택 키 유형을 결정한 다음 ItemKeyProvider를 빌드합니다. 선택한 항목을 식별하는 데 사용할 수있는 세 가지 키 유형은 Parcelable (및 Uri와 같은 모든 하위 클래스), String 및 Long입니다. 선택 키 유형에 대한 자세한 내용은 SelectionTracker.Builder를 참조하십시오.

2. ItemDetailsLookup을 구현합니다. ItemDetailsLookup을 사용하면 선택 라이브러리에서 MotionEvent가 지정된 RecyclerView 항목에 대한 정보에 액세스 할 수 있습니다. RecyclerView.ViewHolder 인스턴스에 의해 백업 (또는 추출) 된 ItemDetails 인스턴스의 팩토리입니다.

3.RecyclerView에서 항목보기를 업데이트하여 사용자가 항목을 선택했거나 선택 취소했음을 반영합니다. 선택 라이브러리는 선택한 항목에 대한 기본 시각적 장식을 제공하지 않습니다. onBindViewHolder ()를 구현할 때이를 제공해야합니다. 권장되는 접근 방식은 다음과 같습니다. onBindViewHolder ()에서 View 객체에 대해 setActivated () (setSelected () 아님)를 true 또는 false (항목이 선택되었는지 여부에 따라 다름)로 호출합니다. 활성화 된 상태를 나타내도록보기의 스타일을 업데이트합니다. 색상 상태 목록 리소스를 사용하여 스타일을 구성하는 것이 좋습니다.

4. ActionMode를 사용하여 사용자에게 선택 항목에 대한 작업을 수행하는 도구를 제공합니다. 선택이 변경 될 때 알림을받을 SelectionTracker.SelectionObserver를 등록합니다. 선택 항목이 처음 생성되면 ActionMode를 시작하여이를 사용자에게 표시하고 선택 항목 별 작업을 제공합니다. 예를 들어, ActionMode 막대에 삭제 버튼을 추가하고 막대의 뒤로 화살표를 연결하여 선택을 취소 할 수 있습니다. 선택 항목이 비어있는 경우 (사용자가 마지막으로 선택 항목을 지운 경우) 작업 모드를 종료하는 것을 잊지 마십시오.

5. 해석 된 보조 작업 수행 이벤트 처리 파이프 라인의 끝에서 라이브러리는 사용자가 항목을 탭하여 활성화를 시도하거나 항목 또는 선택한 항목 집합을 끌어서 놓기를 시도하고 있음을 결정할 수 있습니다. 적절한 청취자를 등록하여 이러한 해석에 반응하십시오. 자세한 내용은 SelectionTracker.Builder를 참조하십시오.

6. Assemble everything with SelectionTracker.Builder
The following example shows how to put these pieces together by using the Long selection key:

```kotlin
var tracker = SelectionTracker.Builder(
    "my-selection-id",
    recyclerView,
    StableIdKeyProvider(recyclerView),
    MyDetailsLookup(recyclerView),
    StorageStrategy.createLongStorage())
        .withOnItemActivatedListener(myItemActivatedListener)
        .build()
```
SelectionTracker 인스턴스를 빌드하려면 앱에서 RecyclerView를 SelectionTracker.Builder로 초기화하는 데 사용한 것과 동일한 RecyclerView.Adapter를 제공해야합니다. 따라서 RecyclerView.Adapter가 생성 된 후 SelectionTracker 인스턴스가 생성 된 후 RecyclerView.Adapter에 주입되어야 할 가능성이 높습니다. 그렇지 않으면 onBindViewHolder () 메서드에서 항목의 선택된 상태를 확인할 수 없습니다.
7.  활동 라이프 사이클 이벤트에 선택을 포함합니다. 활동 수명주기 이벤트 전체에서 선택 상태를 유지하려면 앱이 활동의 ​​onSaveInstanceState () 및 onRestoreInstanceState () 메서드에서 선택 추적기의 onSaveInstanceState () 및 onRestoreInstanceState () 메서드를 각각 호출해야합니다. 또한 앱은 SelectionTracker.Builder 생성자에 고유 한 선택 ID를 제공해야합니다. 이 ID는 활동 또는 프래그먼트에 둘 이상의 별개의 선택 가능한 목록이있을 수 있으며 모두 저장된 상태로 유지되어야하기 때문에 필요합니다.