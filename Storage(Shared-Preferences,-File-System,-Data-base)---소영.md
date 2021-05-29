## File System

Android uses a file system that's similar to disk-based file systems on other platforms. The system provides several options for you to save your app data:

- **App-specific storage:** Store files that are meant for your app's use only, either in dedicated directories within an internal storage volume or different dedicated directories within external storage. Use the directories within internal storage to save sensitive information that other apps shouldn't access.
- **Shared storage:** Store files that your app intends to share with other apps, including media, documents, and other files.
- **Preferences:** Store private, primitive data in key-value pairs.
- **Databases:** Store structured data in a private database using the Room persistence library.  

<br/>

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

- [Data and file storage overview](https://developer.android.com/training/data-storage#pref)
- [App data and files 목차 공식문서](https://developer.android.com/guide/topics/data)
- [Preference Jetpack 에서 어떻게 사용하는지 공식 문서](https://developer.android.com/guide/topics/ui/settings/use-saved-values)