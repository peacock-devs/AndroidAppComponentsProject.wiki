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

### Android Studio Gradle

The Android Studio build system is based on Gradle, and the **Android Gradle plugin adds several features that are specific to building Android apps**. Although the Android plugin is typically updated in lock-step with Android Studio, **the plugin (and the rest of the Gradle system) can run independent of Android Studio and be updated separately.**

- Gradle and the Android plugin run independent of Android Studio. This means that you can build your Android apps from within Android Studio, the command line on your machine, or on machines where Android Studio is not installed (such as continuous integration servers).  
👉 Gradle 과 Android plugin 은 안드로이드 스튜디오에서 독립적으로 돌기 때문에, 안드로이드 스튜디오가 설치되지 않는 곳에서도 안드로이드 앱을 빌드할 수 있음.