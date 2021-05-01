# Drawable?
드로어블 리소스는 화면에 그릴 수 있으며 getDrawable(int)와 같은 API를 사용하여 가져오거나 android:drawable 및 android:icon과 같은 특성을 사용하여 다른 XML 리소스에 적용할 수 있는 그래픽에 대한 일반적인 개념입니다. 다음과 같이 여러 다양한 유형의 드로어블이 있습니다.

# 비트맵
비트맵 이미지. Android는 .png(권장), .jpg(허용), .gif(권장 안 함) 등 세 가지 형식의 비트맵 파일을 지원합니다.
파일 이름을 리소스 ID로 사용하여 비트맵 파일을 직접 참조하거나 XML에 별칭 리소스 ID를 생성할 수 있습니다.
참고: 비트맵 파일은 빌드 프로세스 과정에서 aapt 도구에 의해 무손실 이미지 압축을 사용하여 자동으로 최적화될 수 있습니다. 예를 들어, 256색을 초과하는 색상을 필요로 하지 않는 트루 컬러 PNG는 색상 팔레트를 사용하여 8비트 PNG로 변환될 수 있습니다. 이 경우 품질은 동일하지만 더 적은 메모리를 필요로 하는 이미지가 생성됩니다. 따라서 빌드 과정에서 이 디렉토리에 위치한 이미지 바이너리가 변경될 수 있다는 점에 유의해야 합니다. 이미지를 비트맵으로 변환하기 위해 비트 스트림으로 읽으려는 경우 이미지를 res/raw/ 폴더에 대신 저장하십시오. 이 폴더에서는 이미지가 최적화되지 않습니다.

## 비트맵 파일
비트맵 파일은 .png, .jpg 또는 .gif 파일입니다. Android는 res/drawable/ 디렉토리에 이러한 파일을 저장할 때 이들 파일 모두에 대해 Drawable 리소스를 생성합니다.
## 파일 위치:
res/drawable/filename.png(.png, .jpg 또는 .gif)
파일 이름이 리소스 ID로 사용됩니다.
## 컴파일된 리소스 데이터 유형:
BitmapDrawable에 대한 리소스 포인터입니다.
## 리소스 참조:
Java: R.drawable.filename
XML: @[package:]drawable/filename
예:
다음 레이아웃 XML은 res/drawable/myimage.png에 저장된 이미지를 사용하여 이미지를 뷰에 적용합니다.
```xml
<ImageView
    android:layout_height="wrap_content"
    android:layout_width="wrap_content"
    android:src="@drawable/myimage" />
```
다음 애플리케이션 코드는 이미지를 Drawable로 가져옵니다.
```kotlin
val drawable: Drawable? = ResourcesCompat.getDrawable(resources, R.drawable.myimage, null)
```

# 비트맵이란?
비트맵(영어: BMP file format, DIB file format 또는 bitmap, 문화어: 비트매프, 이진 숫자 배렬표)은 컴퓨터 분야에서 디지털 이미지를 저장하는 데 쓰이는 이미지 파일 포맷 또는 메모리 저장 방식의 한 형태이다. 보다 일반적으로는 래스터 그래픽스(점방식)라고 한다. 화면 상의 각 점들을 직교좌표계를 사용하여 화소 단위로 나타낸다. 그림을 확대하면 각 점이 그대로 커져 경계선 부분이 오돌도돌하게 보이는 계단 현상이 나타나며, 이를 좀 더 부드럽게 처리 하기 위한 알고리즘들(쌍삼차 필터링, 이중선형 필터링 등)이 있다.
가로 곱하기 세로 만큼의 픽셀 정보를 다 저장해야 하기 때문에 벡터 방식의 이미지나 텍스트 자료에 비해 상대적으로 용량이 크고 처리 속도가 느리다. 이를 개선하기 위해 JPEG, GIF, PNG 등의 다양한 파일 형식이 개발되었다.
이와 상반되는 방식의 그림 표현 방법에는 어떤 도형을 나타낼 것인지를 저장하는 벡터 방식이 있다.

# BitmapDrawable?
비트 맵을 래핑하고 타일링, 확장 또는 정렬 할 수있는 드로어블입니다. 파일 경로, 입력 스트림, XML 인플레이션을 통해 또는 Bitmap 객체에서 BitmapDrawable을 만들 수 있습니다.

<bitmap>요소 와 함께 XML 파일에서 정의 할 수 있습니다 . 자세한 내용은 드로어 블 리소스 가이드를 참조하세요 .
또한 raw 비트맵 그래픽의 관리와 변환을 책임지는 Bitmap 클래스를 참조하세요. 이것은 Canvas 위에 드로잉 할때도 사용해야합니다.

