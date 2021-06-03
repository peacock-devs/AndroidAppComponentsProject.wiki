# 안드로이드 빌드
Android 빌드 시스템은 앱 리소스 및 소스 코드를 컴파일하고 개발자가 테스트, 구축, 서명 및 배포할 수 있는 APK로 패키징합니다. Android 스튜디오는 고급 빌드 툴킷인 Gradle을 사용하여 빌드 프로세스를 자동화하고 관리하는 한편, 개발자가 유연한 맞춤형 빌드 구성을 정의할 수 있게 해줍니다. 각 빌드 구성에서는 자체 코드 및 리소스 세트를 정의할 수 있고 모든 앱 버전에 공통되는 부분을 재사용하기도 합니다. Gradle용 Android 플러그인은 빌드 툴킷과 함께 작동하여 Android 애플리케이션을 빌드하고 테스트하는 데 필요한 특정 프로세스와 구성 가능한 설정을 제공합니다.

Gradle과 Android 플러그인은 Android 스튜디오와 독립적으로 실행됩니다. 즉, Android 스튜디오 내에서, 컴퓨터의 명령줄 또는 Android 스튜디오가 설치되지 않은 컴퓨터(예: 지속적 통합 서버)에서 Android 앱을 빌드할 수 있습니다. Android 스튜디오를 사용하지 않는 경우에는 명령줄에서 앱을 빌드하고 실행하는 방법에 관해 알아볼 수 있습니다. 프로젝트를 명령줄 또는 원격 컴퓨터에서 빌드하든지, Android 스튜디오를 사용하여 빌드하든지 간에 빌드의 출력은 동일합니다.

# 빌드 프로세스
![build-process_2x](https://user-images.githubusercontent.com/39053068/120609411-1b287080-c48d-11eb-9b26-a28e458c6153.png)

컴파일러는 소스 코드를 DEX(Dalvik Executable) 파일로 변환하고 그 외 모든 것은 컴파일된 리소스로 변환합니다. 이 DEX 파일에는 Android 기기에서 실행되는 바이트 코드가 포함됩니다.
APK Packager는 DEX 파일과 컴파일된 리소스를 단일 APK로 결합합니다. 그러나, 앱을 Android 기기에 설치하고 배포할 수 있으려면 먼저 APK에 서명해야 합니다.
APK Packager는 디버그 또는 출시 키 저장소를 사용하여 APK에 서명합니다.
디버그 버전의 앱(즉, 테스트 및 프로파일링 전용 앱)을 빌드 중인 경우에는 패키저가 디버그 키 저장소로 앱에 서명합니다. Android 스튜디오는 디버그 키 저장소로 새 프로젝트를 자동으로 구성합니다.
출시 버전의 앱(즉, 외부에 출시할 앱)을 빌드 중인 경우에는 패키저가 출시 키 저장소로 앱에 서명합니다. 출시 키 저장소를 생성하려면 Android 스튜디오의 앱 서명을 참고하세요.
최종 APK를 생성하기 전에, 패키저는 앱이 기기에서 실행될 때 더 적은 메모리를 사용하도록 앱을 최적화하기 위해 zipalign 도구를 사용합니다.
빌드 프로세스가 끝나면 배포, 테스트 또는 외부 사용자에게 출시할 수 있는 앱의 디버그 APK 또는 출시 APK가 생성됩니다.

# 커스텀 빌드 구성

## 빌드 유형
디버그 옵션을 사용 설정하고 디버그 키로 APK에 서명하는 디버그 빌드유형.
APK를 축소 및 난도 처리하고 릴리즈 키로 서명하는 릴리즈 빌드 유형.
[빌드 유형 구성방법](https://developer.android.com/studio/build/build-variants?hl=ko#build-types)

## 제품 버전
제품 버전은 앱의 무료 및 유료 버전과 같이 개발자가 사용자에게 출시할 수 있는 앱의 여러 버전을 의미합니다. 제품 버전을 맞춤설정하여 다양한 코드와 리소스를 사용하면서 앱의 모든 버전에 공통되는 부분을 공유 및 재사용할 수 있습니다. 제품 버전은 선택사항이고 수동으로 만들어야 합니다. 다양한 버전의 앱을 생성하려면, 제품 버전 구성 방법에 관해 알아보세요.
[제품 버전 구성방법](https://developer.android.com/studio/build/build-variants?hl=ko#product-flavors)

## 빌드 변형
위에 빌드 유형과 제품 버전을 조합하여 구성한다.
[빌드 변형 구성 방법](https://developer.android.com/studio/build/build-variants?hl=ko)

## 매니페스트 항목
빌드 변형 구성에서 매니페스트 파일의 일부 속성 값을 지정할 수 있습니다. 이 빌드 값은 매니페스트 파일의 기존 값을 재정의합니다. 이는 모듈에 여러 개의 APK를 생성하려는 경우 각 APK 파일의 애플리케이션 이름이 다르거나, 최소 SDK 버전 또는 타겟 SDK 버전이 다를 때 유용합니다. 여러 개의 매니페스트가 존재하는 경우 Gradle은 매니페스트 설정을 병합합니다.
[매니페스트 설정 병합](https://developer.android.com/studio/build/manifest-merge?hl=ko)

## 종속 항목
빌드 시스템은 로컬 파일 시스템과 원격 저장소에서 프로젝트 종속 항목을 관리합니다. 이렇게 하면 종속 항목의 바이너리 패키지를 수동으로 검색하여 다운로드하고 프로젝트 디렉터리에 복사할 필요가 없습니다.
[빌드 종속 항목 추가방법](https://developer.android.com/studio/build/dependencies?hl=ko)

## 서명
[앱 서명 방법](https://developer.android.com/studio/publish/app-signing?hl=ko)

## 코드 및 리소스 축소
빌드 시스템을 사용하여 각 빌드 변형을 위한 다양한 ProGuard 규칙 파일을 지정할 수 있습니다. 앱을 빌드할 때 빌드 시스템은 R8과 같이 기본 제공되는 축소 도구를 사용하여 코드와 리소스를 축소하는 데 적절한 규칙 세트를 적용합니다.
[코드 및 리소스 축소 방법](https://developer.android.com/studio/build/shrink-code?hl=ko)

## 다중 APK 지원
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
 * The buildscript block is where you configure the repositories and
 * dependencies for Gradle itself—meaning, you should not include dependencies
 * for your modules here. For example, this block includes the Android plugin for
 * Gradle as a dependency because it provides the additional instructions Gradle
 * needs to build Android app modules.
 */

buildscript {

    /**
     * The repositories block configures the repositories Gradle uses to
     * search or download the dependencies. Gradle pre-configures support for remote
     * repositories such as JCenter, Maven Central, and Ivy. You can also use local
     * repositories or define your own remote repositories. The code below defines
     * JCenter as the repository Gradle should use to look for its dependencies.
     */

    repositories {
        google()
        jcenter()
    }

    /**
     * The dependencies block configures the dependencies Gradle needs to use
     * to build your project. The following line adds Android plugin for Gradle
     * version 4.2.0 as a classpath dependency.
     */

    dependencies {
        classpath("com.android.tools.build:gradle:4.2.0")
    }
}

/**
 * The allprojects block is where you configure the repositories and
 * dependencies used by all modules in your project, such as third-party plugins
 * or libraries. However, you should configure module-specific dependencies in
 * each module-level build.gradle file. For new projects, Android Studio
 * includes JCenter and Google's Maven repository by default, but it does not
 * configure any dependencies (unless you select a template that requires some).
 */

allprojects {
    repositories {
        google()
        jcenter()
    }
}

```


