## Service Overview
서비스는 어플리케이션 컴포넌트이며 백그라운드에서 오래걸리는 작업을 함. 유저 인터페이스를 제공하지 않음. 유저가 다른어플로 넘어가도 서비스는 계속 실행됨 서비스는 네트워크 트랜잭션, 음악재생, 파일 I/O , 컨텐트 프로바이더와 상호작용을 백그라운드에서 할 수 있다.

> A Service is an application component that can perform long-running operations in the **background**. It does not provide a user interface. Once started, a service might continue running for some time, even after the user switches to another application. Additionally, a component can bind to a service to interact with it and even perform interprocess communication (IPC). For example, a service **can handle network transactions, play music, perform file I/O, or interact with a content provider**, all from the background.

> 🙁 **Caution**: A service runs in the **main thread of its hosting process**; the **service does not create its own thread and does not run in a separate process unless you specify otherwise**. You should run any blocking operations on a separate thread within the service to avoid Application Not Responding (ANR) errors.  
출처 : 구글 공식문서

실제로 service 생성 후, onStartCommand()에 while문으로 숫자 계속 세는 작업을 하니, service를 실행한 activity 내 UI가 그려지지 않고, 좀 있다 앱 죽음. 이것이 main thread 위에서 실행된다는 증거.  
<br>

### Types of Services
#### Foreground 
`Foreground service`는 사용자가 알 수 있는 작업을 실행하며 사용자가 앱과 상호 작용하지 않는 경우에도 계속 실행한다.  
중요한 점은, **`Foreground service`를 사용하기 위해서는 알림을 띄워야 한다.**   
아래는 예시  
* **뮤직 플레이어 앱(MeloX, BugX)** : 앱을 사용하면 현재 재생중인 노래가 알림창에 항상 띄워져있는걸 확인할 수 있다.
- **Fitness 앱** : `Foreground service`를 이용해 사용자의 걸음을 기록한다. 상단 노티로 사용자가 지금까지 걸은 거리를 표시해줄 수 있다.  
 
이를 사용하기 위해서는 startForeground() 를 호출한다. 이 메서드에는 두 개의 인자를 넘겨야 한다. 하나는 알림을 식별하기 위한 유니크한 정수형 ID이며, 다른 하나는 Notification 객체이다. 서비스를 전면에서 제외시키기 위해서는 stopForeground() 를 호출한다. stopForeground() 메서드는 boolean 형의 인자를 받는다. 이것은 상태바에 있는 알림을 제거할것인지 여부를 가리킨다.

#### Background 
`Background service`는 사용자 눈에 띄지 않는 작업을 백그라운드에서 실행한다. 즉, 이 서비스는 `foreground service`와 달리 노티를 띄워 사용자에게 알려주지 않기 때문이다.  
예를 들어, 사용자가 커뮤니티앱에서 용량이 매우 큰 게시물을 작성하는 상황을 생각해보자. 사용자는 게시물을 작성하고, 작성완료 버튼을 누를것이다. 작성완료 버튼을 누르면, 사용자가 다른 액티비티로 이동중에도 게시물의 데이터의 업로드가 강제로 종료되지 않도록, 백그라운드 서비스가 시작되어 사용자가 작성한 게시물 정보를 서버에 업로드하는 서비스가 동작되도록 할 수 있다. 그러나 사용자는 이러한 사실에 대해 인지하지 못하고 커뮤니티 앱을 자유롭게 이용할 것이다. 백그라운드 서비스는 두가지 방식으로 시작할 수 있다. `startService()` 메서드를 호출하거나, `bindService()` 를 호출하는 것이다. 백그라운드, 포그라운드 상관없이 모든 서비스 클래스는 동시에 여러개의 요청을 처리해야하는 경우 Service 클래스를 상속받고, Intent로 받은 여러개의 요청을 작업큐에 담아놓고 하나하나 처리하고 싶은 경우 `IntentService` 클래스를 상속받는다.

> Note: If your app targets API level 26 or higher, the system imposes restrictions on running background services when the app itself isn't in the foreground. In most situations, for example, you shouldn't access location information from the background. Instead, schedule tasks using WorkManager.  
출처 : 구글 공식문서

