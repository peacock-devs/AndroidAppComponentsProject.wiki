# Gradle

> Gradle is a build automation tool for multi-language software development. It controls the development process in the tasks of compilation and packaging to testing, deployment, and publishing. Supported languages include Java (Kotlin, Groovy, Scala), C/C++, and JavaScript.[2]  
> -- Wikipedia

> Gradle is a build tool with a focus on build automation and support for multi-language development. If you are building, testing, publishing, and deploying software on any platform, Gradle offers a flexible model that can support the entire development lifecycle from compiling and packaging code to publishing web sites. Gradle has been designed to support build automation across multiple languages and platforms including Java, Scala, Android, Kotlin, C/C++, and Groovy, and is closely integrated with development tools and continuous integration servers including Eclipse, IntelliJ, and Jenkins.  
> -- Gradle Official 

Ant와 Maven과 같은 이전 세대 빌드 도구의 단점을 보완하고 장점을 취합하여 만든 오픈소스로 공개된 빌드 도구이다. 

** Build automation : Build automation is the process of automating the creation of a software build and the associated processes including: compiling computer source code into binary code, packaging binary code, and running automated tests.
👉 소프트웨어 빌드 생성과 이와 관련된 처리들(소스 코드를 바이너리 코드로 컴파일하고, 바이너리 코드를 패키징하고, 자동화 테스트를 돌리는 등)을 자동화하는 프로세스

### 특징

- Gradle 빌드 스크립트는 Groovy 또는 Kotlin DSL 로 쓰여질 수 있다.

### Maven 과의 차이

