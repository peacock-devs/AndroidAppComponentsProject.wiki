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