안드로이드는 기본적으로 어플에서 하나의 프로세스 하나의 스레드에서 컴포넌트가 실행됨
하지만 앱내에 다른 컴포넌트에서 프로세스를 분리하거나 새로운 스레드를 추가할 수 있다.

# 프로세스
앱내에 모든 컴포넌트는 같은 프로세스에서 실행되는게 일반적이지만 어떤 프로세스에 컴포넌트가 돌아가게 할지 매니페스트에서 설정 가능하다.
컴포넌트 엘리멘트에는  android:process 속성이 있고 프로세스를 지정할 수 있다. 
추가로 나의 컴포넌트를 다른 앱의 프로세스에 속하도록 할 수 있다.

application 엘리먼트에도 android:process가 있고 이하 모든 컴포넌트에 적용된다.

안드로이드 시스템에 의해 프로세스는 언제든 종료될 수 있고 컴포넌트가 가진 규칙에 따라 언젠가 다시 실행될 수 있다.
화면에 보이는 액티비티가 없을 경우 종료될 확률이 높다.

# 스레드
앱이 실행되면 시스템이 앱을 위한 스레드를 생성하는데 이걸 메인 스레드라고 부른다. 메인스레드는 유저 인터페이스 위젯과 렌더링 이벤트를 책임진다.
또한 거의 대부분 앱이 Android UI 툴킷의 구성 요소 (android.widget 및 android.view 패키지의 구성 요소)와 상호 작용하는 스레드다.
시스템은 컴포넌트마다 새로운 스레드를 생성하지 않는다. 같은 프로세스에서 실행되는 모든 컴포넌트는 UI스레드에서 인스턴스화된다.
각 컴포넌트에 대한 시스템 호출은 해당 스레드에서 시작된다. 결과적으로 시스템 콜백에 응답하는 메서드 (예 : 사용자 작업을보고하는 onKeyDown () 또는 수명주기 콜백 메서드)는 항상 프로세스의 UI 스레드에서 실행된다.

예를 들어 사용자가 화면의 버튼을 터치하면 앱의 UI 스레드가 터치 이벤트를 위젯에 전달하고, 위젯은 누른 상태를 설정하고 이벤트 대기열에 무효화 요청을 게시합니다. UI 스레드는 요청을 대기열에서 빼고 자신을 다시 그려야한다고 위젯에 알립니다. 앱이 사용자 상호 작용에 대한 응답으로 집중적 인 작업을 수행하는 경우이 단일 스레드 모델은 애플리케이션을 올바르게 구현하지 않으면 성능이 저하 될 수 있습니다. 특히 모든 것이 UI 스레드에서 발생하는 경우 네트워크 액세스 또는 데이터베이스 쿼리와 같은 긴 작업을 수행하면 전체 UI가 차단됩니다. 스레드가 차단되면 그리기 이벤트를 포함하여 어떤 이벤트도 전달할 수 없습니다. 사용자의 관점에서 응용 프로그램이 중단 된 것처럼 보입니다. 더 나쁜 것은 UI 스레드가 몇 초 이상 (현재 약 5 초) 차단 된 경우 사용자에게 악명 높은 "응용 프로그램이 응답하지 않음"(ANR) 대화 상자가 표시됩니다. 그런 다음 사용자는 응용 프로그램을 종료하고 만족스럽지 않으면 제거 할 수 있습니다. 또한 Android UI 도구 키트는 스레드로부터 안전하지 않습니다. 따라서 작업자 스레드에서 UI를 조작해서는 안됩니다. UI 스레드에서 사용자 인터페이스에 대한 모든 조작을 수행해야합니다. 따라서 Android의 단일 스레드 모델에는 두 가지 규칙이 있습니다. UI 스레드를 차단하지 마십시오. UI 스레드 외부에서 Android UI 툴킷에 액세스하지 마십시오.

안드로이드 싱글 스레드 규칙
1. UI 스레드 막지 않기
2. UI 스레드외에 안드로이드 UI 툴킷 접근하지 않기

### Daemon Thread (데몬 스레드)

데몬 스레드는 주 스레드의 작업을 돕는 보조적인 역할을 수행하는 스레드.

스레드는 각자의 작업이 끝날 때 까지 계속해서 작업을 하게 되어 있다.
BUT, **데몬 스레드는 주(메인) 스레드가 종료될 때 같이 종료되는 점을 이용한 자식 스레드**. 

아래와 같이 스레드 생성 시 true / false 를 설정해줄 수 있다. 디폴트 값은 false.
```
val thread = Thread()
thread.isDaemon = true
```

