# Canvas란?
캔버스는 스크린 위에 2D 오브젝트를 그릴 수 있게하는 클래스다. blank canvas는 그려야할 빈 공간을 뜻한다.
캔버스는 다른 많은 플랫폼에서도 쓰이는 개념이다. SKCanvas를 감싸고 있는데 이것은 SKIA로부터 왔다. SKIA는 2D 그래픽 라이브러리로 구글 크롬, 파이어폭스, 플러터 등에서 쓰인다. 즉 안드로이드에서 사용법을 익히면 다른곳에서도 활용할 수 있다.

# Canvas 좌표 시스템
![1_o1I8eC5nQdyuAABzJYg3iQ](https://user-images.githubusercontent.com/39053068/113528964-1fefb600-95fd-11eb-8fe9-c3a3df9fb732.png)

캔버스의 좌표 시스템은 [0,0]에서 시작하며 y축이 커지면 밑으로 내려가고 x축이 커지면 오른쪽으로 이동한다.
dp가 아닌 px로 작업한다. 그래서 translating, resizing 같은 작업도 픽셀 크기를 이용한다. 즉 캔버스 작업을 하기 전에 dp값을 px로 바꿔야한다. 이렇게 하면 픽셀 크기가 다른 디바이스들간의 일관성을 가질 수 있다.

캔버스 그리기 명령은 이전에 그린 항목 위에 그려집니다. 마지막 그리기 명령은 캔버스에 그려지는 최상위 항목입니다. 항목이 올바르게 배치되었는지 확인하는 것은 사용자에게 달려 있습니다 (또는 LinearLayout과 같은 일부 내장 레이아웃 메커니즘을 사용할 수 있습니다).

# Canvas 사용법

1. A bitmap or a view — to hold the pixels where the canvas will be drawn.
2. Canvas — to run the drawing commands on.
3. Drawing commands — to indicate to the canvas what to draw.
4. Paint — to describe how to draw the commands.

# Canvas 인스턴스 접근하는 법
View를 상속하는 클래스를 생성하면 onDraw 메소드가 오버라이드 된다. 여기에 파라미터로 Canvas가 있다.
```kotlin
class CustomView @JvmOverloads constructor(context: Context,
    attrs: AttributeSet? = null, defStyleAttr: Int = 0)
    : View(context, attrs, defStyleAttr) {


    // Called when the view should render its content.
    override fun onDraw(canvas: Canvas?) {
        super.onDraw(canvas)
        // DRAW STUFF HERE
    }
}
```
이 View를 레이아웃 XML에 넣으면 자동적으로 onDraw 메소드를 호출한다.

```xml
<za.co.riggaroo.customviews.CustomView
        android:layout_width="200dp"
        android:layout_height="300dp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintTop_toTopOf="parent"/>
```
프로그래밍 방법으로 Canvas 오브젝트에 접근할 수도 있다.
```kotlin
val bitmap = Bitmap.createBitmap(width, height, Bitmap.Config.ARGB_8888) 
val canvas = Canvas(bitmap)
```
이 시점에서 View를 사용하지 않고 프로그래밍 방식으로 만든 모든 Canvas는 하드웨어 렌더링이 아닌 소프트웨어 렌더링이됩니다. 이는 일부 그리기 명령의 모양에 영향을 줄 수 있습니다. 예를 들어, 일부 명령은 하드웨어 렌더링에서 지원되지 않거나 특정 API 수준에서만 지원됩니다. 하드웨어 렌더링과 소프트웨어 렌더링의 차이점에 대한 자세한 내용은 이 게시물을 참조하십시오.

# Canvas 위에 무엇을 그릴 수 있나?
1. draw a bitmap (image) onto the canvas
2. 원 그리기
3. 사각형 그리기 
등등

# Paint
색깔과 스타일 정보를 갖고있다. Paint 오브젝트는 캔버스 위에 드로잉 오브젝트(bitmap, text,path 등)를 위해 사용한다.  

# 하드웨어 렌더링이란?    
하드웨어 렌더링은 GPU를 사용하여 뷰를 그리는것  
[하드웨어가속(hardware acceleration)](https://developer.android.com/guide/topics/graphics/hardware-accel.html)을 켜면 GPU를 사용하여 뷰를 그리는것이고, 끄면 GPU 사용 하지 않고 CPU를 사용하여 뷰를 그리는것  
(API 14이상인 경우 하드웨어 가속은 기본적으로 활성화되어있음)  

**4가지 레벨에서 설정가능**  
* Application
* Activity
* Window
* View  

[사용방법참고](https://developer.android.com/guide/topics/graphics/hardware-accel.html#controlling)


### 하드웨어가속 on/off 테스트
* 명제 : 하드웨어가속 on/off 에 따라 뷰를 렌더링할 때 GPU 사용여부가 달라질 것이다. 즉, 하드웨어 가속을 끄면 GPU를 사용하지 않을 것이다.
* 확인 방법 : 기기의 개발자 속성 내 `GPU WATCH`(앱의 GPU 사용량을 위젯을 통해 확인할 수 있는) 기능을 통해 GPU 사용량 확인. GPU를 사용하지 않으면 GPU WATCH 위젯이 상단에 뜨지 않음. 
* 테스트 시나리오 : 아래 2개의 액티비티를 가진 앱에서 2번째 액티비티의 하드웨어가속 속성을 on/off 해보며 GPU 사용량을 확인해본다.
    * 1. 2개의 버튼이 포함된 메인 액티비티
    * 2. 펜으로 캔버스 위에 그림을 그릴 수 있는 그림 메모장 액티비티 
* 사용 기기 : 갤럭시 S10 5G (Android 10)

#### on
`<activity android:name=".DrawingActivity" android:hardwareAccelerated="true">`

결과 : 2번째 액티비티(그림 메모장)에서, 펜으로 선을 그릴 때마다 GPU 사용량이 늘어나는 것을 확인.

![하드웨어가속켠것](https://user-images.githubusercontent.com/24906264/114288528-c0395500-9aab-11eb-8689-544699358b2f.gif)

#### off
`<activity android:name=".DrawingActivity" android:hardwareAccelerated="false">`

결과 : 2번째 액티비티(그림 메모장)에서, GPU를 사용하지 않아 GPU WATCH 위젯이 뜨지 않음. 

![하드웨어가속끈것](https://user-images.githubusercontent.com/24906264/114288511-8a946c00-9aab-11eb-87a9-4247b0992735.gif)

#### 결론 : 하드웨어가속 on/off 에 따라 뷰를 렌더링할 때 GPU 사용여부가 달라진다.  
<br>

***


# Reference
* https://medium.com/over-engineering/getting-started-with-drawing-on-the-android-canvas-621cf512f4c7
* https://developer.android.com/guide/topics/graphics/hardware-accel.html
