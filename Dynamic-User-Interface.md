# ReyclerView

<img width="701" alt="스크린샷 2021-03-06 오전 3 23 57" src="https://user-images.githubusercontent.com/44129630/110157334-63eb7180-7e2b-11eb-925c-e4fc3fcf5066.png">

> RecyclerView makes it easy to efficiently display large sets of data. You supply the data and define how each item looks, and the RecyclerView library dynamically creates the elements when they're needed.  
As the name implies, RecyclerView recycles those individual elements. When an item scrolls off the screen, RecyclerView doesn't destroy its view. Instead, **RecyclerView reuses the view for new items that have scrolled onscreen**. This reuse vastly improves performance, improving your app's responsiveness and reducing power consumption.  

안드로이드 5.0부터 생겼으며 여러개의 데이터를 스크롤 가능한 목록으로 보여줌.

## 사용하는 이유 
* 기존 ListView와 달리 RecyclerView는 뷰를 재활용함
* Item을 재활용하여 성능 및 응답성 항상, 배터리 소모 절감  


## 동작 원리
![](https://user-images.githubusercontent.com/24906264/110187073-6f09c600-7e5a-11eb-9ed9-9db4aeb64eed.png)
- RecyclerView는 ListView와 달리 재활용이 가능한 뷰 (위 그림 참고)
- 리사이클러 뷰는 사용자가 아래로 스크롤 한다고 가정했을 때, 맨 위에 존재해서 이제 곧 사라질 뷰 객체를 삭제 하지않고 아랫쪽에서 새로 나타나날 파란색 뷰 위치로 객체를 이동시킨다. 
즉 뷰 객체 자체를 재사용 하는 것인데, 중요한 점은 뷰 객체를 재사용 할 뿐이지 뷰 객체가 담고 있는 데이터(채팅방 이름)는 새로 갱신된다는 것이다. 어쨋거나 뷰 객체를 새로 생성하지는 않으므로 효율적인 것이다.
결과적으로 보자면, **맨 처음 화면에 보여질 10개 정도의 뷰 객체만을 만들고, 실제 데이터가 100개든 1000개든 원래 만들어 놓은 10개의 객체만 계속 해서 재사용 하는 것**이다.
- 따라서 맨 처음 10개의 뷰 객체를 기억하고 있을(홀딩) 객체가 필요한데 이것이 **ViewHolder**이다.  


## RecyclerView 구성요소  
### LayoutManager  
* LinearLayout
* GridLayoutManager
    격자 무늬  
    세로로 배열된 경우 : 너비는 행마다 같고, 높이는 다를 수 있음  
    가로로 배열된 경우 : 높이는 행마다 같고, 너비는 다를 수 있음  
* StaggeredGridLayoutManager  
    GridLayoutManager 같이 격자 무늬지만 항목의 폭, 높이가 모든 격자마다 동일 할 필요 없음  

### ViewHolder  
* Item의 Layout를 담고있는 View 의 Wrapper  
* RecyclerView.ViewHolder를 상속하여 ViewHolder 정의  
* 리스트의 각 Item의 요소는 ViewHolder 객체에 의해 정의  

```kotlin
class MyViewHolder(view: View): RecyclerView.ViewHolder(view) {
    var textField = view.chat_title
}

class ViewHolder private constructor(val binding: ItemProdMypageBinding, private val viewModel: MyProfileViewModel) : RecyclerView.ViewHolder(binding.root) {
        fun bind(item: UserProdData) {
            binding.item = item
            binding.viewModel = viewModel
            binding.executePendingBindings()
        }

        companion object {
            fun from(parent: ViewGroup, viewModel: MyProfileViewModel) : ViewHolder {
                return ViewHolder(
                    ItemProdMypageBinding.inflate(
                        LayoutInflater.from(parent.context), parent, false
                    ),
                    viewModel
                )
	          }
	      }
  }
```
- MyViewHolder가 **textField를 가지고 있음**을 기억하자. **스크롤을 내릴 때 마다 이 부분에 데이터만 바꿔주면 뷰 객체는 그대로이면서 데이터만 바뀌게 되는 것**이다.


### Adapter  
* 필요에 따라 내부에서 ViewHolder 객체 생성 가능
* View에 대한 데이터 설정
* View와 데이터 바인딩(View와 데이터를 연결 것)  

  Adapter 주요 메서드  
  1. onCreateViewHolder()  
  새로운 ViewHoler 생성되야 될때마다 호출  
  ViewHolder 생성 및 초기화  
  Item View와 ViewHolder 연결, Data와 연결되어 있지는 않음  
  ex) 전체 리스트 목록이 딱 10개라면, 위아래 버퍼를 생각해서 13-15개 정도의 뷰 객체가 생성된다. 
      정확하게 말하자면 뷰 객체를 담고 있는 ViewHolder가 생성되는 것이다. 
     그래서 onCreateViewHolder함수는 딱 13-15번 정도만 호출되고 더 이상 호출되지 않는다


  2. onBindViewHolder()  
  ViewHolder와 Data를 연결  

  3. getItemCount()  
  리스트에 표현 가능한 아이템 데이터의 총 수  

