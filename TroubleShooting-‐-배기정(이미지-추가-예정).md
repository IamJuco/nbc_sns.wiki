< isEnglish 변수 >

1) 개발 최종 버전에는 뺘졌지만 처음에 한영 전환 버튼을 구현하면서 isEnglish 변수를 사용함.

2) false 선언을 함으로써 초기 세팅을 영어가 아닌 것으로 하게 하는 것인데 처음에 람다 블록 내부에 선언함. 그래서 isEnglish는 항상 true가 되는 문제가 있었음.

class LogInActivity : AppCompatActivity() {

    private lateinit var binding: ActivityLogInBinding
    private var isEnglish = false

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityLogInBinding.inflate(layoutInflater)
        setContentView(binding.root)

        binding.btnEng.setOnClickListener {

            isEnglish = !isEnglish

            val toastMessage = if (isEnglish) "Switched to English" else "한국어로 변경되었습니다"
            Toast.makeText(this, toastMessage, Toast.LENGTH_SHORT).show()

3) 그러나 pull request 과정에서 동료 팀원의 코드 리뷰를 통해 block scope of a variable에 대하여 알게 되었고 관련 학습을 함.

4) 변수 선언에 대하여 더 공부할 필요를 느꼈고 다음과 같이 작성함으로써 문제 해결함.

class LogInActivity : AppCompatActivity() {

    private lateinit var binding: ActivityLogInBinding
    **private var isEnglish = false**

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityLogInBinding.inflate(layoutInflater)
        setContentView(binding.root)

        binding.btnEng.setOnClickListener {

            **isEnglish = !isEnglish**

            val toastMessage = if (isEnglish) "Switched to English" else "한국어로 변경되었습니다"
            Toast.makeText(this, toastMessage, Toast.LENGTH_SHORT).show()
