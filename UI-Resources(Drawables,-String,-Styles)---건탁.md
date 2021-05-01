UI Resources(Drawables, String, Styles) - 건탁

# Drawable  

<img width="1307" alt="스크린샷 2021-05-01 오전 9 13 10" src="https://user-images.githubusercontent.com/44129630/116764856-74038400-aa5d-11eb-8ca7-28300896f12b.png">


"그릴 수 있는 것"에 대한 일반적인 추상화  
View와 달리 이벤트를 받거나 사용자와 상호 작용할 수있는 기능이 없음  

Drawable은 클라이언트가 그려지는 것과 상호 작용할 수있는 다양한 일반 메커니즘을 제공  

* setBound(Rect)  
* getPadding(Rect)  
* setState(int[])  
* setCallback(Drawable.Callback을 통한 애니메이션 작동  

### Drawables의 형식  
* Bitmap: PNG or JPEG  
* Nine Patch: PNG의 확장 포맷. 이것을 어떻게 늘릴것이고 어떻게 둘것인지에 대해서 명시  
* Vector: XML 파일에 색, 점, 선 및 곡선의 집합으로 정의 된 드로어 블/확대 시 깨짐 현상 없음  
* Shape:  기본 비트 맵 대신 간단한 그리기 명령을 포함하여 경우에 따라 크기를 더 잘 조정할 수 있음  
* Layers: 여러 개의 기본 드로어 블을 서로 위에 그리는 복합 Drawable  
* States: 상태에 따라 Drawable 세트 중 하나를 선택하는 복합 Drawable  
* Levels: 레벨에 따라 Drawable 세트 중 하나를 선택하는 복합 Drawable  
* Scale: 현재 수준에 따라 전체 크기가 수정되는 단일 하위 Drawable이있는 복합 Drawable  

### Custom drawables  
Drawable에서 추상 메서드 구현 및 Drawable#draw(Canvas)의 콘텐츠를 그리는 메서드 재정의 해야함  
API 24 부터 custom drawables 클래스를 XML에서 사용 가능  

* 정규화 된 클래스 이름을 XML 요소 이름으로 사용  
` <com.myapp.MyCustomDrawable xmlns:android="http://schemas.android.com/apk/res/android"
     android:color="#ffff0000" />`   

* Drawable을 XML 요소 이름으로 사용 하고 클래스 속성 에서 정규화 된 클래스 이름을 지정  
`<drawable xmlns:android="http://schemas.android.com/apk/res/android"
     class="com.myapp.MyTopLevelClass$InnerCustomDrawable"
     android:color="#ffff0000" />
 `



### Drawable 인스턴스화 하는 방법  
  * 프로젝트에 저장된 이미지 리소스 (비트 맵 파일)를 확장  
  * 드로어 블 속성을 정의하는 XML 리소스를 확장   

(관련 색상 정보와 함께 점, 선 및 곡선 세트로 이미지를 정의하는 [Vector Drawable](https://developer.android.com/guide/topics/graphics/vector-drawable-resources)을 사용하는 것이 좋음)  


***

https://developer.android.com/reference/android/graphics/drawable/Drawable