```kotlin
class MyApdater(private var datas: Array<String>) : RecyclerView.Adapter<MyViewHolder>() {

    // ViewHolder 객체 생성
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): MyViewHolder {
        val view = LayoutInflater.from(parent.context).inflate(R.layout.item, parent, false)
        Log.d("tag1" , "onCreateViewHolder")
        return MyViewHolder(view)
    }

    // 제일 먼저 호출 됨
    override fun getItemCount(): Int {
        return datas.size
    }

    override fun onBindViewHolder(holder: MyViewHolder, position: Int) {
        Log.d("tag1" , "onBind")
        holder.textField.text = datas[position]
    }
}

class MyViewHolder(view: View): RecyclerView.ViewHolder(view) {
    var textField = view.chat_title
}
```

## RecyclerView 활용  
   #### 리스트 내에 서로 다른 뷰 타입을 가질 때 (ex. Header, Footer) 
```kotlin
// 리스트 내에서 Header 용으로 사용할 viewHolder
class HeaderViewHolder(headerView: View) : RecyclerView.ViewHolder(headerView)
class FooterViewHolder(headerView: View) : RecyclerView.ViewHolder(headerView)

class MyApdater(private var datas: Array<String>) : RecyclerView.Adapter<MyViewHolder>() {
    private val typeHeader = 0
    private val typeItem = 1
    private val typeFooter = 2

    override fun getItemCount(): Int {
        // 2를 더하는 이유는, 기존 리스트 데이터 외에 `header` 와 `footer`를 추가할 것이기 때문!
        return currentList.size + 2
    }

    // 아래를 반드시 추가해야함.
    override fun getItemViewType(position: Int): Int {
        return when(position) {
            0 -> typeHeader
            currentList.size + 1 -> typeFooter
            else -> typeItem
        }
    }

    // viewType에 맞는 viewHolder를 리턴
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): RecyclerView.ViewHolder {
        return when (viewType) {
	           typeHeader -> HeaderViewHolder(LayoutInflater.from(parent.context).inflate(
                       R.layout.item_space_16dp, parent, false))
	           typeFooter -> FooterViewHolder(LayoutInflater.from(parent.context).inflate(
                       R.layout.item_space_16dp,parent, false))    
	           typeItem -> ViewHolder.from(parent, viewModel)
		}    
    }

    override fun onBindViewHolder(holder: RecyclerView.ViewHolder, position: Int) {
        if(holder is ViewHolder) holder.bind(getItem(position))
    }
}
```
* 리스트에 다른 타입의 뷰를 추가하고 싶을 때, 위와 같이 하나의 adapter 안에서 다른 viewType을 선언해 사용할 수도 있지만,
* [ConcatAdapter](https://developer.android.com/reference/androidx/recyclerview/widget/ConcatAdapter) 를 사용하여 여러 개의 adapter 를 연결해 사용할 수도 있다. ([사용 예시](https://medium.com/androiddevelopers/get-ahead-using-headers-in-recyclerview-2909a69b19))

#### [RecyclerView.ItemAnimator 사용](https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView.ItemAnimator)  
#### [Recyclerview-selection 라이브러리](https://developer.android.com/reference/androidx/recyclerview/selection/package-summary)
#### [DiffUtil](https://developer.android.com/reference/androidx/recyclerview/widget/DiffUtil)  
#### [Paging Library](https://developer.android.com/topic/libraries/architecture/paging/)  

***
### Reference
* https://developer.android.com/guide/topics/ui/layout/recyclerview
* https://developer.android.com/guide/topics/ui/layout/recyclerview-custom
* https://developer.android.com/jetpack/androidx/releases/recyclerview
* https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView
* https://medium.com/androiddevelopers/tagged/recycler-view-series
* [Recyclerview Anti-Patterns](https://proandroiddev.com/recyclerview-antipatterns-8af3feeeccc7)




