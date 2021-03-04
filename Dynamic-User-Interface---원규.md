# Recycler View
안드로이드 5.0부터 생겼으며 여러개의 데이터를 스크롤 가능한 목록으로 보여준다.

## 쓰는 이유

기존 ListView는 어뎁터에서 아이템 View 안에 요소를 findViewById()를 써서 자주 호출했다. 그래서 성능이 좋지 않았다.
Recycler View는 ViewHolder 패턴을 쓴다. ViewHolder 클래스를 생성하여 아이템 View와 그 안에 View까지 한번의 관리한다.