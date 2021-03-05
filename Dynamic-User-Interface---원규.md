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


`class CustomAdapter(private val dataSet: Array<String>) :`
        `RecyclerView.Adapter<CustomAdapter.ViewHolder>() {`

    `/**`
     `* Provide a reference to the type of views that you are using`
     `* (custom ViewHolder).`
     `*/`
    `class ViewHolder(view: View) : RecyclerView.ViewHolder(view) {`
        `val textView: TextView`

        `init {`
            `// Define click listener for the ViewHolder's View.`
            `textView = view.findViewById(R.id.textView)`
        `}`
    `}`

    `// Create new views (invoked by the layout manager)`
    `override fun onCreateViewHolder(viewGroup: ViewGroup, viewType: Int): ViewHolder {`
        `// Create a new view, which defines the UI of the list item`
        `val view = LayoutInflater.from(viewGroup.context)`
                `.inflate(R.layout.text_row_item, viewGroup, false)`

        `return ViewHolder(view)`
    `}`

    `// Replace the contents of a view (invoked by the layout manager)`
    `override fun onBindViewHolder(viewHolder: ViewHolder, position: Int) {`

        `// Get element from your dataset at this position and replace the`
        `// contents of the view with that element`
        `viewHolder.textView.text = dataSet[position]`
    `}`

    `// Return the size of your dataset (invoked by the layout manager)`
    `override fun getItemCount() = dataSet.size`

`}`


각각의 뷰 아이템은 평소와 같이 XML 레이아웃 파일에 정의됩니다. 이 경우 앱에는 다음과 같은 text_row_item.xml 파일이 있습니다.


`<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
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
</FrameLayout>`
