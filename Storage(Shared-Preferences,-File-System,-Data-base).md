내부저장소
외부저장소


앱 데이터를 저장하는 방법  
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
### key-value data 저장  
- [SharedPreferences](https://developer.android.com/reference/android/content/SharedPreferences) 개체의 key-value 쌍을 포함하는 파일을 가리키는 및 간단한 방법 읽고을 쓰기를 제공  
- 저장하려는 key-value 모음이 상대적으로 적은 경우 사용  

### 로컬 데이터베이스  
- Room  


## 스토리지 사용 모범 사례  




## 모든 데이터 관리  
- 모든 파일 액세스라는 특별한 앱 액세스를 제공
- ex)바이러스 백신 앱의 기본 사용 사례는 여러 디렉터리에서 여러 파일을 정기적으로 검사 필요 
     이 검사에서 시스템 파일 선택기를 사용하여 디렉터리를 선택하기 위해 반복적 인 사용자 상호 작용이 필요한 경우 사용자 환경이 좋지 않을 수 있음
     파일 관리자 앱, 백업 및 복원 앱, 문서 관리 앱과 같은 다른 사용 사례에는 유사한 고려 사항이 필요할 수 있음

***
https://developer.android.com/training/data-storage/shared
https://developer.android.com/training/data-storage/app-specific  
https://developer.android.com/reference/android/provider/MediaStore  
https://developer.android.com/training/data-storage/manage-all-files  