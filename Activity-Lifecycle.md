# Activity Lifecycle
## 액티비티 기본 생명주기 설명 ##   
### onCreate -> onStart -> onResume -> onPause -> onStop -> onDestroy  

<br/><br/>

<img align="center" src="https://user-images.githubusercontent.com/44129630/107113522-cdb34280-68a2-11eb-95da-769284839015.png">  

<br/><br/> 


### onCreate  
* 액티비티 생성 메소드
* setContentView(int)를 호출하여 Activity와 Activity UI가 inflate함  
* onCreate에서 finish() 메서드 호출 시 바로 onDistroy() 호출됨(즉, onStart, onResume, onPause, onStop 생략됨)  

<br/>

<img align="center" src="https://user-images.githubusercontent.com/44129630/107113745-30f1a480-68a4-11eb-864b-cb7007d84657.png">  

<br/><br/> 

### onStart  
* 사용자에게 화면이 보여지기 시작하는 단계  
* onStart에서 finish() 호출 시 바로 onStop() 호출 (즉, onResume, onPause 생략됨)    
* visual elements를 그리거나 애니메이션을 시작하기 좋음  

<br/><br/> 

### onResume  
* 사용자와 상호작용 가능(버튼 클릭 등등)  
* 액티비티 스택 최상단에 위치함
* android10(Q) 이상부터는 Resume 상태의 액티비티를 여러개 가질 수 있고,  
onTopResumedActivityChanged(boolean) 호출하여 최상단 resumedActivity의 여부를 알수있음  
<br/>
<br/>
화면 1개   
<br/>
　현앱 액티비티 전면  
<br/>
<img align="center" src="https://user-images.githubusercontent.com/44129630/107113790-8f1e8780-68a4-11eb-967d-d29d5b65e0cf.png">  
<br/>
<br/>
　홈버튼 클릭으로 현앱 액티비티 내림  
<br/>  
<img align="center" src="https://user-images.githubusercontent.com/44129630/107113822-cc831500-68a4-11eb-8b9b-137a77f10f14.png">  

<br/><br/>

화면 동시 2개(분할 화면)  
<br/>
　현앱 전면  
<img align="center" src="https://user-images.githubusercontent.com/44129630/107113914-5df28700-68a5-11eb-9932-c007a3e26fb0.png">  
<br/>
　다른앱으로 포커스 전환  
<br/>
<img align="center" src="https://user-images.githubusercontent.com/44129630/107113925-7498de00-68a5-11eb-9d62-f7b5f30e994a.png">  

<br/><br/>

### onPause  
* 유저와 더이상 상호 작용 불가(일부 화면만 가려져있는상태)  
* 허니콤 이후부터는 현 메서드에서는 App Process Kill 불가능(UI 상태저장 및 영속성이 필요한 데이터는 현 메서드에서 저장해야함)  
>Note the "Killable" column in the above table -- for those methods that are marked as being killable, after that method returns the process hosting the activity may be killed by the system at any time without another line of its code being executed. Because of this, you should use the onPause() method to write any persistent data (such as user edits) to storage. In addition, the method onSaveInstanceState(android.os.Bundle) is called before placing the activity in such a background state, allowing you to save away any dynamic instance state in your activity into the given Bundle, to be later received in onCreate(Bundle) if the activity needs to be re-created. See the Process Lifecycle section for more information on how the lifecycle of a process is tied to the activities it is hosting. Note that it is important to save persistent data in onPause() instead of onSaveInstanceState(Bundle) because the latter is not part of the lifecycle callbacks, so will not be called in every situation as described in its documentation.

<br/><br/>

### onStop  
더이상 화면이 유저에게 보이지 않는 상태  

<br/><br/>
### onDestroy  
액티비티 종료  

<br/>

***

<br/> 

### 액티비티 화면이동 생명주기  
**시나리오 : Activity1 -(Move)-> Activity2 -(Back)-> Activity1**   
onCreate(Activity1) -> onStart(Activity1) -> onResume(Activity1) -> onPause(Activity1) -> **onCreate(Activity2)** -> **onStart(Activity2)** -> **onResume(Activity2)** -> onStop(Activity1) -> **onPause(Activity2)** -> onRestart(Activity1) -> onStart(Activity1) -> onResume(Activity1) -> **onStop(Activity2)** -> **onDestroy(Activity2)**

<img width="688" alt="activity" src="https://user-images.githubusercontent.com/44129630/109371784-d4553880-78e9-11eb-9ea0-3a723a813c53.png">

<br/>
<br/> 

### 액티비티 회전 생명주기  
**시나리오 : 가로 상태인 액티비티 세로로 회전**  
onCreate(가로 상태인 액티비티 생성) -> onStart -> onResume -> onPause -> onStop -> onDestroy --세로 상태인 새로운 액티비티 생성(기존에 생성되었던 액티비티와 해시코드 값 다름)--> onCreate -> onStart -> onResume(전면)

<br/>
<br/>

### 액티비티 이동에 따른 회전 생명주기  
**시나리오 : Activity2 --(Back)--> Activity1**   
**가로 상태인 Activity2 세로로 회전**  ->  onPause(Activity2)  ->  onStop(Activity2)  ->  onDestroy(Activity2) --**세로 상태인 Activity2 생성**--> onCreate(Activity2)  ->  onStart(Activity2)  ->  onResume(Activity2)
--(Back)--> onPause(Activity2)  ->  onDestroy(Activity1)  ->  onCreate(Activity1)  ->  onStart(Activity1)  ->  onResume(Activity1)  -> onStop(Activity2)  ->  onDestroy(Activity2)

<img width="682" alt="rotate" src="https://user-images.githubusercontent.com/44129630/109372343-5cd4d880-78ec-11eb-801e-8a74c8ce9596.png">




***
### Reference  
https://developer.android.com/guide/components/activities/activity-lifecycle?hl=en  
https://developer.android.com/reference/android/app/Activity#onCreate(android.os.Bundle  
