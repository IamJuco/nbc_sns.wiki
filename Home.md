# 7조 ( null 만난건 7 럭키야 )

## 코딩 컨벤션
### 기본사항
Kotlin 공식 문서의 convention을 지키는 것을 목표로 한다. <br/>
https://kotlinlang.org/docs/coding-conventions.html

아래에 나열된 것들은 반드시 지키도록 의식적으로 코드를 작성한다.

### 클래스 내 선언 순서
1. Property 선언
2. init block
3. 부생성자
4. 함수 선언
5. Companion object

### 함수 선언
함수를 알파벳이나, visibility(public, private, override 등)에 따라 정려하지 않고, 관련된 함수들이 가까이 있도록 선언한다.

### Property 이름
상수 역할을 하는 변수는 screaming snake case를 적용한다. <br/>
`const val MAX_COUNT = 8` <br/>
`val USER_NAME_FIELD = "UserName"`

## Git Flow
1. matser: 개발이 완료되고, 검증이 완료된 branch
2. develop: 개발된 내용을 합치는 branch
3. feature: 세부적인 개발을 진행하는 branch
4. hotfix: master branch에서 발견한 버그를 수정하기 위한 branch