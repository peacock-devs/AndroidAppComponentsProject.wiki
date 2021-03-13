# ViewPager  
화면 슬라이드로서 하나의 전체화면에서 다른 전체화면으로 전환한다. 

`ViewPager2는 ViewPager 라이브러리의 개선된 버전으로, 향상된 기능을 제공하며 ViewPager 사용 시 발생하는 일반적인 문제를 해결합니다.`
ViewPager2 객체는 화면 슬라이드에 자동으로 애니메이션을 적용할 수 있다. 

- RTL(오른쪽에서 왼쪽) 레이아웃 지원
- 수직 방향 지원
- 안정적인 **`Fragment`** 지원(기본 **`Fragment`** 컬렉션 변경사항 처리 포함)
- 데이터 세트 변경 애니메이션(**`DiffUtil`** 지원 포함)

## ViewPager2 
<img width="400" alt="스크린샷 2021-03-13 오전 9 38 22" src="https://user-images.githubusercontent.com/44129630/111012577-dcc86b80-83df-11eb-876f-406ae7e11851.png">  
<br>
<img width="700" alt="스크린샷 2021-03-13 오전 9 38 53" src="https://user-images.githubusercontent.com/44129630/111012605-ef42a500-83df-11eb-8246-cb70e1c7f25b.png">  

### 뷰페이저의 페이지들이 단순 반복 페이지 인경우
* [RecyclerView.Adapter](https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView.Adapter) 사용 
### 뷰페이저의 페이지들이 Fragment인 경우
* [FragmentStateAdapter](https://developer.android.com/reference/androidx/viewpager2/adapter/FragmentStateAdapter) 사용  
<br>
<img width="600" alt="스크린샷 2021-03-13 오전 9 45 13" src="https://user-images.githubusercontent.com/44129630/111012854-d25aa180-83e0-11eb-981c-36c153825c64.png">

   * RecyclerView에서의 생명주기
     - RecyclerView.ViewHolder는 처음에는 비어있는 FrameLayout으로 초기화되며 그 이후에 재활용이 가능한 Fragment 컨테이너 역할을 함  
     - RecyclerView.Adapter.onBindViewHolder(VH, int) 
       Position 에 맞는 Fragment를 요청함   
       이미 Framgnet가 있거나 이전에 저장해둔 Fragment 상태값이 있으면 사용함
     - RecyclerView.onAttachedToWindow() Fragment를 Container에 연결
     - RecyclerView.Adapter.onViewRecycled(VH) 
       어댑터에 의해 생성 된 뷰가 재활용되었을 때 호출
       state를 삭제, 저장하고 Fragment를 파괴함
       RecyclerView.LayoutManager가 더이상 부모에 연결될 필요가 없다고 판단되면 뷰가 재활용됨
       RecyclerView는 ViewHolder의 내부 데이터를 지우고 RecycledViewPool로 보내기 직전에이 메서드를 호출함 
       ViewHolder가 재활용되기 전에 유효한 정보를 보유하고 있었다면 RecyclerView.ViewHolder.getBindingAdapterPosition()해당 어댑터 위치를 가져 오기 위해 호출 가능

## 사용법  
* 뷰 만들기
화면 하나의 프래그먼트에 들어갈 콘텐츠 레이아웃 파일을 만든다. 
```xml
<!-- fragment_screen_slide_page.xml -->
    <ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
        android:id="@+id/content"
        android:layout_width="match_parent"
        android:layout_height="match_parent" >

        <TextView style="?android:textAppearanceMedium"
            android:padding="16dp"
            android:lineSpacingMultiplier="1.2"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="@string/lorem_ipsum" />
    </ScrollView>

```


* 프래그먼트 만들기
프래그먼트 onCreateView() 메서드에서 방금 만든 레이아웃을 반환하는 Fragment 클래스를 만듭니다. 그러면 사용자에게 표시할 새 페이지가 필요할 때마다 상위 활동에서 이 프래그먼트의 인스턴스를 만들 수 있습니다.
```kotlin
import androidx.fragment.app.Fragment

    class ScreenSlidePageFragment : Fragment() {

        override fun onCreateView(
                inflater: LayoutInflater,
                container: ViewGroup?,
                savedInstanceState: Bundle?
        ): View = inflater.inflate(R.layout.fragment_screen_slide_page, container, false)
    }
```

* ViewPager2 추가

* 콘텐츠 뷰를 ViewPager2가 있는 레이아웃으로 설정합니다.
* FragmentStateAdapter 추상 클래스를 확장하는 클래스를 만들고 createFragment() 메서드를 구현하여 ScreenSlidePageFragment의 인스턴스를 새 페이지로 제공합니다. 페이저 어댑터는 어댑터에서 만들 페이지 수(예에서는 5개)를 반환하는 getItemCount() 메서드도 구현해야 합니다.
* FragmentStateAdapter를 ViewPager2 객체에 연결합니다.

```kotlin
    import androidx.fragment.app.Fragment
    import androidx.fragment.app.FragmentActivity
    ...
    /**
     * The number of pages (wizard steps) to show in this demo.
     */
    private const val NUM_PAGES = 5

    class ScreenSlidePagerActivity : FragmentActivity() {

        /**
         * The pager widget, which handles animation and allows swiping horizontally to access previous
         * and next wizard steps.
         */
        private lateinit var viewPager: ViewPager2

        override fun onCreate(savedInstanceState: Bundle?) {
            super.onCreate(savedInstanceState)
            setContentView(R.layout.activity_screen_slide)

            // Instantiate a ViewPager2 and a PagerAdapter.
            viewPager = findViewById(R.id.pager)

            // The pager adapter, which provides the pages to the view pager widget.
            val pagerAdapter = ScreenSlidePagerAdapter(this)
            viewPager.adapter = pagerAdapter
        }

        override fun onBackPressed() {
            if (viewPager.currentItem == 0) {
                // If the user is currently looking at the first step, allow the system to handle the
                // Back button. This calls finish() on this activity and pops the back stack.
                super.onBackPressed()
            } else {
                // Otherwise, select the previous step.
                viewPager.currentItem = viewPager.currentItem - 1
            }
        }

        /**
         * A simple pager adapter that represents 5 ScreenSlidePageFragment objects, in
         * sequence.
         */
        private inner class ScreenSlidePagerAdapter(fa: FragmentActivity) : FragmentStateAdapter(fa) {
            override fun getItemCount(): Int = NUM_PAGES

            override fun createFragment(position: Int): Fragment = ScreenSlidePageFragment()
        }
    }
```

## ViewPager 사용시 발생 가능한 이슈  
* RecyclerView안에 ViewPager사용시 버벅거림 문제 발생[(참고)](https://blog.gangnamunni.com/post/viewpager2/)
→ ViewPager는 PagerAdapter 기반으로 구성되어있는데 스크롤을 진행할 때 마다 instantiateItem() 와 destroyItem() 메서드가 호출되기 때문에 스크롤 할 때 버벅거리는 현상  


***
https://developer.android.com/training/animation/vp2-migration
* https://developer.android.com/jetpack/androidx/releases/viewpager2  
* https://github.com/android/views-widgets-samples/tree/master/ViewPager2  
* https://developer.android.com/reference/androidx/viewpager2/widget/ViewPager2  
* https://medium.com/google-developer-experts/exploring-the-view-pager-2-86dbce06ff71  
* https://developer.android.com/reference/androidx/viewpager2/adapter/FragmentStateAdapter 
* https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView.Adapter#onViewRecycled(VH)  
* https://developer.android.com/reference/androidx/viewpager/widget/PagerAdapter#instantiateItem(android.view.ViewGroup,%20int)