## XML 비트맵
비트맵 파일을 가리키는 xml로 정의된 리소스입니다. raw 비트맵 파일의 별칭 효과가 있습니다. xml은 추가적인 프로퍼티를 설정해서 비트맵에 dithering과 tiling을 할 수 있습니다.

## 나인패치
NinePatchDrawable 그래픽은 뷰의 배경으로 사용할 수있는 확장 가능한 비트 맵 이미지입니다.
Android는 뷰의 콘텐츠에 맞게 그래픽 크기를 자동으로 조정합니다. NinePatch 이미지의 사용 예는 표준 Android 버튼에 사용되는 배경입니다. 버튼은 다양한 길이의 문자열을 수용 할 수 있도록 늘어나야합니다. NinePatch 그래픽은 추가 1 픽셀 테두리가 포함 된 표준 PNG 이미지입니다. 9.png 확장자로 res에 저장해야합니다.

## 계층 목록
LayerDrawable은 다른 드로어블로 구성된 배열을 관리하는 드로어블 객체입니다. 목록에 포함된 각 드로어블은 목록에 나열된 순서대로 그려집니다. 즉, 목록에서 맨 마지막에 있는 드로어블이 맨 위에 그려집니다.
각 드로어블은 단일 <layer-list> 
요소 내에 있는 <item> 요소로 표현됩니다.

<img width="60" alt="image" src="https://user-images.githubusercontent.com/39053068/116767129-0cebcc80-aa69-11eb-8ad5-7ec9c61792cc.png">

## 상태 목록
StateListDrawable은 객체의 상태에 따라 여러 다른 이미지를 사용하여 동일한 그래픽을 나타내는 XML에 정의된 드로어블 객체입니다. 예를 들어, Button 위젯은 여러 다른 상태(눌러진 상태, 포커스가 있는 상태 또는 둘 모두에 해당하지 않는 상태) 중 하나에 존재할 수 있으며, 상태 목록 드로어블을 사용하여 개발자는 상태별로 각각 다른 배경 이미지를 제공할 수 있습니다.
XML 파일에 상태 목록을 규정할 수 있습니다. 각 그래픽은 단일 <selector> 요소 내에 있는 <item> 요소로 표현됩니다. 각 <item>은 다양한 특성을 사용하여 드로어블에 대한 그래픽으로 사용되는 상태를 설명합니다.
상태가 변경될 때마다 상태 목록이 맨 위부터 맨 아래까지 통과되고 현재 상태와 일치하는 첫 번째 항목이 사용됩니다. 이때 "최상의 일치" 항목이 아니라 최소 상태 기준을 충족하는 첫 번째 항목을 기준으로 항목이 선택됩니다.

## 레벨 목록
여러개의 백업용 드로어블들을 관리하는 드로어블이다. 각각 최대 숫자 값을 할당한다. setLevel ()을 사용하여 드로어블의  레벨값을 설정하면 android : maxLevel 값이 메서드에 전달 된 값보다 크거나 같은 레벨 목록에 드로어블 리소스가 로드됩니다.

## 전환 드로어블
TransitionDrawable은 두 개의 드로어블 리소스 간을 크로스 페이드할 수 있는 드로어블 객체입니다.
각 드로어블은 단일 <transition> 요소 내에 있는 <item> 요소로 표현됩니다. 항목은 두 개까지만 지원됩니다. 정방향 전환을 실행하려면 startTransition()을 호출합니다. 역방향 전환을 실행하려면 reverseTransition()을 호출합니다.

## 인셋 드로어블
지정된 거리만큼 다른 드로어블을 인셋하는, XML에 정의된 드로어블입니다. 이 드로어블은 뷰가 뷰의 실제 범위보다 작은 백그라운드를 필요로 할 때 유용합니다.

## 클립 드로어블
이 드로어블의 현재 레벨을 기준으로 다른 드로어블을 클립하는, XML에 정의된 드로어블입니다. 레벨을 기준으로 너비와 높이 차원에서 클립할 하위 드로어블의 수를 제어할 수 있을 뿐만 아니라, 중력을 설정하여 전체 컨테이너에서 배치되는 위치를 제어할 수도 있습니다. 진행률 표시줄과 같은 항목을 구현하는 데 가장 많이 사용됩니다.

## 스케일 조정 드로어블
현재 레벨을 기준으로 다른 드로어블의 크기를 변경하는, XML에 정의된 드로어블입니다.

## shape 드로어블
색상과 그라데이션을 포함하여 기하학적 모양을 정의하는 XML 파일. GradientDrawable을 생성합니다.

