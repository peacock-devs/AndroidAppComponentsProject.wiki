### 안드로이드 빌드 시스템
- 앱 리소스, 소스코드 컴파일후 테스트, 배포, 서명 할 수 있는 APK로 패키징  
- Gradle을 사용하여 빌드 프로세스를 자동화하고 관리하는 동시에 유연한 커스텀 빌드 구성을 정의가능

<img width="578" alt="스크린샷 2021-06-12 오전 8 55 41" src="https://user-images.githubusercontent.com/44129630/121758340-f8b4e800-cb5b-11eb-91ed-739d6c6b5d0f.png">

### Android 앱 모듈의 빌드 프로세스  
1. 컴파일러는 소스 코드를 DEX (Dalvik Executable) 파일로 변환(여기에는 Android 기기에서 실행되는 바이트 코드와 그 밖의 모든 것이 컴파일 된 리소스로 포함됨)
2. APK Packager는 DEX 파일과 컴파일 된 리소스를 단일 APK로 결합(앱을 Android 기기에 설치하고 배포하려면 먼저 APK에 서명 필요)
3. APK Packager는 디버그 또는 릴리스 키 저장소를 사용하여 APK에 서명  
a. 앱의 디버그 버전, 즉 테스트 및 프로파일링용으로만 사용하려는 앱을 빌드하는 경우 Packager는 디버그 키 저장소를 사용하여 앱에 서명    
   Android 스튜디오는 디버그 키 저장소로 새 프로젝트를 자동으로 구성   
b. 외부에서 릴리스하려는 앱의 릴리스 버전을 빌드하는 경우 Packager는 릴리스 키 저장소를 사용하여 앱에 서명   
4. 최종 APK를 생성하기 전에 Packager는 [zipalign](https://developer.android.com/studio/command-line/zipalign) 도구를 사용하여 기기에서 실행할 때 메모리를 적게 사용하도록 앱을 최적화

### Custom build configurations
**Build types**  
- 빌드 유형은 앱을 빌드하고 패키징 할 때 Gradle이 사용하는 특정 속성을 정의하며 일반적으로 개발 수명주기의 여러 단계에 대해 구성  
- 예를들어 디버그 빌드 유형은 디버그 옵션을 활성화하고 디버그 키로 APK에 서명하는 반면,  
  릴리스 빌드 유형은 배포를 위해 APK를 축소, 난독 화 및 서명함
- 앱을 빌드하려면 하나 이상의 빌드 유형을 정의 필요
- Android 스튜디오는 기본적으로 디버그 및 릴리스 빌드 유형을 생성합니다. 
빌드유형 예시 
<img width="677" alt="빌드유형 예시" src="https://user-images.githubusercontent.com/44129630/121759801-7f6cc380-cb62-11eb-92bd-7b98f5c395b9.png">


**Product flavors**


***

https://gradle.org/
https://developer.android.com/studio/build  
https://developer.android.com/studio/build/build-variants#build-types  
