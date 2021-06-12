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
- 앱의 무료 및 유료 버전과 같이 사용자에게 출시 할 수있는 다양한 버전의 앱을 나타냄  
- 모든 버전의 앱에 공통적 인 부분을 공유하고 재사용하면서 다양한 코드와 리소스를 사용하도록 제품 버전을 사용자 지정 가능  

**Build variants**
- 빌드 할 수있는 앱의 다른 버전을 나타냄  
(ex - 제한된 콘텐츠 세트가 포함 된 무료 앱 버전과 더 많은 콘텐츠가 포함 된 유료 버전)
(ex - API 수준 또는 기타 기기 변형에 따라 다양한 기기를 대상으로하는 다양한 버전의 앱을 빌드 가능)  

**Manifest entries**
- Build variants 구성에서 매니페스트 파일의 일부 속성 값을 지정 가능  
- 매니페스트 파일의 기존 값을 재정의 가능  
- apk 파일에 서로 다른 애플리케이션 이름, 최소 SDK 버전 또는 대상 SDK 버전이있는 모듈에 대해 여러 APK를 생성하려는 경우에 유용  
- [매니페스트 merge](https://developer.android.com/studio/build/manifest-merge)


**Dependencies**
- 빌드 시스템은 로컬 파일 시스템 및 원격 저장소에서 프로젝트 종속성을 관리   
- 종속성의 바이너리 패키지를 수동으로 검색, 다운로드 및 프로젝트 디렉터리로 복사 할 필요가 없음  

**Signing**
- 빌드 구성에서 서명 설정을 지정할 수 있으며 빌드 프로세스 중에 APK에 자동으로 서명됨  
- 빌드시 암호 프롬프트를 방지하기 위해 알려진 자격 증명을 사용하여 기본 키와 인증서로 디버그 버전에 서명  

**Code and resource shrinking**  
- 각 빌드 변형에 대해 서로 다른 ProGuard 규칙 파일 지정 가능  
- R8과 같은 기본 제공 축소 도구를 사용 하여 코드 및 리소스 를 축소하는 적절한 규칙 집합을 적용  

**Multiple APK support**
- 특정 화면 밀도 또는 ABI (애플리케이션 바이너리 인터페이스)에 필요한 코드와 리소스 만 포함하는 다양한 APK를 자동으로 빌드  




***

https://gradle.org/   
https://developer.android.com/studio/build   
https://developer.android.com/studio/build/build-variants#build-types  
https://developer.android.com/studio/build/build-variants#product-flavors  
https://developer.android.com/studio/build/dependencies 
https://developer.android.com/studio/build/configure-apk-splits  