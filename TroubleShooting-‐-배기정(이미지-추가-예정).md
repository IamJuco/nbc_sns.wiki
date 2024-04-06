< 데이터 클래스 활용 >

1) 이론으로만 알고 있었던 데이터 클래스를 실제 개발에 적용하며 더 배울 수 있었음.
2) 각 액티비티에 공통으로 적용되는 데이터를 관리하며 데이터를 주고 받는 로직이 매우 흥미로웠음.
3) 앱 개발의 핵심은 화면들 사이의 또는 앱과 서버와의 데이터 연동이라고 생각함.


< isEnglish 변수 >

1) 개발 최종 버전에는 뺘졌지만 한영 전환 버튼을 구현하면서 isEnglish 변수를 사용함.
2) false 선언을 함으로써 초기 세팅을 영어가 아닌 것으로 하게 하는 것인데 처음에 람다 블록 내부에 선언. 그래서 isEnglish는 항상 true가 되는 문제가 있었음.
3) 그러나 pull request 과정에서 동료 팀원의 코드 리뷰를 통해 block scope of a variable에 대하여 알게 되었고 관련 학습을 함.
4) 변수 선언에 대하여 더 공부할 필요를 느꼈고 다음과 같이 작성함으로써 문제 해결함.

class LogInActivity : AppCompatActivity() {
    private var isEnglish = false
    override fun onCreate(savedInstanceState: Bundle?) {