[주의] Android 8.0(API level 26) 이상부터는 백그라운드 서비스 실행에 제한이 있기 때문에, 앱이 종료됐을 때도 `service` 가 실행되어야 한다면 이 경우에는 노티를 띄워서 사용하는 `foreground service`를 사용해야 한다. 또한 위 문서에 따르면,  백그라운드에서 사용자 위치 정보 접근을 하면 안된다.    
#### Bound  
> A service is bound when an application component binds to it by calling bindService(). A bound service offers a client-server interface that allows components to interact with the service, send requests, receive results, and even do so across processes with interprocess communication (IPC). A bound service runs only as long as another application component is bound to it. Multiple components can bind to the service at once, but when all of them unbind, the service is destroyed.

`bindService()`를 호출하여 `application component`와 `service`가 `bind`된다. 바인딩 된 서비스는 구성 요소가 서비스와 상호 작용하고, 요청을 보내고, 결과를 수신하고, 프로세스 간 통신 (IPC)을 통해 프로세스간에이를 수행 할 수 있도록하는 클라이언트-서버 인터페이스를 제공한다. 바인딩 된 서비스는 다른 응용 프로그램 구성 요소가 바인딩 되어있는 동안에만 실행됩니다. 여러 구성 요소를 한 번에 서비스에 바인딩 할 수 있지만 모든 구성 요소가 바인딩 해제되면 서비스가 삭제된다.  
<br>
<br>

### Service 생명주기
`onCreate()` → `onStartCommand()` → `onStart()`

- `Service`가 실행되고 있는 도중에 다시한번 `startService()` 메서드가 호출되면 `onStartCommand()` 주기 부터 실행된다.  마치 Activity의 onResume() 처럼. 그렇기 때문에 **중요한 작업에 대해서는 `onCreate()` 보다는 `onStartCommand()` 메서드에 구현**을 해줘야 한다. (구글에서도 권장)
- 기본 Service의 경우, start 이후 또 start하면 다른 객체가 생기는 것이 아닌, 똑같은 Service의 onStartCommand()만 계속 호출된다. 이때, 파라미터 startId가 1씩 증가한다.  
<br>
<br>


### Service 생성 및 실행 
1. **startService** : 시작하는 서비스

```
class MyService : Service() {
    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        return super.onStartCommand(intent, flags, startId)
    }
}
```  

2. **bindService** : 연결하는 서비스
    - 구성요소와 서비스는 상호작용을 함
    - 서비스가 서버의 역할을 함. 즉, 서비스에게 어떤것을 요청하고 서비스는 값을 반환함
    - IPC로도 사용될 수 있음
    - 하나의 서비스에 여러 액티비티 연결 가능
    - 바인드 객체가 다 사라지면 service 종료

```
class MyIntentService : IntentService("MyIntentService") {

    override fun onHandleIntent(intent: Intent?) {
        when (intent?.action) {
            ACTION_BAZ -> {
                val param1 = intent.getStringExtra(EXTRA_PARAM1)
                val param2 = intent.getStringExtra(EXTRA_PARAM2)
                handleActionBaz(param1, param2)
            }
        }
    }

    private fun handleActionBaz(param1: String, param2: String) {
        for(i in 1..1000) {
            sleep(1000)
        }
    }
}
``` 

## IntentService
서비스의 서브클래스다.

서비스는 앱이 종료된 이후에 작업이 필요할때 유용하다.
서비스는 백그라운드에서 오랬동안 실행될 수 있다. 

인텐트 서비스는 일반 서비스와 동일한 방식으로 시작됩니다 (메인 스레드에서 startService ()를 호출하여). onStartCommand ()가 아닌 onHandleIntent ()에서 각 인 텐트를 처리합니다. 작업자 스레드를 사용하고 작업이 부족하면 자체적으로 중지됩니다. 이를 사용하려면 IntentService를 확장하고 onHandleIntent ()를 구현해야합니다.
참고 : IntentService는 단일 작업자 스레드에서 실행되는 반면 Service는 기본 스레드에서 실행됩니다. 한 번에 하나의 요청 만 처리됩니다.
IntentService에는 Android 8.0 (API 레벨 26)에 적용되는 모든 백그라운드 실행 제한이 적용됩니다. 대부분의 경우 Android 8.0 이상에서 실행할 때 서비스 대신 작업을 사용하는 JobIntentService를 사용하는 것이 좋습니다.

IntentService는 요청시 비동기 요청을 처리합니다. 서비스가 여러 요청을 동시에 처리 할 필요가없는 경우 가장 좋은 옵션입니다.


