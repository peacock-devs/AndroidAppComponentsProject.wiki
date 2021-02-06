## Task
> A task is a collection of activities that users interact with when performing a certain job. The activities are arranged in a stack—the back stack)—in the order in which each activity is opened. For example, an email app might have one activity to show a list of new messages. When the user selects a message, a new activity opens to view that message. This new activity is added to the back stack. If the user presses the Back button, that new activity is finished and popped off the stack.

Task란 무엇인가? 간단히 설명하면, `Activity`들의 모음집이다.   
여러개의 `activity` 는 스택에 쌓여서 관리된다.

만약에 사용자가 메모장 앱을 아래와 같은 시나리오로 사용한다고 가정해보자.  
1. 메모장 앱을 실행하면 메모 리스트 화면이 보임  
2. 이 때 A 메모를 클릭하여, A 메모의 상세 페이지로 이동
3. 편집 아이콘을 눌러, A 메모의 편집 화면으로 이동.
4. 편집 화면에서 뒤로 가기 버튼을 클릭해 다시 상세 페이지로 이동
5. 상세 화면에서 뒤로 가기 버튼을 클릭해 메모 리스트 화면으로 이동
6. 메모 리스트 화면에서 뒤로 가기 버튼을 클릭 해 앱 종료.

위 6개의 과정 각각의 task(stack) 구조는 아래와 같다👇
![](https://user-images.githubusercontent.com/24906264/107113486-8fb61e80-68a2-11eb-8743-7b79fee6c644.png)

그렇다면, 여기서 질문🙋‍♀️ 모든 애플리케이션은 하나의 task에만 쌓이는 것일까?   
정답은 **No**. 
하나의 애플리케이션에서도 여러개의 task를 사용할 수 있다.
아래와 같이 Activity를 실행할 때 intent flag를 사용하면 해당 Activity는 새로운 task 스택에 쌓이게 된다.
```
startActivity(
    Intent(this, NewTaskActivity::class.java).apply {
        flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_MULTIPLE_TASK
    }
)
```  
<br/>
  

### MultiTask
백그라운드에 여러개의 task가 존재할 수 있다. 그러나, 사용자의 백그라운드에 실행중인 task가 여러개라면, 시스템이 메모리 확보를 위해 몇몇의 activity 들을 제거할 수 있다. 이 때 시스템은 아래의 프로세스 우선순위에 따라 프로세스를 kill 하게 된다.  
![](https://user-images.githubusercontent.com/24906264/107113747-37801c00-68a4-11eb-8ebf-e9b440765272.png) <br/><br/>


### 현재 실행중인 Task 목록 확인해보기
`adb`를 이용해 현재 기기의 실행중인 task 목록을 확인해볼 수 있다.  
`adb shell dumpsys activity | grep -i run` <br/><br/>

### Reference
* [https://developer.android.com/guide/components/activities/tasks-and-back-stack](https://developer.android.com/guide/components/activities/tasks-and-back-stack)
* https://medium.com/androiddevelopers/who-lives-and-who-dies-process-priorities-on-android-cb151f39044f
