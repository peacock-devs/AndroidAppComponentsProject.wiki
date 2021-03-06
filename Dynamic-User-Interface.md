# ReyclerView

<img width="701" alt="스크린샷 2021-03-06 오전 3 23 57" src="https://user-images.githubusercontent.com/44129630/110157334-63eb7180-7e2b-11eb-925c-e4fc3fcf5066.png">

안드로이드 5.0부터 생겼으며 여러개의 데이터를 스크롤 가능한 목록으로 보여줌.

## 사용하는 이유 
* 기존 ListView와 달리 RecyclerView는 뷰를 재활용함
* Item을 재활용하여 성능 및 응답성 항상, 배터리 소모 절감  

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

### Adapter  
* 필요에 따라 내부에서 ViewHolder 객체 생성 가능
* View에 대한 데이터 설정
* View와 데이터 바인딩(View와 데이터를 연결 것)  

  Adapter 주요 메서드  
  1. onCreateViewHolder()  
  새로운 ViewHoler 생성되야 될때마다 호출  
  ViewHolder 생성 및 초기화  
  Item View와 ViewHolder 연결, Data와 연결되어 있지는 않음  

  2. onBindViewHolder()  
  ViewHolder와 Data를 연결  

  3. getItemCount()  
  리스트에 표현 가능한 아이템 데이터의 총 수  

## RecyclerView 활용  
* [RecyclerView.ItemAnimator 사용](https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView.ItemAnimator)  
* [Recyclerview-selection 라이브러리](https://developer.android.com/reference/androidx/recyclerview/selection/package-summary)
* [DiffUtil](https://developer.android.com/reference/androidx/recyclerview/widget/DiffUtil)  
* [Paging Library](https://developer.android.com/topic/libraries/architecture/paging/)  



***
[https://developer.android.com/guide/topics/ui/layout/recyclerview](https://developer.android.com/guide/topics/ui/layout/recyclerview)

[https://developer.android.com/guide/topics/ui/layout/recyclerview-custom](https://developer.android.com/guide/topics/ui/layout/recyclerview-custom)

[https://developer.android.com/jetpack/androidx/releases/recyclerview](https://developer.android.com/jetpack/androidx/releases/recyclerview)

[https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView](https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView)





findViewById  


