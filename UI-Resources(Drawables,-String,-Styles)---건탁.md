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
  1. 프로젝트에 저장된 이미지 리소스 (비트 맵 파일)를 확장  
  2. 드로어 블 속성을 정의하는 XML 리소스를 확장   

(관련 색상 정보와 함께 점, 선 및 곡선 세트로 이미지를 정의하는 [Vector Drawable](https://developer.android.com/guide/topics/graphics/vector-drawable-resources)을 사용하는 것이 좋음)  

### 리소스 이미지에서 드로어 블 만들기  
https://developer.android.com/guide/topics/graphics/drawables#drawables-from-images  
프로젝트 리소스에서 이미지 파일을 참조하여 앱에 그래픽을 추가 가능  
지원되는 파일 형식은 PNG (권장), JPG (허용됨) 및 GIF (권장되지 않음)  

참고 : 프로젝트의 각 고유 리소스는 인스턴스화하는 개체 수에 관계없이 하나의 상태 만 유지할 수 있음. 
예를 들어 Drawable 동일한 이미지 리소스에서 두 개체 를 인스턴스화하고 한 개체의 속성 (예 : 알파)을 변경하면 다른 개체에도 영향을 줌
이미지 리소스의 여러 인스턴스를 처리 할 때 Drawable객체를 직접 변환하는 대신 트윈 애니메이션을 수행해야함  

빌드 과정에서 aapt tool는 res/drawable/ 디렉토리 에있는 이미지 리소스를 무손실 이미지 압축을 통해 자동으로 최적화함  
예를 들어, true 컬러 PNG는 256 컬러 이상을 요구하지 않으므로 색상 팔레트를 사용하여 8-bit PNG로 변환 할수 있음    
동일한 품질의 이미지가 생성되지만 메모리가 덜 필요  
결과적으로이 디렉토리에있는 이미지 바이너리는 빌드시 변경 될 수 있음  
만약 이미지를 bitstream으로 읽어들어 bitmap으로 변환할 것이라면 이미지를 aapt tool이 수정 하지 않는 res/raw/에 두어야함 

Note: Image resources placed in the res/drawable/ directory may be automatically optimized with lossless image compression by the aapt tool during the build process. For example, a true-color PNG that doesn't require more than 256 colors may be converted to an 8-bit PNG with a color palette. This results in an image of equal quality but which requires less memory. As a result, the image binaries placed in this directory can change at build time. If you plan on reading an image as a bitstream in order to convert it to a bitmap, put your images in the res/raw/ folder instead, where the aapt tool doesn't modify them.  


### XML 리소스에서 드로어 블 만들기  
https://developer.android.com/guide/topics/graphics/drawables#drawables-from-xml  
Drawable 처음에 코드 나 사용자 상호 작용에 의해 정의 된 변수에 종속되지 않는 만들려 는 개체 가있는 경우 DrawableXML에서 를 정의 하는 것이 좋음  


### [Shape Drawables](https://developer.android.com/guide/topics/graphics/drawables#shape-drawable)  
이차원 그래픽을 그리려 할 때 좋은 옵션임  
프로그래밍 방식으로 ShapeDrawable개체에 기본 도형을 그리고 앱에 필요한 스타일을 적용 할 수 있음  
예를 들어 ShapeDrawable객체를 사용하여 뷰의 setBackgroundDrawable()메서드 에 전달하여 뷰의 배경을 설정할 수 있음  
모양을 자체 사용자 정의보기로 그리고 앱의 레이아웃에 추가 가능  


### [NinePatch Drawable](https://developer.android.com/guide/topics/graphics/drawables#nine-patch)

NinePatchDrawables 그래픽은 뷰의 배경으로 사용할 수 있는 신축성 비트 맵 이미지  
Android는 보기의 콘텐츠에 맞게 그래픽 크기를 자동으로 조정  

### [Custom Drawable](https://developer.android.com/guide/topics/graphics/drawables#Custom)
custom drawings을 만들려면 Drawable클래스 (또는 해당 하위 클래스) 를 확장  
구현에 가장 중요한것은 draw(Canvas)  -- 그리는데 필요한 Canvas객체를 제공  


### [Drawables에 색조 추가](https://developer.android.com/guide/topics/graphics/drawables#DrawableTint) 

### [이미지로부터 색 추출](https://developer.android.com/guide/topics/graphics/drawables#ColorExtract)

[Palette API](https://developer.android.com/training/material/palette-colors) 를 사용하여 색 추출    

***
https://developer.android.com/reference/android/graphics/drawable/Drawable
https://developer.android.com/guide/topics/graphics/drawables