```xml
<?xml version="1.0" encoding="utf-8"?>
<shape
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:shape=["rectangle" | "oval" | "line" | "ring"] >
    <corners
        android:radius="integer"
        android:topLeftRadius="integer"
        android:topRightRadius="integer"
        android:bottomLeftRadius="integer"
        android:bottomRightRadius="integer" />
    <gradient
        android:angle="integer"
        android:centerX="float"
        android:centerY="float"
        android:centerColor="integer"
        android:endColor="color"
        android:gradientRadius="integer"
        android:startColor="color"
        android:type=["linear" | "radial" | "sweep"]
        android:useLevel=["true" | "false"] />
    <padding
        android:left="integer"
        android:top="integer"
        android:right="integer"
        android:bottom="integer" />
    <size
        android:width="integer"
        android:height="integer" />
    <solid
        android:color="color" />
    <stroke
        android:width="integer"
        android:color="color"
        android:dashWidth="integer"
        android:dashGap="integer" />
</shape>
```

# 문자열
res/values/strings.xml에 저장된 XML 파일:
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="hello">Hello!</string>
</resources>
```
```xml
<TextView
    android:layout_width="fill_parent"
    android:layout_height="wrap_content"
    android:text="@string/hello" />
```
다음 애플리케이션 코드는 문자열을 검색합니다.
```kotlin
val string: String = getString(R.string.hello)
```

## 문자열 배열
res/values/strings.xml에 저장된 XML 파일:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string-array name="planets_array">
        <item>Mercury</item>
        <item>Venus</item>
        <item>Earth</item>
        <item>Mars</item>
    </string-array>
</resources>
```
다음 애플리케이션 코드는 문자열 배열을 검색합니다.

```kotlin
val array: Array = resources.getStringArray(R.array.planets_array)
```

# 스타일 리소스 bookmark_border
스타일 리소스는 UI의 형식과 스타일을 정의합니다. 스타일은 개별 View(레이아웃 파일 내에서) 또는 전체 Activity 또는 애플리케이션(manifest 파일 내에서)에 적용될 수 있습니다.
스타일을 만들고 적용하는 방법에 관한 자세한 내용은 스타일 및 테마를 참조하세요.

참고: 스타일은 name 속성(XML 파일 이름 아님)에서 제공하는 값을 사용하여 참조되는 단순한 리소스입니다. 따라서 하나의 XML 파일에서 하나의 <resources> 요소 아래 스타일 리소스를 다른 단순 리소스와 결합할 수 있습니다.

스타일의 XML 파일(res/values/에 저장됨)의 내용은 다음과 같습니다.
```xml
<?xml version="1.0" encoding="utf-8"?>
    <resources>
        <style name="CustomText" parent="@style/Text">
            <item name="android:textSize">20sp</item>
            <item name="android:textColor">#008</item>
        </style>
    </resources>
```

스타일을 TextView에 적용하는 XML 파일(res/layout/에 저장됨)의 내용은 다음과 같습니다.
```xml
<?xml version="1.0" encoding="utf-8"?>
    <EditText
        style="@style/CustomText"
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        android:text="Hello, World!" />

```
Android에서 스타일 및 테마를 사용하면 웹 디자인의 스타일시트와 유사하게 앱 디자인의 세부사항을 UI 구조 및 동작과 분리할 수 있습니다.
스타일은 단일 View의 모양을 지정하는 속성의 모음입니다. 스타일을 통해 글꼴 색상, 글꼴 크기, 배경 색상 등과 같은 속성을 지정할 수 있습니다.
테마는 개별 뷰뿐만 아니라 앱, 활동 또는 뷰 계층 구조에 전체적으로 적용되는 속성 모음입니다. 테마를 적용하면 뷰에서 지원하는 각 테마 속성이 앱 또는 활동의 모든 뷰에 적용됩니다. 또한 테마를 통해 상태 표시줄 및 창 배경과 같이 뷰가 아닌 요소에도 스타일을 적용할 수 있습니다.
또한 스타일과 다르게 cascade를 지원합니다.
스타일 및 테마는 res/values/의 스타일 리소스 파일(일반적으로 이름은 styles.xml임)에서 선언됩니다.

## 스타일 적용 우선순위
1. 텍스트 범위를 통해 문자 또는 단락 수준의 스타일 지정을 TextView 파생 클래스에 적용
2. 프로그래매틱 방식으로 속성 적용
3. 뷰에 직접 개별 속성 적용
4. 뷰에 스타일 적용
5. 기본 스타일 지정
6. 뷰 컬렉션, 활동 또는 앱 전체에 테마 적용
7.TextView의 TextAppearance 설정과 같이 특정 뷰에 고유한 스타일 지정 적용

# 참고
https://medium.com/androiddevelopers/android-styling-themes-vs-styles-ebe05f917578
https://medium.com/androiddevelopers/android-styling-common-theme-attributes-8f7c50c9eaba
https://medium.com/androiddevelopers/android-styling-prefer-theme-attributes-412caa748774
https://medium.com/androiddevelopers/android-styling-themes-overlay-1ffd57745207