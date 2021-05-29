# 안드로이드 파일시스템  
> Android uses a file system that's similar to disk-based file systems on other platforms. The system provides several options for you to save your app data:

1. 각각 앱이 소유한 저장소(App-specific storage)
2. 공유저장소(Shared storage)
3. Preferences 
4. database

<img width="607" src="https://user-images.githubusercontent.com/44129630/120051128-5e807a80-c05a-11eb-997f-1134fb59f670.png">  

## 저장소
### 각각 앱이 소유한 저장소(Access app-specific files) 
**다른앱이 액세스 할 필요가 없거나 액세스 해서는 안되는 파일들을 저장할 수 있는 위치**  
- 내부 저장소 디렉터리
  - 영구 파일을 저장하기 위한 위치+캐시 데이터를 저장하기 위한 위치를 포함  
  - 시스템은 다른 앱이 이러한 위치에 액세스하지 못하도록 차단하며 Android 10 (API 레벨 29) 이상에서는 이러한 위치가 암호화  
  - 해당 앱만 액세스 할 수 있는 민감한 데이터를 저장하기에 좋은 장소   

- 외부 저장소 디렉터리  
  - 영구 파일을 저장하기 위한 위치+캐시 데이터를 저장하기 위한 위치를 포함  
  - 해당 앱에 적절한 권한이있는 경우 다른 앱이 이러한 디렉터리에 액세스 할 수 있지만 이러한 디렉터리에 저장된 파일은 앱에서만 사용 가능  

