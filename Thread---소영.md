## Thread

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

### Thread 생성 예제

```java
new Thread(new Runnable() {
	@Override
	public void run() {
		// TODO Auto-generated method stub
		firstWork(getApplicationContext());
	}
}).start();
```


***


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

## Runnable

![image](https://user-images.githubusercontent.com/24906264/123498982-62f67e00-d66e-11eb-9801-2f831fff57d6.png)