- [https://gradle.org/maven-vs-gradle/](https://gradle.org/maven-vs-gradle/)

<br/>



# 안드로이드 빌드
- Android 빌드 시스템은 앱 리소스 및 소스 코드를 컴파일하고 개발자가 테스트, 구축, 서명 및 배포할 수 있는 APK로 패키징함  
- Android 스튜디오는 고급 빌드 툴킷인 Gradle을 사용하여 빌드 프로세스를 자동화하고 관리하는 한편, 개발자가 유연한 맞춤형 빌드 구성을 정의할 수 있게 도와줌
- 각 빌드 구성에서는 자체 코드 및 리소스 세트를 정의할 수 있고 모든 앱 버전에 공통되는 부분을 재사용 가능  
- Gradle용 Android 플러그인은 빌드 툴킷과 함께 작동하여 Android 애플리케이션을 빌드하고 테스트하는 데 필요한 특정 프로세스와 구성 가능한 설정을 제공  

- Gradle과 Android 플러그인은 Android 스튜디오와 독립적으로 실행됨 
  즉, Android 스튜디오 내에서, 컴퓨터의 명령줄 또는 Android 스튜디오가 설치되지 않은 컴퓨터(예: 지속적 통합 서버)에서 Android 앱을 빌드 가능

# 빌드 프로세스
![build-process_2x](https://user-images.githubusercontent.com/39053068/120609411-1b287080-c48d-11eb-9b26-a28e458c6153.png)

1. 컴파일러는 소스 코드를 DEX (Dalvik Executable) 파일로 변환(여기에는 Android 기기에서 실행되는 바이트 코드와 그 밖의 모든 것이 컴파일 된 리소스로 포함됨)
2. APK Packager는 DEX 파일과 컴파일 된 리소스를 단일 APK로 결합(앱을 Android 기기에 설치하고 배포하려면 먼저 APK에 서명 필요)
3. APK Packager는 디버그 또는 릴리스 키 저장소를 사용하여 APK에 서명  
a. 앱의 디버그 버전, 즉 테스트 및 프로파일링용으로만 사용하려는 앱을 빌드하는 경우 Packager는 디버그 키 저장소를 사용하여 앱에 서명    
   Android 스튜디오는 디버그 키 저장소로 새 프로젝트를 자동으로 구성   
b. 외부에서 릴리스하려는 앱의 릴리스 버전을 빌드하는 경우 Packager는 릴리스 키 저장소를 사용하여 앱에 서명   
4. 최종 APK를 생성하기 전에 Packager는 [zipalign](https://developer.android.com/studio/command-line/zipalign) 도구를 사용하여 기기에서 실행할 때 메모리를 적게 사용하도록 앱을 최적화

### Custom build configurations
**Build types**  
디버그 옵션을 사용 설정하고 디버그 키로 APK에 서명하는 디버그 빌드유형.
APK를 축소 및 난도 처리하고 릴리즈 키로 서명하는 릴리즈 빌드 유형.
[빌드 유형 구성방법](https://developer.android.com/studio/build/build-variants?hl=ko#build-types)

**Product flavors**  
- 제품 버전은 앱의 무료 및 유료 버전과 같이 개발자가 사용자에게 출시할 수 있는 앱의 여러 버전을 의미합니다. 제품 버전을 맞춤설정하여 다양한 코드와 리소스를 사용하면서 앱의 모든 버전에 공통되는 부분을 공유 및 재사용가능 
- 제품 버전은 선택사항이고 수동으로 만들어야함  
[제품 버전 구성방법](https://developer.android.com/studio/build/build-variants?hl=ko#product-flavors)

**Build variants**  
- 위에 빌드 유형과 제품 버전을 조합하여 구성한다.
- 빌드 할 수있는 앱의 다른 버전을 나타냄  
(ex - 제한된 콘텐츠 세트가 포함 된 무료 앱 버전과 더 많은 콘텐츠가 포함 된 유료 버전)
(ex - API 수준 또는 기타 기기 변형에 따라 다양한 기기를 대상으로하는 다양한 버전의 앱을 빌드 가능)  
[빌드 변형 구성 방법](https://developer.android.com/studio/build/build-variants?hl=ko)

**Manifest entries**  
- 빌드 변형 구성에서 매니페스트 파일의 일부 속성 값을 지정할 수 있습니다. 이 빌드 값은 매니페스트 파일의 기존 값을 재정의
- 모듈에 여러 개의 APK를 생성하려는 경우 각 APK 파일의 애플리케이션 이름이 다르거나, 최소 SDK 버전 또는 타겟 SDK 버전이 다를 때 유용합니다. 여러 개의 매니페스트가 존재하는 경우 
  Gradle은 매니페스트 설정을 병합합니다.
- Build variants 구성에서 매니페스트 파일의 일부 속성 값을 지정 가능  
- 매니페스트 파일의 기존 값을 재정의 가능  
- apk 파일에 서로 다른 애플리케이션 이름, 최소 SDK 버전 또는 대상 SDK 버전이있는 모듈에 대해 여러 APK를 생성하려는 경우에 유용  
[매니페스트 설정 병합](https://developer.android.com/studio/build/manifest-merge?hl=ko)

**Dependencies**  
빌드 시스템은 로컬 파일 시스템과 원격 저장소에서 프로젝트 종속 항목을 관리합니다. 이렇게 하면 종속 항목의 바이너리 패키지를 수동으로 검색하여 다운로드하고 프로젝트 디렉터리에 복사할 필요가 없습니다.
[빌드 종속 항목 추가방법](https://developer.android.com/studio/build/dependencies?hl=ko)

**Signing**  
- 빌드 구성에서 서명 설정을 지정할 수 있으며 빌드 프로세스 중에 APK에 자동으로 서명됨  
- 빌드시 암호 프롬프트를 방지하기 위해 알려진 자격 증명을 사용하여 기본 키와 인증서로 디버그 버전에 서명  
[앱 서명 방법](https://developer.android.com/studio/publish/app-signing?hl=ko)

**Code and resource shrinking**  
빌드 시스템을 사용하여 각 빌드 변형을 위한 다양한 ProGuard 규칙 파일을 지정할 수 있습니다. 앱을 빌드할 때 빌드 시스템은 R8과 같이 기본 제공되는 축소 도구를 사용하여 코드와 리소스를 축소하는 데 적절한 규칙 세트를 적용합니다.
[코드 및 리소스 축소 방법](https://developer.android.com/studio/build/shrink-code?hl=ko)

**Multiple APK support**  
빌드 시스템으로 특정 화면 밀도나 Application Binary Interface(ABI)에 필요한 코드와 리소스만 포함된 다양한 APK를 자동으로 빌드할 수 있습니다.
[다중 APK 빌드 방법](https://developer.android.com/studio/build/configure-apk-splits?hl=ko)

# settings.gradle
프로젝트 루트 디렉토리에 위치하며 Gradle이 앱을 빌드할때 어떤 모듈을 포함해야하는지 알려준다. 대부분의 프로젝트는 다음과 같다.
```kotlin
include(":app")
```
하지만 멀티 모듈 프로젝트는 각각의 모듈을 지정해줘야한다.

# 최상위 빌드 파일 build.gradle
프로젝트 루트 디렉토리에 위치하며 프로젝트 내 모든 모듈에 적용되는 설정을 정의한다. 기본적으로 최상위 빌드 파일은 buildscript 블록을 사용하여 프로젝트의 모든 모듈에 공통적 인 Gradle 저장소 및 종속성을 정의합니다. 다음 코드 샘플은 새 프로젝트를 만든 후 최상위 build.gradle에서 찾을 수있는 기본 설정 및 DSL 요소를 설명합니다.

```kotlin
/**
 * 빌드스크립트 블록은 리파지토리와 종속성을 설정하는곳이며 모듈의 종속성을 포함하면 안됩니다.
 * 예를들어, 이 블록은 안드로이드 앱 모듈을 빌드하는데 필요한 추가적인 지시를 제공하기 때문에
 * 종속성으로서의 Gradle을 위한 안드로이드 플러그인을 포함하고있습니다.
 */

buildscript {

    /**
     * 리파지토리 블록은 Gradle이 의존성을 검색 혹은 다운로드 할때 사용할 저장소를 설정합니다.
     * Gradle pre-configures는 원격 저장소인 JCenter, Maven Central, Ivy 등을 지원합니다.
     * 물론 로컬 저장소나 자신의 원격 저장소를 사용할 수도 있습니다.
     * 밑에 코드는 Gradle 저장소로서 JCenter를 사용합니다.
     */

    repositories {
        google()
        jcenter()
    }

    /**
     * dependencies 블록은 프로젝트를 빌드할때 사용한 Gradle의 의존성 버전을 설정합니다.
     */

    dependencies {
        classpath("com.android.tools.build:gradle:4.2.0")
    }
}

/**
 * allprojects 블록은 프로젝트안에 모든 모듈의 서드파티 플러그인이나 라이브러리 같은 리파지토리와 의존성을 설정합니다.
 * 하지만 각각의 모듈 레벨 build.gradle 파일에서 모듈 전용 의존성을 설정해야합니다.
 *  Android Studio에는 기본적으로 JCenter 및 Google의 Maven 저장소가 포함되어 있지만 종속성을 구성하지 않습니다 (일부 필요한 템플릿을 선택하지 않는 한).
 */

allprojects {
    repositories {
        google()
        jcenter()
    }
}

```

# 프로젝트 범위 프로퍼티 설정
여러 모듈을 포함하는 Android 프로젝트의 경우 프로젝트 수준에서 특정 속성을 정의하고 모든 모듈에서 공유하는 것이 유용 할 수 있습니다. 최상위 build.gradle 파일의 ext 블록에 추가 속성을 추가하여이를 수행 할 수 있습니다.

```kotlin
buildscript {...}

allprojects {...}

//추가적인 객체는 커스텀 프로퍼티에서 사용할 수 있으며 프로젝트의 모든 모듈에서 사용할 수 있습니다.
//다음은 정의 할 수있는 프로퍼티 유형의 몇 가지 예입니다.
extra["compileSdkVersion"] = 28
// 특정한 의존성 버전을 명시한 프로퍼티를 만들 수도 있습니다.
// 모듈간에 일관된 버전이 있으면 충돌을 피할 수 있습니다.
extra["supportLibVersion"] = "28.0.0"
...
}
...

동일한 프로젝트의 모듈에서 이러한 속성에 액세스하려면 모듈의 build.gradle 파일에서 다음 구문을 사용합니다 (아래 섹션에서이 파일에 대해 자세히 알아볼 수 있음).

```kotlin
android {
    //다음 구문을 사용하여 프로젝트 레벨에서 정의한 프로퍼티에 액세스합니다.
    // rootProject.extra["property_name"]
    compileSdkVersion(rootProject.extra["sdkVersion"])

    // Alternatively, you can access properties using a type safe delegate:
    val sdkVersion: Int by rootProject.extra
    ...
    compileSdkVersion(sdkVersion)
}
...
dependencies {
    implementation("com.android.support:appcompat-v7:${rootProject.ext.supportLibVersion}")
    ...
}

```

# 모듈 레벨 빌드 파일

각 project / module / 디렉터리에있는 모듈 수준 build.gradle 파일을 사용하면 해당 파일이있는 특정 모듈에 대한 빌드 설정을 구성 할 수 있습니다. 이러한 빌드 설정을 구성하면 추가 빌드 유형과 같은 사용자 지정 패키징 옵션을 제공 할 수 있습니다. 및 제품 버전, 기본 / 앱 매니페스트 또는 최상위 build.gradle 파일의 설정을 재정의합니다.

이 샘플 Android 앱 모듈 build.gradle 파일은 알아야 할 몇 가지 기본 DSL 요소 및 설정을 설명합니다.

```kotlin
/**
 * 빌드 구성의 첫 번째 섹션은 Gradle 용 Android 플러그인을 이 빌드에 적용하고 Android 블록을 사용하여 Android 관련 빌드 옵션을 지정할 수 있도록 합니다.
 */

plugins {
    id("com.android.application")
}

/**
 * 안드로이드 블록은 모든 안드로이드 전용 빌드 옵션을 설정합니다.
 */

android {

    /**
     * compileSdkVersion은 앱을 컴파일할때 사용할 안드로이드 API 레벨 Gradle을 설정합니다.
     * 이 말은 앱이 설정한 API레벨이하의 모든 기능들을 사용할 수 있음을 의미합니다.
     */

    compileSdkVersion(28)

    /**
     * buildToolsVersion은 Gradle이 앱을 빌드하는 데 사용해야하는 SDK 빌드 도구, 명령 줄 유틸리티 및 컴파일러의 버전을 지정합니다. 
     * SDK Manager를 사용하여 빌드 도구를 다운로드해야합니다.
     * 플러그인은 기본적으로 추천되는 빌드 툴 버전을 사용하기 때문에 이 속성은 선택입니다.
     */

    buildToolsVersion = "30.0.2"

    /**
     * The defaultConfig block encapsulates default settings and entries for all
     * build variants, and can override some attributes in main/AndroidManifest.xml
     * dynamically from the build system. You can configure product flavors to override
     * these values for different versions of your app.
     */

    defaultConfig {

        /**
         * applicationId uniquely identifies the package for publishing.
         * However, your source code should still reference the package name
         * defined by the package attribute in the main/AndroidManifest.xml file.
         */

        applicationId = "com.example.myapp"

        // Defines the minimum API level required to run the app.
        minSdkVersion(15)

        // Specifies the API level used to test the app.
        targetSdkVersion(28)

        // Defines the version number of your app.
        versionCode = 1

        // Defines a user-friendly version name for your app.
        versionName "1.0"
    }

    /**
     * The buildTypes block is where you can configure multiple build types.
     * By default, the build system defines two build types: debug and release. The
     * debug build type is not explicitly shown in the default build configuration,
     * but it includes debugging tools and is signed with the debug key. The release
     * build type applies Proguard settings and is not signed by default.
     */

    buildTypes {

        /**
         * By default, Android Studio configures the release build type to enable code
         * shrinking, using minifyEnabled, and specifies the default Proguard rules file.
         */

        getByName("release") {
            minifyEnabled = true // Enables code shrinking for the release build type.
            proguardFiles(
                getDefaultProguardFile("proguard-android.txt"),
                "proguard-rules.pro"
            )
        }
    }

    /**
     * The productFlavors block is where you can configure multiple product flavors.
     * This allows you to create different versions of your app that can
     * override the defaultConfig block with their own settings. Product flavors
     * are optional, and the build system does not create them by default.
     *
     * This example creates a free and paid product flavor. Each product flavor
     * then specifies its own application ID, so that they can exist on the Google
     * Play Store, or an Android device, simultaneously.
     *
     * If you declare product flavors, you must also declare flavor dimensions
     * and assign each flavor to a flavor dimension.
     */

    flavorDimensions = "tier"
    productFlavors {
        create("free") {
            dimension = "tier"
            applicationId = "com.example.myapp.free"
        }

        create("paid") {
            dimension = "tier"
            applicationId = "com.example.myapp.paid"
        }
    }
}

/**
 * The dependencies block in the module-level build configuration file
 * specifies dependencies required to build only the module itself.
 * To learn more, go to Add build dependencies.
 */

dependencies {
    implementation(project(":lib"))
    implementation("com.android.support:appcompat-v7:28.0.0")
    implementation(fileTree(mapOf("dir" to "libs", "include" to listOf("*.jar"))))
}
```

# Gradle 속성 파일
또한 Gradle에는 루트 프로젝트 디렉터리에 있는 두 개의 속성 파일이 포함되며 이 파일을 이용하여 Gradle 빌드 툴킷 자체의 설정을 지정할 수 있습니다.

## gradle.properties
 이 파일에서는 프로젝트 범위의 Gradle 설정을 구성할 수 있습니다(예: Gradle 데몬의 최대 힙 크기). 자세한 내용은 빌드 환경을 참조하세요.

## local.properties
다음을 포함하여 빌드 시스템의 로컬 환경 속성을 구성합니다.
* ndk.dir - NDK 경로. 이 속성은 지원 중단되었습니다. 다운로드한 모든 NDK 버전은 Android SDK 디렉터리의 ndk 디렉터리에 설치됩니다.
* sdk.dir - SDK의 경로
* cmake.dir - CMake 경로
* ndk.symlinkdir - Android 스튜디오 3.5 이상에서 NDK 심볼릭 링크를 만듭니다. 이 링크는 설치된 NDK 경로보다 짧을 수 있습니다.

# 소스 세트
Android 스튜디오는 논리적으로 각 모듈의 소스 코드와 리소스를 소스 세트로 그룹화합니다. 모듈의 main/ 소스 세트에는 모든 빌드 변형에 사용되는 코드와 리소스가 포함됩니다. 추가적인 소스 세트 디렉터리는 선택사항이며, 새 빌드 변형을 구성할 때 Android 스튜디오에서 자동으로 만드는 것은 아닙니다. 그러나 main/과 유사한 소스 세트를 생성하면, Gradle이 특정 앱 버전을 빌드할 때만 사용해야 하는 파일과 리소스를 쉽게 구성할 수 있습니다.

## src/main/
이 소스 세트에는 모든 빌드 변형에 공통인 코드와 리소스가 포함됩니다.
## src/buildType/
특정 빌드 유형에 관한 코드와 리소스만 포함하려면 이 소스 세트를 생성합니다.
## src/productFlavor/
특정 제품 버전에 관한 코드와 리소스만 포함하려면 이 소스 세트를 생성합니다.
> 참고: 여러 제품 버전을 결합하도록 빌드를 구성하는 경우 버전 차원 간에 제품 버전의 각 조합에 관한 소스 세트 디렉터리를 생성할 수 있습니다(예: src/productFlavor1ProductFlavor2/).

## src/productFlavorBuildType/
특정 빌드 변형에 관한 코드와 리소스만 포함하려면 이 소스 세트를 생성합니다.
예를 들어, 'fullDebug' 버전의 앱을 생성하기 위해 빌드 시스템은 다음 소스 세트에서 코드, 설정 및 리소스를 병합합니다.

* src/fullDebug/(빌드 변형 소스 세트)
* src/debug/(빌드 유형 소스 세트)
* src/full/(제품 버전 소스 세트)
* src/main/(기본 소스 세트)

> 참고: Android 스튜디오에서 새 파일이나 디렉터리를 만들 경우, File > New 메뉴 옵션을 사용하여 특정 소스 세트의 파일이나 디렉터리를 만들 수 있습니다. 선택할 수 있는 소스 세트는 빌드 구성을 기준으로 하며, 필수 디렉터리가 아직 없는 경우 Android 스튜디오가 자동으로 생성합니다.

서로 다른 소스 세트에서 동일한 파일의 서로 다른 버전을 포함하는 경우, Gradle은 다음 우선순위에 따라 사용할 파일을 결정합니다(왼쪽의 소스 세트가 오른쪽 소스 세트의 파일 및 설정을 재정의함).

> 빌드 변형 > 빌드 유형 > 제품 버전 > 기본 소스 세트 > 라이브러리 종속 항목

이렇게 하면 Gradle은 개발자가 빌드하려는 빌드 변형에 관련된 파일을 사용할 수 있으며, 앱의 다른 버전에 공통되는 활동, 애플리케이션 로직 및 리소스를 재사용할 수 있습니다. 여러 매니페스트를 병합할 때, Gradle은 동일한 우선순위를 사용하므로 각 빌드 변형은 최종 매니페스트에서 다양한 구성요소 또는 권한을 정의할 수 있습니다. 맞춤 소스 세트 만들기에 관한 자세한 내용은 빌드 변형 소스 세트 만들기를 참조하세요.

***
https://gradle.org/   
https://developer.android.com/studio/build   
https://developer.android.com/studio/build/build-variants#build-types  
https://developer.android.com/studio/build/build-variants#product-flavors  
https://developer.android.com/studio/build/dependencies 
https://developer.android.com/studio/build/configure-apk-splits  