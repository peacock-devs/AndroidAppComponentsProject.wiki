# Activity Lifecycle
## 엑티비티 기본 생명주기  
**onCreate -> onStart -> onResume -> onPause -> onStop -> onDestroy**  

<img align="center" src="https://user-images.githubusercontent.com/44129630/107113522-cdb34280-68a2-11eb-95da-769284839015.png">  

**onCreate**  
* 액티비티 생성 메소드
* setContentView(int)를 호출하여 Activity와 Activity UI가 inflate함  
* onCreate에서 finish() 메서드 호출 시 바로 onDistroy() 호출됨(즉, onStart, onResume, onPause, onStop 생략됨)  

**onStart**  
* 사용자에게 화면이 보여지기 시작하는 단계  
* onStart에서 finish() 호출 시 바로 onStop() 호출 (즉, onResume, onPause 생략됨)    
* visual elements를 그리거나 애니메이션을 시작하기 좋음  

**onResume**  
* 사용자와 상호작용 가능(버튼 클릭 등등)  
* 액티비티 스택 최상단에 위치함
* android10(Q) 이상부터는 Resume 상태의 액티비티를 여러개 가질 수 있고,  
onTopResumedActivityChanged(boolean) 호출하여 최상단 resumedActivity의 여부를 알수있음  

**onPause**  
* 유저와 더이상 상호 작용 불가(일부 화면만 가려져있는상태)  
* 허니콤 이후부터는 현 메서드에서는 App Process Kill 불가능(UI 상태저장 및 영속성이 필요한 데이터는 현 메서드에서 저장해야함)  


**onStop**  
* 더이상 화면이 유저에게 보이지 않는 상태  

**onDestroy**  
* 액티비티 종료  



***
### Summary

### Reference  
https://developer.android.com/guide/components/activities/activity-lifecycle?hl=en  
https://developer.android.com/reference/android/app/Activity#onCreate(android.os.Bundle  
