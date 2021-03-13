# ViewPager

RecyclerView안에 ViewPager사용시 버벅거림 문제 발생[(참고)](https://blog.gangnamunni.com/post/viewpager2/)
→ ViewPager는 PagerAdapter 기반으로 구성되어있는데 스크롤을 진행할 때 마다 instantiateItem() 와 destroyItem() 메서드가 호출되기 때문에 스크롤 할 때 버벅거리는 현상  


## ViewPager2 
<img width="400" alt="스크린샷 2021-03-13 오전 9 38 22" src="https://user-images.githubusercontent.com/44129630/111012577-dcc86b80-83df-11eb-876f-406ae7e11851.png">  
<br>
<img width="700" alt="스크린샷 2021-03-13 오전 9 38 53" src="https://user-images.githubusercontent.com/44129630/111012605-ef42a500-83df-11eb-8246-cb70e1c7f25b.png">

- RTL(오른쪽에서 왼쪽) 레이아웃 지원
- 수직 방향 지원
- 안정적인 **`Fragment`** 지원(기본 **`Fragment`** 컬렉션 변경사항 처리 포함)
- 데이터 세트 변경 애니메이션(**`DiffUtil`** 지원 포함)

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








***
https://developer.android.com/reference/androidx/viewpager/widget/PagerAdapter#instantiateItem(android.view.ViewGroup,%20int)
https://developer.android.com/reference/androidx/viewpager2/widget/ViewPager2  
https://medium.com/google-developer-experts/exploring-the-view-pager-2-86dbce06ff71  
https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView.Adapter#onViewRecycled(VH)  
https://developer.android.com/jetpack/androidx/releases/viewpager2  
https://github.com/android/views-widgets-samples/tree/master/ViewPager2  
https://developer.android.com/reference/androidx/viewpager2/adapter/FragmentStateAdapter  