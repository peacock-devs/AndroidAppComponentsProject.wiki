# Recyclerview
> RecyclerView makes it easy to efficiently display large sets of data. You supply the data and define how each item looks, and the RecyclerView library dynamically creates the elements when they're needed.  
As the name implies, RecyclerView recycles those individual elements. When an item scrolls off the screen, RecyclerView doesn't destroy its view. Instead, **RecyclerView reuses the view for new items that have scrolled onscreen**. This reuse vastly improves performance, improving your app's responsiveness and reducing power consumption.

* 많은 sets of data 를 보여줄 때 사용
* 이름에서 처럼 새로운 아이템을 담는 view를 재사용

### 특징

### 동작 원리
![](https://user-images.githubusercontent.com/24906264/110187073-6f09c600-7e5a-11eb-9ed9-9db4aeb64eed.png)
- RecyclerView는 ListView와 달리 재활용이 가능한 뷰 (위 그림 참고)
- 리사이클러 뷰는 사용자가 아래로 스크롤 한다고 가정했을 때, 맨 위에 존재해서 이제 곧 사라질 뷰 객체를 삭제 하지않고 아랫쪽에서 새로 나타나날 파란색 뷰 위치로 객체를 이동시킨다. 
즉 뷰 객체 자체를 재사용 하는 것인데, 중요한 점은 뷰 객체를 재사용 할 뿐이지 뷰 객체가 담고 있는 데이터(채팅방 이름)는 새로 갱신된다는 것이다. 어쨋거나 뷰 객체를 새로 생성하지는 않으므로 효율적인 것이다.
결과적으로 보자면, **맨 처음 화면에 보여질 10개 정도의 뷰 객체만을 만들고, 실제 데이터가 100개든 1000개든 원래 만들어 놓은 10개의 객체만 계속 해서 재사용 하는 것**이다.
- 따라서 맨 처음 10개의 뷰 객체를 기억하고 있을(홀딩) 객체가 필요한데 이 것이 **ViewHolder**이다.  

<br>

### ViewHolder
```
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

<br>

### Adapter
* Adapter는 리스트 데이터를 리사이클러 뷰에 바인딩 시켜주기 위한 사전 작업이 이루어 지는 객체
```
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
- onCreateViewHolder
    - 전체 리스트 목록이 딱 10개라면, 위아래 버퍼를 생각해서 13-15개 정도의 뷰 객체가 생성된다. 정확하게 말하자면 뷰 객체를 담고 있는 ViewHolder가 생성되는 것이다. 그래서 onCreateViewHolder함수는 딱 13-15번 정도만 호출되고 더 이상 호출되지 않는다
- onBindViewHolder
    - 생성된 viewHolder에 데이터를 바인딩해주는 함수.

#### 리스트 내에 서로 다른 뷰 타입을 가질 때 (ex. Header, Footer) 
```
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

<br>

### Reference
* https://developer.android.com/guide/topics/ui/layout/recyclerview
* https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView
* https://medium.com/androiddevelopers/tagged/recycler-view-series
* [Recyclerview Anti-Patterns](https://proandroiddev.com/recyclerview-antipatterns-8af3feeeccc7)