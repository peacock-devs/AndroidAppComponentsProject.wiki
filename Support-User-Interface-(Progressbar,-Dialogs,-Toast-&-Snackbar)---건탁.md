![base Dialog](https://user-images.githubusercontent.com/44129630/118281308-0731c480-b508-11eb-901e-5be5d10876cd.png)  
Dialog는 dialogs의 기본클래스지만 **Dialog를 직접 인스턴스화하지 않아야함**  
**다음 아래 subclass를 사용해야함**  
- [AlertDialog](https://developer.android.com/reference/android/app/AlertDialog) - 타이틀, 3개 버튼, 선택가능한 리스트, 커스텀 레이아웃이 가능한 다이얼로그  
- [DatePickerDialog](https://developer.android.com/reference/android/app/DatePickerDialog) - 날짜를 선택가능한 다이얼로그  
- [TimePickerDialog](https://developer.android.com/reference/android/app/TimePickerDialog) - 시간 선택이 가능한 다이얼로그  

* [ProgressDialg](https://developer.android.com/reference/android/app/ProgressDialog)는 유저와의 인터렉션을 막는 이유로 **deprecated** 되었음  
대신 [ProgressBar](https://developer.android.com/reference/android/widget/ProgressBar)사용을 추천  


다이얼로그 컨테이너로서 [DialogFragment](https://developer.android.com/reference/androidx/fragment/app/DialogFragment)를 사용  
DialogFragment는 Dialog개체에 대한 메서드를 호출하는 하지 않고 Dialog 만들고 모양을 관리하는데 필요한 컨트롤를 제공함  
DialogFragment을 사용하면 사용자가 뒤로 단추를 누르거나 화면을 회전 할 때와 같은 생명주기 이벤트를 올바르게 처리 가능  

DialogFragment 

- AlertDialg 생성하기  
<img width="1069" alt="다이얼로그 생성" src="https://user-images.githubusercontent.com/44129630/118343203-7c31e800-b562-11eb-967f-bf621c248b4f.png">    
</br>
- 커스텀 다이얼로그 생성하기   
<img width="1106" alt="커스텀 다이얼로그 생성" src="https://user-images.githubusercontent.com/44129630/118343397-bfd92180-b563-11eb-8255-b9055cad2d3b.png">  

Dialog에서 Host로 인터페이스를 정의 하여 이벤트 전달   
**Dialog에서 인터페이스 정의**  
<img width="795" alt="다이얼로그 인터페이스" src="https://user-images.githubusercontent.com/44129630/118343554-bdc39280-b564-11eb-8781-8c7443147a71.png">  

**Host에서 인터페이스 구현**   
<img width="796" alt="host에서 인터페이스 구현" src="https://user-images.githubusercontent.com/44129630/118343587-e5b2f600-b564-11eb-8a54-c4c9326fc4b4.png">  






***

![SnackBar 클래스](https://user-images.githubusercontent.com/44129630/118264337-84523f00-b4f2-11eb-84a6-952ceee1c700.png)  
![SnackBar 클래스구조](https://user-images.githubusercontent.com/44129630/118264695-08a4c200-b4f3-11eb-895b-7106ada69eba.png)

- BaseTransientBottomBar - 앱 화면의 아래 엣지에 일시적으로 나오는 Bar의 기본 클래스  
- BaseTransientBottomBar.BaseCallback  
- BaseTransientBottomBar.Behavior - BaseTransientBottomBar의 행동  
- Snackbar
- Snackbar.Callback

### CoordinatorLayout 사용  
Snackbar는 뷰에 View 클래스에 파생된 객체에 붙어 있는경우 기본기능을 제공함  
Snackbar가 CoordinatorLayout에 attached된 상태라면 추가적인 특성을 갖게됨  
- 스와이프로 Snackbar 닫기  
- 레이아웃은 Snackbar가 나올 때 다른 UI 요소를 이동시킴(스낵바가 나올 때 floatting 버튼이 스낵바 나오는 자리를 비켜주면서 올라감)  

CoordinatorLayout클래스는 FrameLayout 기능의 상위 집합을 제공함  
앱에서 이미 FrameLayout을 사용하는 경우 CoordinatorLayout으로 교체하여 Snackbar기능을 전체적으로 사용 가능  

**다음과 같이 CoordinatorLayout 하위에 원하는 Layout 배치**    
![CoordinatorLayout Root에 위치](https://user-images.githubusercontent.com/44129630/118270115-80c2b600-b4fa-11eb-9758-69208668bddc.png)


### SnackBar에 액션 추가하기  
SnackBar에 메시지 버튼 추가 가능  
- SnackBar 리스너 정의  
![스낵바 리스너 정의](https://user-images.githubusercontent.com/44129630/118279809-845c3a00-b506-11eb-87ce-d98554252f71.png)  

- SnackBar 리스너 설정  
![스낵바 리스너 설정](https://user-images.githubusercontent.com/44129630/118279938-a8b81680-b506-11eb-823b-eb3e4d5b5db8.png)  


***
https://developer.android.com/reference/android/app/AlertDialog
https://developer.android.com/reference/android/app/Dialog  
https://developer.android.com/guide/topics/ui/dialogs
https://developer.android.com/reference/androidx/fragment/app/DialogFragment
https://developer.android.com/training/snackbar/action
https://developer.android.com/reference/android/widget/Toast  
https://developer.android.com/training/snackbar  
https://developer.android.com/reference/com/google/android/material/snackbar/Snackbar  