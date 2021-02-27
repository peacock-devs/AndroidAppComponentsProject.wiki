# 브로드캐스트란?
* 단어 그대로 방송을 하는것
* 안드로이드 시스템 or 안드로이드 앱에서 브로드 캐스트 메시지를 보낼 수 있음
* 브로드 캐스트에 응답하고, 백그라운드에서 작업 실행 기회 남용하면 안됨
* 예 ) 방송국에서는 불특정 다수에게 여러가지의 방송을 함. 이 중 사람에 따라 특정 방송만 수신함. 이때 이 수신하는 사람을, "브로드캐스트 리시버"
* 예 ) sms 문자메시지를 수신했다면 메시지 기본 앱을 통해 알림이 올것이다. 만약 이 기본 앱을 제외한 다른 앱에게 sms 알림 메시지를 알려줄 필요가 있다면, 이 때 "브로드캐스트 리시버"를 사용
* 시스템에서 보내는 브로드 캐스트(ex - 비행기 모드 실행시, 충전시 등등)
* 구독중인 모든 앱에 전송
* 인텐트 필터 사용 등 으로 브로드캐스트 메시지 필터 가능

> 모든 broadcast 의 종류는 Android SDK 내 BROADCAST_ACTIONS.TXT 파일에 적혀있음 !!
/Users/lilychoi/Library/Android/sdk/platforms/android-29/data/BROADCAST_ACTIONS.TXT

안드로이드 앱은 안드로이드 시스템이나 다른 앱에게 broadcast 메시지를 보내거나 받을 수 있다. 

시스템은 폰이 시작되거나, 충전이 시작되는 등 다양한 이벤트를 broadcast로 알린다. 앱은 커스텀 브로드캐스트를 보낼 수 도 있다. 다운로드가 끝났음을 다른 앱에게 알린다던가..

앱으로 특정 브로드캐스트를 구독하면 그때부터 자동으로 브로드캐스트를 받는다.

보통 브로드캐스트는 앱간의 메시징 시스템으로 쓰인다. 그러나 백 그라운드에서 브로드캐스트를 응답하는 작업을 남용하면 시스템 성능이 저하 될 수 있다

→ 브로드캐스트가 오면 백그라운드에 앱을 불필요하게 자꾸 깨울 수 있다.

→ 대신 잡 스케쥴러 쓸 수 있음

# Examples
* 단말기의 상태 변화나 다른 앱이 송신하는 방송들을 들을 수 있음. 예) 배터리가 15프로 이하이면 자동으로 절전모드로 변환할 수 있음.
* 부팅이 끝났을 때 / 카메라 버튼이 눌렸을 떄 / 설정 수정 시 / 화면 on,off / 비행기 모드 / 배터리 상태변화 / 앱 설치,제거 / 충전 관련 / 재부팅,종료 / 매분마다 수신 / sms 수신 등등

## Changes to system broadcasts

targetSDK 에 따라서 시스템 브로드캐스트의 동작 방식이 다를 수 있다.  
특히, Android 8.0 이상(api 26)부터는 manifest파일에 receiver를 등록할 수 없다.
> If your app targets API level 26 or higher, you cannot use the manifest to declare a receiver for implicit broadcasts (broadcasts that do not target your app specifically), except for a few implicit broadcasts that are exempted from that restriction. In most cases, you can use scheduled jobs instead.

_앱내에서 사용가능한 LocalBroadcastManager가 있었으나 deplecated 되고 옵저버 패턴을 구현한 LiveData나 reactive streams를 써야한다._

# 사용법
브로드캐스트 리시버를 통한 브로드캐스트 수신

1. 매니페스트 선언
2. context 등록 리시버 선언

## Manifest-declared receivers
브로드캐스트가 전송 될때, 앱이 실행중이 아니면 앱을 실행함