사용자가 앱을 제거하면 앱별 저장소에 저장된 파일이 제거됨  
ex) 사진 캡처한 사진이 해당 앱이 제거된 후에도 액세스 할수 있도록 하려면 공유 저장소를 사용하여 미디어 컬렉션에 저장해야함  
[파일 암포화 가능(Jetpack)](https://developer.android.com/topic/security/data)

### 공유저장소  
**사용자가 앱 제거후에도 다른 앱에서 엑세스 해야되는 파일을 저장할 수 있는 저장소**  
ex)캡쳐된 사진 같은 데이터)      
공유 저장소에 다룰 수 있는 데이터 종류(데이터를 저장하고 데이터에 접근하기 위한 API 제공)  
- 미디어 콘텐츠
  - 모든 사진에 대한 공통 위치, 모든 음악 및 오디오 파일에 대한 또 다른 공통 위치 등을 갖게 됨  
  - [MediaStore API를 사용하여 접근](https://developer.android.com/reference/android/provider/MediaStore)
- 문서 및 기타 파일
  - EPUB 형식을 사용하는 PDF 문서 및 책과 같은 다른 파일 유형을 포함하기위한 특수 디렉토리 존재  
  - platform's Storage Access Framework를 사용하여 파일에 접근 가능  
- 데이터셋
  - Android 11 (API 레벨 30) 이상에서 시스템은 여러 앱에서 사용할 수있는 대규모 데이터셋을 캐시함  
  - 머신러닝 및 미디어 재생과 같은 사용 사례를 지원  
  - [BlobStoreManager API를 이용하여 접근](https://developer.android.com/reference/android/app/blob/BlobStoreManager)  
  - ex) 타이핑 도중 사용자가 자주 사용하는 단어를 보여줌 
### Shared Preference
- [SharedPreferences](https://developer.android.com/reference/android/content/SharedPreferences) 개체의 key-value 쌍을 포함하는 파일을 가리키는 및 간단한 방법 읽고을 쓰기를 제공  
- 저장하려는 key-value 모음이 상대적으로 적은 경우 사용  




### 로컬 데이터베이스  
- Room  



## 외부 저장소 사용 권한 및 엑세스 권한
- Android는 외부 저장소에 관한 읽기 및 쓰기 액세스 권한(READ_EXTERNAL_STORAGE 및 WRITE_EXTERNAL_STORAGE, MANAGE_EXTERNAL_STORAGE)을 정의
- 안드로이드 초기버전은 앱전용 디렉토리 바깥의 다른 파일에 접근하기 위해 READ_EXTERNAL_STORAGE 권한이 필요했음
- 또 앱전용 디렉토리 외부의 파일을 쓰기위해선  WRITE_EXTERNAL_STORAGE 권한이 필요했음
- 최근버전에서는 앱의 특정 파일에 대한 접근및 쓰기기능을 결정할때 파일 위치보다 목적에 더 많이 의존
- 안드로이드 11(api level 30) 이상일 경우 WRITE_EXTERNAL_STORAGE 권한은 앱이 저장소에 접근할때 아무 소용이 없음
- 목적 기반의 저장소 모델은 유저 프라이버시를 향상시킴
- 왜냐하면 파일 시스템에서 앱들이 실제로 쓰는 영역만 접근 가능하기 때문임
- 안드로이드 11은 MANAGE_EXTERNAL_STORAGE가 생겼고 이 권한은 앱전용 디렉토리 바깥의 파일과 MediaStore 쓰기권한을 가질 수 있음


## Scoped storage
- 사용자에게 파일에 대한 더 많은 제어 권한을 제공
- 파일 혼란을 제한하기 위해 Android 10 (API 레벨 29)이상을 대상으로하는 앱에는 기본적으로 범위가 지정된 외부 저장소 또는 범위가 지정된 저장소에 대한 액세스 권한이 부여  
- 앱은 외부 저장소의 앱별 디렉터리 및 앱이 만든 특정 유형의 미디어에만 액세스 가능  
- 범위 저장소를 사용하더라도 실행중에 앱이 저장소 관련 권한을 요청할 경우 유저가 확인하는 다이어로그에서 앱이 외부 저장소에대한 광범위한 접근을 요청하고 있음  
- 앱이 앱전용 디렉터리 외부 및 MediaStore API가 액세스 할 수 있는 디렉터리 외부에 저장된 파일에 접근해야하는 경우가 아니면 범위 지정 저장소를 사용해야함   
- 앱전용 파일을 외부 저장소에 저장하는 경우 이러한 파일을 범위가 지정된 저장소에 더 쉽게 적용 가능  
- 이렇게하면 범위가 지정된 저장소가 활성화 된 경우 앱에서 이러한 파일에 대한 액세스를 유지함  


- Andorid 10 이상부터는 직접적으로 external 



## 모든 데이터 관리  
- 모든 파일 액세스라는 특별한 앱 액세스를 제공
- ex)바이러스 백신 앱의 기본 사용 사례는 여러 디렉터리에서 여러 파일을 정기적으로 검사 필요 
     이 검사에서 시스템 파일 선택기를 사용하여 디렉터리를 선택하기 위해 반복적 인 사용자 상호 작용이 필요한 경우 사용자 환경이 좋지 않을 수 있음
     파일 관리자 앱, 백업 및 복원 앱, 문서 관리 앱과 같은 다른 사용 사례에는 유사한 고려 사항이 필요할 수 있음


## Shared Preference

> Interface for accessing and modifying preference data returned by Context.getSharedPreferences(String, int). For any particular set of preferences, there is a single instance of this class that all clients share.

### 내부 구조

- 인터페이스의 구현체는 `SharedPreferencesImpl` 
- 위 구현체에서 데이터는 `private Map<String, Object> mMap;` 에 담겨서, 아래와 같이 데이터를 get() 함.
    ![1](https://user-images.githubusercontent.com/24906264/120054052-a60e0300-c068-11eb-915a-d6c8c96db7fc.png)

- putXXX() 함수는 `private final Map<String, Object> mModified = new HashMap<>()`; 에 의해 아래와 같이 처리됨.
    ![2](https://user-images.githubusercontent.com/24906264/120054053-a7d7c680-c068-11eb-859c-2bbb9157ac93.png) 


### commitToMemory()

- putXXX() 을 통해 데이터 수정을 한 경우는, private 함수인 commitToMemory() 에 의해 처리됨.
- commit() 과 apply() 함수 내부에서 동일하게 위 함수를 호출
- `mModified` 에 넣어 놓은 수정사항들을 처리하는 로직 👇
![3](https://user-images.githubusercontent.com/24906264/120054054-a8705d00-c068-11eb-8ab0-4084577d4d65.png) 


실제로 데이터를 disk 에 write 하는 부분은 아래 함수 호출에 의해 처리됨

```java
SharedPreferencesImpl.this.enqueueDiskWrite(mcr, null/* sync write on this thread okay */);

/**
enqueueDiskWrite 내부에서 writeToFile() 을 호출 
*/ 
```

### commit() vs apply()

- commit() : synchronous 하게 disk 에 값을 저장하고, 저장에 성공하면 true 를 반환
- apply() : commit() 과 달리, 변경사항을 in-memory 에 즉시 저장하면서 asynchronous 하게 디스크에 저장한다.
- 만약 동일한 shared preferences 에, apply() 가 실행중일 때 다른 곳에서 commit() 을 수행하려고 하면, 모든 async commits 들이 완료될 때 까지 commit()은 block 된다.
- 따라서, 결과값이 필요하지 않고, 메인 스레드에서 돌리고 싶다면, apply() 를 사용할것. (by 코드 주석)

아래에서 함수 내부 차이를 보면, `mcr.writtenToDiskLatch.await();` 을 처리하는 방식이 다르다.

- apply() 에서는 스레드를 사용해 asynchronous 하게
- commit() 에서는 synchronous 하게 

| apply() | commit() |
| ---------- | ----------- |
| ![4](https://user-images.githubusercontent.com/24906264/120054055-a908f380-c068-11eb-9033-e58202a993ef.png) | ![5](https://user-images.githubusercontent.com/24906264/120054056-a9a18a00-c068-11eb-98a5-28dca8b9dfa6.png) |

<br/>

---


## Reference
[Data and file storage overview](https://developer.android.com/training/data-storage#pref)  
[App data and files 목차 공식문서](https://developer.android.com/guide/topics/data)  
[Preference Jetpack 에서 어떻게 사용하는지 공식 문서](https://developer.android.com/guide/topics/ui/settings/use-saved-values)  
https://developer.android.com/training/data-storage/manage-all-files  
https://developer.android.com/training/data-storage/shared  
https://developer.android.com/training/data-storage/app-specific  
https://developer.android.com/reference/android/provider/MediaStore  
https://developer.android.com/training/data-storage/manage-all-files  
https://youngest-programming.tistory.com/386  