![image](https://user-images.githubusercontent.com/24906264/123498892-9f75aa00-d66d-11eb-98e0-fd3c49ec3d76.png)

## Thread 구조

Thread 는 Runnable interface 를 implement 한 클래스 객체이다. 

```kotlin
public class Thread implements Runnable {
    ...
}
```

### Thread constructor

아래의 생성자들이 있다. 즉, Thread 를 생성하면서 각 파라미터들을 지정할 수 있다.

- `Runnable target` : the object whose run method is invoked when this thread is started. If null, this thread's run method is invoked.
- `ThreadGroup group` : ThreadGroup: the thread group. If null and there is a security manager, the group is determined by SecurityManager.getThreadGroup(). If there is not a security manager or SecurityManager.getThreadGroup() returns null, the group is set to the current thread's thread group.
- `String name` : the name of the new thread
- `long stackSize`: the desired stack size for the new thread, or zero to indicate that this parameter is to be ignored.
    - The stack size is the approximate number of bytes of address space that the virtual machine is to allocate for this thread's stack. The effect of the stackSize parameter, if any, is highly platform dependent.

```java
public Thread ()

public Thread (Runnable target)

public Thread (ThreadGroup group, Runnable target)

public Thread (String name)

public Thread (ThreadGroup group, Runnable target, String name, long stackSize)
```

### Thread priority

> Every thread has a priority. Threads with higher priority are executed in preference to threads with lower priority.

모든 스레드는 priority 를 가지며, 높은 priority 의 스레드가 낮은 priority 스레드보다 먼저 실행된다.

이는, setPriority() 를 통해 정할 수 있다. 디폴트 값은 아래와 같이 정해진다. (`NORM_PRIORITY`)

```java
private void init(ThreadGroup g, Runnable target, String name,
                      long stackSize, AccessControlContext acc) {
    ...
    Thread parent = currentThread();
    ...
    this.priority = parent.getPriority();
}

/**
 * The default priority that is assigned to a thread.
 */
public final static int NORM_PRIORITY = 5;
```

### Thread.start()

start() 함수가 호출되면 스레드가 실행되기 시작하고, JVM 은 이 thread 의 run() 함수를 호출한다. start() 는 한번만 호출되어야 한다. 

![image](https://user-images.githubusercontent.com/24906264/123498949-04310480-d66e-11eb-8495-8c7d5e2f1803.png)

<br/>

## Runnable

![image](https://user-images.githubusercontent.com/24906264/123498982-62f67e00-d66e-11eb-9801-2f831fff57d6.png)



## 워커 스레드
UI 스레드를 막지 않기 위해 즉시 수행할수 없는 작업은 스레드를 분리하여 수행해야 한다.("background"나 "worker" 스레드)
이떄 UI 변경이 필요할 경우 쓸 수 있는 방법이 세가지 있다.

	• Activity.runOnUiThread(Runnable)
	• View.post(Runnable)
	• View.postDelayed(Runnable, long)

결국에는 워커스레드에서 핸들러를 쓰는게 좋다. 
여러스레드에서 같은 메소드에 접근할 수 있기 때문에 스레드 세이프해야한다.

# Interprocess communication
Android는 RPC (원격 프로 시저 호출)를 사용하는 프로세스 간 통신 (IPC) 메커니즘을 제공합니다.이 메커니즘에서는 메서드가 활동 또는 기타 애플리케이션 구성 요소에 의해 호출되지만 원격으로 (다른 프로세스에서) 실행되고 결과가 호출자에게 반환됩니다. 여기에는 메서드 호출과 데이터를 운영 체제가 이해할 수있는 수준으로 분해하여 로컬 프로세스와 주소 공간에서 원격 프로세스와 주소 공간으로 전송 한 다음 거기에서 호출을 재 조립하고 재연하는 작업이 수반됩니다. 그런 다음 반환 값은 반대 방향으로 전송됩니다. Android는 이러한 IPC 트랜잭션을 수행하는 모든 코드를 제공하므로 RPC 프로그래밍 인터페이스를 정의하고 구현하는 데 집중할 수 있습니다. IPC를 수행하려면 애플리케이션이 bindService ()를 사용하여 서비스에 바인딩해야합니다. 자세한 내용은 서비스 개발자 가이드를 참조하세요.

# View를 참조할때 실수
## 명시적 참조

워커 스레드에서 뷰를 참조하면 작업이 끝나기전에 그 뷰가 뷰 구조에서 제거됐을 수 있다.

뷰는 액티비티에대한 참조를 갖고있는데 만약 액티비티가 종료돼도 스레드 블록 작업이 남아있으면 가비지컬렉터가 그 작업이 끝날때까지 액티비티를 수집할수 없다.
스레드 작업은 액티비티 라이프사이클과 동떨어져있기때문에 이렇게 메모리 릭이 발생할 수 있음.

결론은 UI 오브젝트 접근은 오직 메인스레드에서만 한다.


## 암시적 참조
스태틱이 아닌 이너클래스의 스레드 오브텍트를(asynctask같은) 액티비티안에 선언한다.
결국 스레드 작업이 끝날때까지 액티비티는 제대로 종료되지 않는다.
이 문제를 해결하기 위해선 오버로드된 클래스 인스턴스를 정적클래스 또는 자체 파일로 
정의하여 암시적 참조를 제거해야한다.

다른 방법은 액티비티 라이프사이클 콜백에서 백그라운드 작업을 종료시키는 방법이 있지만 
너무 복잡한다. 액티비티에 UI관계없는 로직을 넣는것도 안좋다. 


## 스레드 지속하기 
액티비티와 상관없이 스레드는 계속 작업할 수 있다.
db에서 사용자 정보를 가져와서 뷰를 업데이트하는 작업이라면 액티비티가 없을때 스레드를 지속할 필요는없다.
반면에 이미지 다운로드중이거나, 디스크에 캐시하거나 할때는 이 방법이 유용하다.
스레드 오브젝트를 라이프사이클안에서 관리하는것은 복잡하다.
이때 ViewModel과 LiveData를 쓴다. 

## 스레드 우선순위 
일반적으로 포 그라운드 그룹의 스레드는 장치에서 전체 실행 시간의 약 95 %를 가져 오는 반면 백그라운드 그룹은 약 5 %를 가져옵니다.

또한 시스템은 Process 클래스를 사용하여 각 스레드에 고유 한 우선 순위 값을 할당합니다.
기본적으로 시스템은 스레드의 우선 순위를 생성 스레드와 동일한 우선 순위 및 그룹 구성원으로 설정합니다. 그러나 애플리케이션은 setThreadPriority ()를 사용하여 스레드 우선 순위를 명시 적으로 조정할 수 있습니다.

##스레드를 위한 헬퍼 클래스
보통은 코틀린의 코루틴을 사용하자.

자바클래스로 이루어진 기본적인 스레딩 클래스로 제공한다. Thread, Runnable, Executors 클래스들이다. HandlerThread 클래스도 있다.


핸들러 스레드는 효과적으로 대기열에서 작업을 가져와 작업하는 장기 실행 스레드입니다.

ThreadPoolExecutor 클래스는 스레드 그룹 생성을 관리하고 우선 순위를 설정하며 해당 스레드간에 작업이 분산되는 방식을 관리합니다. 워크로드가 증가하거나 감소함에 따라 클래스는 워크로드에 맞게 조정하기 위해 더 많은 스레드를 스핀 업하거나 파괴합니다.


# 백그라운드 작업 타입

## Immediate tasks
코루틴과 뷰모델 사용
아니면 자바에서 제공하는 스레드 클래스 사용
사용자가 애플리케이션을 백그라운드로 전환하거나 장치를 다시 시작하더라도 즉시 실행해야하고 지속적인 처리가 필요한 작업의 경우 WorkManager 및 장기 실행 작업 지원을 사용하는 것이 좋습니다.

미디어 재생 또는 활성 탐색과 같은 특정 경우에는 포 그라운드 서비스를 직접 사용할 수 있습니다.

## Deferred tasks
사용자 상호 작용에 직접 연결되지 않고 향후 언제든지 실행할 수있는 모든 작업을 연기 할 수 있습니다. 지연된 작업에 권장되는 솔루션은 WorkManager입니다.
WorkManager를 사용하면 앱이 종료되거나 기기가 다시 시작되는 경우에도 실행될 것으로 예상되는 지연 가능한 비동기 작업을 쉽게 예약 할 수 있습니다. 이러한 유형의 작업을 예약하는 방법을 알아 보려면 WorkManager 설명서를 참조하세요.

## Exact tasks
정확한 시점에 실행해야하는 작업은 AlarmManager를 사용할 수 있습니다.


# 프로세스와 어플리케이션 라이프사이클
Android의 특이하고 근본적인 기능은 애플리케이션 프로세스의 수명이 애플리케이션 자체에 의해 직접 제어되지 않는다는 것입니다. 대신 시스템이 실행중인 것으로 알고있는 응용 프로그램 부분, 이러한 항목이 사용자에게 얼마나 중요한지, 시스템에서 사용 가능한 전체 메모리 양의 조합을 통해 시스템에 의해 결정됩니다.
개발자는 어플리케이션 컴포넌트가 앱의 프로세스에 어떻게 영향을 미치는지 잘 파악해야 한다.

버그 예시로 브로드캐스트리시버가 onReceive 메소드에서 스레드를 시작했을때 return이 되면 시스템은 브로드캐스트리시퍼가 비활성화 상태인줄 안다. 그래서 프로세스가 종료될수 있다.
해결책은 Jobservice를 이용한 브로드캐스트 리시버로 시스템이 여전히 활성화중인것을 알게 해야한다.


## 프로세스 중요도 
	1. 포그라운드 프로세스
		a. 화면위에 액티비티가 실행중이고 유저와 인터렉션 할때(onResume()호출됨)
		b. 브로드캐스트리시퍼 실행중(BroadcastReceiver.onReceive() 메소드 실행중)
		c. 서비스가 코드 실행중(Service.onCreate(), Service.onStart(), or Service.onDestroy())
	2. visible process
		a. 액티비티가 실행중이고 유저에게 보이지만 포그라운드 상태가 아님(onPause() 호출됨). 포그라운드 액티비티가 다이어로그 처럼 실행되고 이전 액티비티는 뒤에 위치하는 경우이다.
		b. 서비스가 Service.startForeground()를 이용해서 포그라운드 서비스로 실행중(사용자가 인식해야하거나 필수적으로 보여야하는 서비스)
		c. 라이브 월페이퍼, 인풋 입력 서비스같이 시스템이 유저에게 보여주기 위해 사용하는 서비스
	3. service process
		a. 서비스 프로세스는 startService () 메소드로 시작된 서비스를 보유하는 프로세스입니다. 이러한 프로세스는 사용자에게 직접 표시되지 않지만 일반적으로 사용자가 관심을 갖는 작업 (예 : 백그라운드 네트워크 데이터 업로드 또는 다운로드)을 수행합니다. 서비스가 30분 이상 실행되는 경우 중요도가 떨어져 cached list에 들어갑니다.
	4. cached process
		a. 현재 필요하지 않아서 시스템이 언제든 종료시킬수 있다. 보통은 여러개의 캐시된 프로세스를 사용할수 있다. 이런 프로세스는 현재 유저에게 보이지 않는 액티비티 인스턴스를 잡고있다. 라이프사이클에 맞게 잘 구현했다면 프로세스가 종료되더라도 다시 액티비티가 실행될때 이전의 상태를 복원하여 새로운 프로세스에서 돌아갈 수 있다.

프로세스의 우선 순위는 프로세스가 가진 다른 종속성에 따라 증가 할 수도 있습니다. 예를 들어, 프로세스 A가 Context.BIND_AUTO_CREATE 플래그를 사용하여 서비스에 바인딩되었거나 프로세스 B에서 ContentProvider를 사용하는 경우 프로세스 B의 분류는 항상 프로세스 A만큼 중요합니다.


## 안드로이드 백그라운드 - Thread, Handler, Looper

MainThread에는 내부적으로 Looper를 가지고 있고, 그 안에는 MessageQueue를 포함하고 있습니다. 그래서 Looper가 MessageQueue에 message나 Runnable 객체를 선입선출로 보관하였가다, 차례로 꺼내게 됩니다. 그리고 Handler는 Looper로 부터 전달 받은 message나 Runnable를 처리하거나 다른 Thread로 부터 받은 message를 MessageQueue에 넣습니다.

### Process 
	• 의미
		○ 메모리에 올라와 실행되고 있는 프로그램 인스턴스
		○ 운영체제로부터 시스템 자원을 할당받는 작업의 단위
		○ 실행된 프로그램
	• 시스템으로부터 할당받는 자원
		○ CPU 시간
		○ 주소 공간
		○ Stack, Heap, Data, Text의 구조로 되어있는 독립된 메모리 영역
	• 특징
		○ Process는 각각 독립된 메모리 영역 (Stack, Heap, Data, Text)을 할당받습니다.
		○ Process당 최소 하나 이상의 Thread(=Main Thread)를 갖습니다.
		○ 각각의 Process는 별도의 주소 공간에서 실행되며, 한 Process는 다른 Process의 변수나 자료구조에 접근할 수 없습니다.
		○ 독립된 공간이기 때문에 한 Process가 다른 Process의 자원에 접근하려면 Process간 통신(IPC)를 사용해야 합니다.

### Thread
	• 의미
		○ Process의 특정한 수행 경로
		○ Process가 할당받은 자원을 이용한 실행 단위
	• 특징
		○ Thread는 Process 내에서 각각 Stack만 할당받고 Code, Data, Heap은 Process 내의 다른 Thread들과 공유합니다.
		○ Thread는 한 Process 내에서 동작되는 실행의 흐름으로, Process 내의 주소 공간이나 자원들을 같은 Process 내의 Thread들과 공유합니다.
		○ 같은 Process 내의 Thread들은 Heap 공간을 공유하지만, Process는 다른 Process의 메모리에 직접 접근할 수 없습니다.
		○ 각각의 Thread는 별도의 Register와 Stack을 갖지만, Heap 메모리는 서로 읽고 쓸 수 있습니다.
		○ 한 Thread가 공유된 Process 자원을 변경하면, 다른 Thread들도 변경 결과를 즉시 볼 수 있습니다.


## 핸들러를 통한 스레드간 통신
![image](https://user-images.githubusercontent.com/39053068/124339557-46b48d00-dbea-11eb-8ae7-94fcccc40f1b.png)
1. 핸들러에 있는 sendMessage()를 통해서 Message(=작업)를 전달합니다.
2. 그럼 핸들러는 Message Queue에 차례대로 넣습니다.
3. 그럼 Looper가 Message Queue로부터 하나씩 Message를 뽑아서 핸들러로 전달합니다.
4. Looper로부터 전달받은 메시지는 handleMessage()를 통해서 작업을 하게 됩니다.


## 루퍼(Looper)
루퍼는 스레드당 하나씩 밖에 가질 수 없고, 루퍼는 Message Queue가 비어 있는 동안 아무 행동도 하지 않고, 메시지가 들어오면 해당 메시지를 꺼내 적절한 Handler로 전달합니다. 기본적으로 새로 생성한 스레드는 루퍼를 가지지 않고 Looper.prepare() 메서드를 호출해야지 Looper가 생성이 됩니다.
루퍼는 무한히 실행되는 메시지 루프를 통해 큐에 메시지가 들어오는지 감시하며 들어온 메시지를 처리할 핸들러를 찾아서 handleMessage()를 호출합니다.

## 핸들러 스레드(Handler Thread)
메인 Thread는 기본적으로 Looper가 생성되어 있지만, 일반적으로 새로 생성된 Thread는 Looper를 가지고 있지 않아 메시지를 받을 수 없습니다. 이때 메시지를 받기 위해서는 Looper.prepare()메서드와 Looper.loop()에서드를 통해 Looper를 생성하고 메시지를 받을 수 있습니다. 이를 쉽게 이용하기 위한 HandlerThread는 Thread를 상속하고 자동으로 Looper.prepare()와 Looper.loop()를 실행하여 개별 Looper를 가지는 내부에서 무한루프를 도는 백그라운드 스레드입니다.
백그라운드에서 어떤 작업을 처리해야하는데, 순차적으로 처리를 해야한다면 이용할 수 있는 클래스입니다.

스레드란, 프로세스 내에서 "순차적으로 실행되는 실행 흐름"의 최소 단위를 말합니다. 프로그램의 main() 함수로부터 시작되는 최초 실행 흐름 또한 하나의 스레드이며, 이를 메인 스레드라고 부릅니다.
안드로이드 앱에서 메인 스레드는 메시지 큐(Message Queue) 수신을 대기하는 루프를 실행하며, 사용자 입력과 시스템 이벤트, 화면 그리기 등의 메시지가 수신되면 각 메시지에 매핑된 핸들러의 메서드를 실행합니다.

## 메시지. (Message, android.os.Message)

스레드 통신에서 핸들러를 사용하여 데이터를 보내기 위해서는, 데이터 종류를 식별할 수 있는 식별자와 실질적인 데이터를 저장한 객체, 그리고 추가 정보를 전달할 객체가 필요합니다. 즉, 전달할 데이터를 한 곳에 저장하는 역할을 하는 클래스가 필요한데요, 이 역할을 하는 클래스가 바로 Message 클래스입니다. ( https://developer.android.com/reference/android/os/Message)
하나의 데이터를 보내기 위해서는 한 개의 Message 인스턴스가 필요하며, 일단 데이터를 담은 Message 객체를 핸들러로 보내면 해당 객체는 핸들러와 연결된 메시지 큐(Message Queue)에 쌓이게 됩니다.

## 메시지 큐. (MessageQueue, android.os.MessageQueue)
메시지 큐(Message Queue)는 이름 그대로 Message 객체를 큐(Queue) 형태로 관리하는 자료 구조를 말합니다. 큐(Queue)라는 이름답게 FIFO(First In First Out) 방식으로 동작하기 때문에, 메시지는 큐에 들어온 순서에 따라 차례대로 저장됩니다. (First In). 그리고 가장 먼저 들어온 Message 객체부터 순서대로 처리됩니다. (First Out).( https://developer.android.com/reference/android/os/MessageQueue)
안드로이드의 메시지 큐는 MessageQueue 클래스에 구현되어 있으며, 앱의 메인 스레드에서 기본적으로 사용되고 있습니다. 하지만 개발자가 MessageQueue 객체를 직접 참조하여 메시지를 전달하거나, 메시지를 가져와서 처리하지는 않습니다. 메시지 전달은 메시지 큐에 연결된 핸들러(Handler)를 통해서, 그리고 메시지 큐로부터 메시지를 꺼내고 처리하는 역할은 루퍼(Looper)가 수행하기 때문입니다.

## 루퍼. (Looper, android.os.Looper)
MessageQueue는 Message 객체 리스트를 관리하는 클래스일 뿐, 큐에 쌓인 메시지 처리를 위한 핸들러를 실행시키지는 않습니다. 메시지 루프, 즉, 메시지 큐로부터 메시지를 꺼내온 다음, 해당 메시지와 연결된 핸들러를 호출하는 역할은 루퍼(Looper)가 담당합니다. "루퍼(Looper)"라는 이름에서 알 수 있듯이, 메시지 처리를 위한 메시지 루프(Message loop)를 실행하는 것이죠. 

안드로이드 앱의 메인 스레드에는 Looper 객체를 사용하여 메시지 루프를 실행하는 코드가 이미 구현되어 있고, 해당 루프 안에서 메시지 큐의 메시지를 꺼내어 처리하도록 만들어져 있습니다. 메인 스레드에서 메시지 루프와 관련된 코드를 개발자가 추가적으로 작성할 필요는 없는 것이죠. 개발자가 할 일은, 메인 스레드로 전달할 Message 객체를 구성하고, 스레드의 메시지 큐에 연결된 핸들러(Handler)를 통해 해당 메시지를 보내기만 하면 됩니다.


##  핸들러(Handler, android.os.Handler)
핸들러(Handler)는 스레드의 루퍼(Looper)와 연결된 메시지 큐로 메시지를 보내고 처리할 수 있게 만들어줍니다. 메인 스레드의 메시지 처리 흐름에서, 메시지 전달과 처리를 위해 개발자가 접근할 수 있는 창구 역할을 수행한다고 할 수 있죠.( https://developer.android.com/reference/android/os/Handler)

스레드와 연관된 핸들러를 얻기 위해서는, 간단하게 new 키워드를 사용하여 Handler 클래스 인스턴스를 생성하기만 하면 됩니다. 그러면 새로운 Handler 인스턴스는 자동으로 해당 스레드와 메시지 큐에 연결(bound)되고, 그 시점부터 핸들러를 통해 메시지를 보내고 처리할 수 있게 됩니다.


여기까지, 핸들러(Handler)를 통해 안드로이드 스레드 통신이 수행될 때 필요한, 메시지 전달 시스템을 구성하는 요소들에 대해 간략히 알아봤는데요. 이제 안드로이드에서 제공되는 핸들러(Handler)를 사용하여 스레드 통신을 구현하는 절차와, 핸들러가 제공하는 추가적인 기능에는 어떤 것들이 있는지 좀 더 자세하게 알아보도록 하겠습니다.

핸들러(Handler)가 스레드의 메시지 큐(Message Queue)에 메시지(Message)를 보내거나, 수신된 메시지(Message)를 처리할 때 사용하는 클래스라고 설명했었는데요. 사실, 보다 정확한 표현을 위해서는, 여기에 한 가지가 더 추가되어야 합니다. 바로 Runnable 객체도 보낼 수 있다는 것이죠.

![image](https://user-images.githubusercontent.com/39053068/124339612-9eeb8f00-dbea-11eb-945d-e7a9e62ec035.png)

"핸들러(Handler)는 스레드의 메시지 큐(MessageQueue)와 관련된 Message 및 Runnable 객체를 보내고 처리할 수 있게 만들어준다"는 내용입니다. 그런데 여기서, Runnable 객체를 보낼 수 있다는 문장은, 구체적으로 무엇을 의미하는 걸까요? Message를 보내는 것과 Runnable을 보내는 것은 어떤 차이가 있는 걸까요?

메시지(Message)와 핸들러(Hander)를 사용하여 스레드 통신을 수행하는 주 목적은, 핸들러를 통해 데이터를 전달하여, 전달된 데이터 처리를 위해 작성된 대상 스레드의 코드가 실행되도록 만드는 것입니다. 이를 위해, 메시지 객체(what, object, arg1, arg2, ...)에 값을 채워 수신 스레드의 핸들러에 보내고, 수신 측 스레드에서는 handleMessage() 메서드를 오버라이드하여 수신된 메시지 객체를 처리하기 위해 작성된 코드를 실행하는 것이죠.

그런데 Message 객체를 사용하는 방법에는 조금 번거로운 절차가 필요합니다. 메시지에 저장된 데이터의 종류를 식별하기 위한 값을 상수로 정의해야 하고, handleMessage()에서는 상수 값에 따른 처리 코드를 조건 문으로 작성해야 합니다. 그리고 메시지를 보내는 측에서도, 전달할 데이터 종류에 따라 별도의 Message 객체를 구성하고 값을 채워 보내야 합니다. 오직, 대상 스레드에 작성된 코드를 실행하기 위해서 말이죠.

여기서, 한 가지 질문을 던져 보겠습니다. 핸들러 사용의 주 목적이 대상 스레드의 코드를 실행하는 것이라면, 메시지를 통해 데이터를 전달하는 번거로운 과정을 거치지 말고, 그냥 "실행 코드"를 바로 보내면 되지 않을까요? 즉, 핸들러에 실행 코드가 담긴 객체를 보내고, 대상 스레드에서는 수신된 객체의 코드를 직접 실행하도록 만드는 것입니다.

![image](https://user-images.githubusercontent.com/39053068/124339617-aa3eba80-dbea-11eb-878e-14ca5693599a.png)

### Runnable 객체 전달 기능 구현

```JAVA
public class MainActivity extends AppCompatActivity {
TextView clockTextView ;
    private static Handler mHandler ;
@Override
    protected void onCreate(Bundle savedInstanceState) {
        // ... 코드 계속.
mHandler = new Handler() ;
// 핸들러로 전달할 runnable 객체. 수신 스레드 실행.
        final Runnable runnable = new Runnable() {
            @Override
            public void run() {
                Calendar cal = Calendar.getInstance();
                SimpleDateFormat sdf = new SimpleDateFormat("HH:mm:ss");
                String strTime = sdf.format(cal.getTime());
                clockTextView = findViewById(R.id.clock);
                clockTextView.setText(strTime);
            }
        } ;
// 새로운 스레드 실행 코드. 1초 단위로 현재 시각 표시 요청.
        class NewRunnable implements Runnable {
            @Override
            public void run() {
                while (true) {
                    try {
                        Thread.sleep(1000);
                    } catch (Exception e) {
                        e.printStackTrace() ;
                    }
                    mHandler.post(runnable) ;
                }
            }
        }
        NewRunnable nr = new NewRunnable() ;
        Thread t = new Thread(nr) ;
        t.start() ;
    }
}

```
메인스레드도 결국 핸들러 스레드다. 전 앱에 걸쳐 라이프싸이클이나 인풋이벤트나 다른 앱으로 부터 온 이벤트 콜백을 처리한다.

메시지큐는 작업(메시지들,runnable)들의 목록이다. 안드로이드는 메인스레드에서 사용한다.
루퍼와 헬들러와 함께 메시지큐는 안드로이드 스레딩에 부분이며 시스템 전반에 걸쳐 사용된다.

메시지큐는 루퍼가 보낸 메시지 목록들을 가지고 있다. 핸들러 오브젝트가 루퍼와 연계해서 메시지큐에 메지시를 보낸다.

루퍼는 스레드를 유지하는 역할을 한다. 
현재 스레드에 대한 MessageQueue를 제공하는 일종의 작업자입니다. Looper는 메시지 대기열을 반복하고 처리 할 해당 스레드에 메시지를 보냅니다.


스레드당 하나의 루퍼와 메시지큐가 있다. 핸들러는 여러 개 있을 수 있다.
장기 실행 작업을 실행하려면 스레드를 만들어야합니다. 핸들러는 두 스레드간에 통신하는 데 매우 편리한 개체입니다.
그래서 우리는 핸들러와 스레드 사이에서 선택할 수 없습니다. 스레드를 사용하여 무거운 작업을 수행하고 백그라운드 스레드가 작업을 다른 스레드 (대부분의 경우 UI 스레드)에서 수행하도록 트리거하는 경우 핸들러를 사용합니다.
MessageQueue를 사용하면 실행이 순차적이므로 동시 스레드의 경우 경쟁 조건을 피할 수 있습니다. 일반적으로 작업이 완료되면 스레드를 다시 사용할 수 없습니다.
하지만 루퍼의 도움을받는 스레드는 quit 메서드를 호출 할 때까지 활성 상태로 유지되므로 백그라운드에서 작업을 실행할 때마다 새 인스턴스를 만들 필요가 없습니다.


# 스레드 클래스 종류
HandlerThread: Thread for callbacks
ThreadPoolExecutor: Running lots of parallel work
IntentService: Helps get intents off the UI thread


## HandlerThread
일반적인 자바 스레드 클래스에 서브클래스다. 장기 실행 스레드로서 큐에서 작업을 꺼내 실행한다. 다음과 같은 요소와 연계된다.

루퍼: 스레드를 유지하고 메시지큐를 갖고 있다.
메시지큐: 루퍼가 보낸 메시지 목록들을 갖고있다.
핸들러: 스레드의 메시지큐를 이용해 메시지를 보내고 처리할 수 있게 해준다.

UI업데이트 하지 않는 백그라운드 장기 실행 작업에 적합하다

## ThreadPoolExecutor

스레드들에 작업을 할당하고 유지시키며 종료시킨다. 
내부에 워크큐가 있어서 스레드들에 작업들을 할당하고 상태를 관리한다.


## Runnable
스레드에서 실행할 코드다
```JAVA
Runnable mRunnable = new Runnable() {
  @Override
  public void run() {
  // Do some work
  }
};

```
## Executor
task execution으로부터 작업을 분리하고 Runnable을 실행한다
```JAVA
Executor mExecutor = Executors.newSingleThreadExecutor(); mExecutor.execute(mRunnable);
```
## ExecutorService
비동기 작업을 관리하는 Executor다.

## ThreadPoolExecutor
스레드 풀에 작업을 할당하는 ExecutorService다.

PU가 특정 수의 스레드 만 병렬로 실행할 수 있기 때문에 더 많은 스레드가 항상 좋은 것은 아닙니다. 이 숫자를 초과하면 CPU는 우선 순위에 따라 할당 할 스레드를 결정하기 위해 비용이 많이 드는 계산을해야합니다.
ThreadPoolExecutor의 인스턴스를 만드는 동안 초기 스레드 수와 최대 스레드 수를 지정할 수 있습니다. 스레드 풀의 작업 부하가 변경되면 일치하는 라이브 스레드 수를 확장합니다.


ThreadPoolExecutor 는 많은 수의 작업을 병렬적으로 실행할때 사용한다.큐에 작업추가하기, 작업 취소, 작업 우선순위 지정을 지원한다.


## IntentService
서비스의 서브클래스다.

서비스는 앱이 종료된 이후에 작업이 필요할때 유용하다.
서비스는 백그라운드에서 오랬동안 실행될 수 있다. 

인텐트 서비스는 일반 서비스와 동일한 방식으로 시작됩니다 (메인 스레드에서 startService ()를 호출하여). onStartCommand ()가 아닌 onHandleIntent ()에서 각 인 텐트를 처리합니다. 작업자 스레드를 사용하고 작업이 부족하면 자체적으로 중지됩니다. 이를 사용하려면 IntentService를 확장하고 onHandleIntent ()를 구현해야합니다.
참고 : IntentService는 단일 작업자 스레드에서 실행되는 반면 Service는 기본 스레드에서 실행됩니다. 한 번에 하나의 요청 만 처리됩니다.
IntentService에는 Android 8.0 (API 레벨 26)에 적용되는 모든 백그라운드 실행 제한이 적용됩니다. 대부분의 경우 Android 8.0 이상에서 실행할 때 서비스 대신 작업을 사용하는 JobIntentService를 사용하는 것이 좋습니다.

IntentService는 요청시 비동기 요청을 처리합니다. 서비스가 여러 요청을 동시에 처리 할 필요가없는 경우 가장 좋은 옵션입니다.


***

### Reference 
* https://developer.android.com/guide/background?hl=ko
* https://developer.android.com/guide/background/threading?hl=ko
* https://developer.android.com/topic/performance/background-optimization?hl=ko
* https://recipes4dev.tistory.com/category/ANDROID%20%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/THREAD