**API 26 이상인경우 암시적 브로 드캐스트 리시버 선언 불가능(예외인 경우도 있음 → [링크](https://developer.android.com/guide/components/broadcast-exceptions))

시스템 패키지 관리자가 앱이 설치될 때, 리시버를 등록 → 등록된 리시버는 앱의 진입점이됨

⇒앱이 실행되지 않는 경우에 시스템이 앱을 시작하고, 브로드 캐스트 메시지를 전달할 수 있음

## Context-registered receivers

registered context가 유효한 브로드 캐스트를 수신

(activity 컨텍스트 내에서 등록하면 activity 없어지기 전까지는 브로드 캐스트를 수신, Application 컨텍스트에 등록하면 앱이 실행되는 동안 브로드 캐스트 실행)

일반적으로는 

onCreate에서 등록 → onDestroy에서 해제

여러번 등록하는경우 생명주기에 맞게 해제 해주어야함(onResume 해제)

onPause에서는 일시중지시 브로드캐스트 수신하지 않으려고 하는경우 오버헤드 감소 효과

onSaveInstanceState(Bundle)에서는 등록해제를 하지마라!

** 엑티비티 뒤로가기 실행시 현 엑티비티에서 onSaveInstanceState 함수가 호출되지 않는다

## Effects on Process state

프로세스가 리시버를 실행 할 때(onReceive() 메서드 코드 실행중) 포그라운드 프로세스로 간주함

→ 메모리 부족이 심한경우를 제외하고는 프로세스를 계속 실행함

onReceive() 코드 실행이 완료되면  더이상 BroadcastReceiver는 더 이상 활성화되지 않음

프로세스가 메니페스트 선언 리시버만 호스팅 하고 있고, 최근 사용한적 없는경우

시스템은 해당 프로스세를 우선순위가 낮은 프로세스로 간주하고 이를 종료 할 수 있음 ⇒ 더 중요한 프로세스에 리소스를 할당하기 위해서

***

브로드캐스트 메시지를 받는 브로드캐스트 리시버 코드가 실행 될때, 실행되는 프로세스는 **포그라운드 프로세스**

프로세스 우선순위

<img width="1194" alt="_2021-01-09__11 17 28" src="https://user-images.githubusercontent.com/39053068/109371927-76752080-78ea-11eb-9f2a-fac14e9124e4.png">

무슨말이지????  =⇒ 이해한 바로는 onReceive()코드가 실행되는 중에는 포그라운드 프로세스로 실행이되어 우선순위가 높지만 종료가되면 우선순위가 낮아져서 언제든지 종료될 가능성이 있다. 그러므로 완료되는데까지 긴 시간이 걸리는 작업은 goAsync()를 사용하거나, JobService를 사용하여 JobScheduler를 등록해야한다!!!!!!!!

---

---

---

**브로드 캐스트 리시버에 장기 실행 백그라운드 스레드를 시작해서는 안됨! ⇒ 프로세스가 강제 종료 될 수 있으므로**

onReceive() 시스템은 메모리를 회수하기위해 언제든지 프로세스를 종료 할 수 있고, 프로세스에 실행중인 스레드도 종료됨 ⇒ 이를 방지하기 위해 **goAsync()  JobService 사용하여 JobScheuler를 등록해야함**

#브로드 캐스트를 보내는 방법
### 1. sendOrderedBroadcast(Intent, String)

한번에 한 리시버에게 브로드 캐스트를 전송, 리시버는 받은 데이터를 처리한 결과값을 다음 리스버에게 전파 or 중단 가능
> 메서드는 한 번에 하나의 수신자에 브로드캐스트를 전송합니다. 각 수신자는 차례로 실행되기 때문에 결과를 다음 수신자로 전파하거나 브로드캐스트를 완전히 중단하여 브로드캐스트가 다른 수신자로 전달되지 않도록 할 수 있습니다. 수신자가 실행되는 순서는 일치하는 인텐트-필터의 android:priority 속성으로 제어할 수 있습니다. 우선순위가 동일한 수신자는 임의의 순서로 실행됩니다.
### 2. sendBroadcast(Intent)

모든 리시버에게 브로드 캐스트 전송, 리시버는 받은 데이터를 전파하거나 방송 중단 불가능
> 메서드는 정의되지 않은 순서로 모든 수신자에 브로드캐스트를 전송합니다. 이를 일반 브로드캐스트라고 합니다. 일반 브로드캐스트는 상당히 효율적이지만 수신자가 다른 수신자의 결과를 읽거나 브로드캐스트로부터 수신한 데이터를 전파하거나 브로드캐스트를 중단할 수 없음을 의미합니다.


### 3. LocalBroadcastManager.sendBroadcast

보낸이와 동일한 앱에 있는 리시버에게만 브로드캐스트 전송

앱간 브로드캐스트를 보낼 필요 없는 경우 사용 ⇒ 프로세스 간 통신이 필요하지 않음

# 프로세스 상태에 미치는 영향

**`[BroadcastReceiver](https://developer.android.com/reference/android/content/BroadcastReceiver)`**의 상태(실행 중인지 아닌지 여부)는 포함된 프로세스의 상태에 영향을 주며, 결과적으로 시스템에 의해 종료될 가능성에 영향을 줄 수 있습니다. 예를 들어 프로세스가 수신자를 실행할 때(즉, 현재 **`[onReceive()](https://developer.android.com/reference/android/content/BroadcastReceiver#onReceive(android.content.Context,%20android.content.Intent))`** 메서드의 코드를 실행 중일 때) 이는 포그라운드 프로세스로 간주됩니다. 메모리 부족이 심한 상황을 제외하고 시스템은 프로세스를 계속 실행합니다.

하지만 코드가 **`onReceive()`**에서 반환되면 BroadcastReceiver는 더 이상 활성 상태가 아닙니다. 수신자의 호스트 프로세스는 프로세스 내에서 실행 중인 다른 앱 구성요소만큼만 중요합니다. 이 프로세스가 manifest에 선언된 수신자만 호스팅한다면(사용자가 최근에 상호작용한 적이 없거나 상호작용하지 않은 앱의 일반적인 사례) **`onReceive()`**에서 반환 시 시스템은 이 프로세스를 우선순위가 낮은 프로세스로 간주하여 더 중요한 다른 프로세스에서 리소스를 사용할 수 있도록 이 프로세스를 종료할 수 있습니다.

이러한 이유로 broadcast receiver에서 장기 실행 백그라운드 스레드를 시작해서는 안 됩니다. **`onReceive()`** 이후 시스템은 언제든지 프로세스를 종료하여 메모리를 회수할 수 있으며 이 과정에서 프로세스에서 생성되어 실행 중인 스레드를 종료할 수 있습니다. 이 문제를 방지하려면 **`[goAsync()](https://developer.android.com/reference/android/content/BroadcastReceiver#goAsync())`**를 호출하거나(백그라운드 스레드의 브로드캐스트를 처리하는 데 시간이 좀 더 필요한 상황에서) **`[JobScheduler](https://developer.android.com/reference/android/app/job/JobScheduler)`**를 사용하여 수신자의 **`[JobService](https://developer.android.com/reference/android/app/job/JobService)`**를 예약해야 합니다. 그러면 시스템은 프로세스가 계속 활성 작업을 실행하고 있음을 알게 됩니다. 자세한 내용은 [프로세스 및 애플리케이션 수명 주기](https://developer.android.com/guide/topics/processes/process-lifecycle)를 참조하세요.

다음 스니펫은 **`[goAsync()](https://developer.android.com/reference/android/content/BroadcastReceiver#goAsync())`**를 사용하여 **`onReceive()`**가 완료된 후 끝내는 데 시간이 더 필요하다는 플래그를 지정하는 **`[BroadcastReceiver](https://developer.android.com/reference/android/content/BroadcastReceiver)`**를 보여줍니다. 이는 **`onReceive()`**에서 완료하려는 작업이 오래 걸리므로 UI 스레드가 프레임(>16ms)을 놓칠 정도여서 이 작업이 백그라운드 스레드에 더 적합할 때 특히 유용합니다.

## 권한으로 브로드캐스트 제한
권한을 통해 특정 권한을 보유한 앱 세트로 브로드캐스트를 제한할 수 있습니다. 브로드캐스트의 발신자 또는 수신자에 제한사항을 적용할 수 있습니다.

# 보안 고려사항 및 권장사항
- 여러 앱이 자체 manifest에서 동일한 브로드캐스트를 수신하도록 등록하면 시스템에서 많은 앱을 실행하게 되며 결국 기기 성능과 사용자 환경 모두에 상당한 영향을 줄 수 있습니다. 이런 상황을 방지하려면 manifest 선언보다 컨텍스트 등록을 사용하는 것이 좋습니다. Android 시스템 자체가 컨텍스트에 등록된 수신자의 사용을 적용하는 상황도 있습니다. 예를 들어 **`[CONNECTIVITY_ACTION](https://developer.android.com/reference/android/net/ConnectivityManager#CONNECTIVITY_ACTION)`** 브로드캐스트는 컨텍스트에 등록된 수신자에만 전달됩니다.
- 암시적 인텐트를 사용하여 민감한 정보를 브로드캐스트하지 않아야 합니다. 브로드캐스트를 수신하도록 등록한 앱에서 정보를 읽을 수 있기 때문입니다. 브로드캐스트를 수신할 수 있는 대상을 제어할 수 있는 방법은 다음과 같이 세 가지가 있습니다.
    - 브로드캐스트를 전송할 때 권한을 지정할 수 있습니다.
    - Android 4.0 이상에서는 브로드캐스트를 전송할 때 **`[setPackage(String)](https://developer.android.com/reference/android/content/Intent#setPackage(java.lang.String))`**를 사용하여 [패키지](https://developer.android.com/guide/topics/manifest/manifest-element#package)를 지정할 수 있습니다. 시스템은 패키지와 일치하는 앱 세트로 브로드캐스트를 제한합니다.
    - **`[LocalBroadcastManager](https://developer.android.com/reference/androidx/localbroadcastmanager/content/LocalBroadcastManager)`**를 사용하여 로컬 브로드캐스트를 전송할 수 있습니다.
- 수신자를 등록하면 임의의 앱이 잠재적 악성 브로드캐스트를 앱의 수신자에 전송할 수 있습니다. 앱이 수신하는 브로드캐스트를 제한하는 방법은 다음과 같이 세 가지가 있습니다.
    - broadcast receiver를 등록할 때 권한을 지정할 수 있습니다.
    - manifest에 선언된 수신자라면 manifest에서 [android:exported](https://developer.android.com/guide/topics/manifest/receiver-element#exported) 속성을 'false'로 설정할 수 있습니다. 그러면 수신자는 앱 외부 소스의 브로드캐스트를 수신하지 않습니다.
    - **`[LocalBroadcastManager](https://developer.android.com/reference/androidx/localbroadcastmanager/content/LocalBroadcastManager)`**를 사용하여 수신을 로컬 브로드캐스트만으로 제한할 수 있습니다.
- 브로드캐스트 작업의 네임스페이스는 전역입니다. 작업 이름 및 기타 문자열이 고유한 네임스페이스에 작성되었는지 확인해야 합니다. 작성되지 않았으면 의도하지 않게 다른 앱과 충돌할 수 있습니다.
- 수신자의 **`[onReceive(Context, Intent)](https://developer.android.com/reference/android/content/BroadcastReceiver#onReceive(android.content.Context,%20android.content.Intent))`** 메서드는 기본 스레드에서 실행되므로 이 메서드의 실행 및 반환은 신속해야 합니다. 장기 실행 작업을 할 필요가 있다면 스레드 생성 또는 백그라운드 서비스 시작에 주의해야 합니다. **`onReceive()`** 반환 후 시스템이 프로세스 전체를 종료할 수 있기 때문입니다. 자세한 내용은 [프로세스 상태에 미치는 영향](https://developer.android.com/guide/components/broadcasts#effects-on-process-state)을 참조하세요. 장기 실행 작업을 하려면 다음 방법을 사용하는 것이 좋습니다.
    - 수신자의 **`onReceive()`** 메서드에서 **`[goAsync()](https://developer.android.com/reference/android/content/BroadcastReceiver#goAsync())`**를 호출하고 **`[BroadcastReceiver.PendingResult](https://developer.android.com/reference/android/content/BroadcastReceiver.PendingResult)`**를 백그라운드 스레드에 전달합니다. 이렇게 하면 **`onReceive()`**의 반환 후 브로드캐스트가 활성 상태로 유지됩니다. 그러나 이 방법을 사용하더라도 시스템은 브로드캐스트가 매우 빠르게(10초 미만에) 완료될 것으로 예상합니다. 따라서 작업을 또 다른 스레드로 이동하여 기본 스레드에 문제가 발생하지 않도록 할 수 있습니다.
    - **`[JobScheduler](https://developer.android.com/reference/android/app/job/JobScheduler)`**를 사용하여 작업을 예약합니다. 자세한 내용은 [지능형 작업 예약](https://developer.android.com/topic/performance/scheduling.html)을 참조하세요.
- 특히 둘 이상의 수신자가 있다면 사용자 환경에 충돌이 발생하기 때문에 broadcast receiver에서 활동을 시작하지 않아야 합니다. 대신 [알림](https://developer.android.com/guide/topics/ui/notifiers/notifications) 표시를 고려해야 합니다.

# 암시적 브로드캐스트 예외
Android 8.0(API 레벨 26) [백그라운드 실행 제한](https://developer.android.com/about/versions/oreo/background#broadcasts)의 일환으로 API 레벨 26 이상을 타겟팅하는 앱은 암시적 브로드캐스트의 broadcast receiver를 manifest에 더 이상 등록할 수 없습니다. 하지만 현재 몇몇 브로드캐스트는 이러한 제한에서 제외됩니다. 앱이 타겟팅하는 API 레벨과 관계없이 앱은 다음 브로드캐스트의 리스너를 계속 등록할 수 있습니다.

** 참고:** 이러한 암시적 브로드캐스트가 여전히 백그라운드에서 작동하더라도 리스너 등록을 피해야 합니다.

## 정적, 암시적, Implicit BroadcastReceiver

Receiver 를 고정해서 등록해 놓고 원하는 방송만 수신하는 receiver 다.

- 사용자가 직접 AndroidManifest.xml 파일에 receiver 를 등록하는 방식이다.
- 한번 등록하면 해제할 수 없다.
- 해당 앱이 설치될 때 자동으로 등록된다.

## 동적, 명시적, Explicit BroadcastReceiver
Receiver 를 원하는 시점에 등록(registerReceiver) 과 해제(unregisterReceiver) 하여 자유롭게 사용한다.

- 메니페스트에 등록하지않고 소스상에 등록을 한다.
- 자신이 등록한 component 의 생명 주기가 끝나면 사라진다.

(Context 가 요효할 동안 동작한다.)