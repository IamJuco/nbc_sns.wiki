# ### ## # ## ### ## # **코딩의 시작점이 되는 변수 선언의 중요성**


< isEnglish 변수 >

1) 최종 버전에는 뺘졌지만 처음에 한영 전환 버튼을 구현하면서 isEnglish 변수를 사용하였다.

2) false 선언을 함으로써 초기 세팅을 영어가 아닌 것으로 하게 하는 것인데 처음에 람다 블록 내부에 선언하였다. 그래서 isEnglish는 항상 true가 되는 문제가 있었다.

class LogInActivity : AppCompatActivity() {

    private lateinit var binding: ActivityLogInBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityLogInBinding.inflate(layoutInflater)
        setContentView(binding.root)

        binding.btnEng.setOnClickListener {

            var isEnglish = false
            isEnglish = !isEnglish

            val toastMessage = if (isEnglish) "Switched to English" else "한국어로 변경되었습니다"
            Toast.makeText(this, toastMessage, Toast.LENGTH_SHORT).show()

3) 그러나 pull request 과정에서 동료 팀원의 코드 리뷰를 통해 block scope of a variable에 대하여 관련 학습을 하였다. 람다 함수 외부의 변수는 closure라고 하는데 외부 범위에 있는 변수를 캡처하여 해당 변수에 접근할 수 있도록 해주어 함수 내부에서 외부 변수의 값을 읽거나 변경할 수 있다.

4) 변수 선언의 중요성을느꼈고 다음과 같이 작성함으로써 문제를 해결하였다.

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



< string 파일 관리 >

1) 한국어->영어 string.xml과 영어->한국어 string.xml을 각각 만들고 다음과 같이 불러왔다.

    val putEmail = if (isEnglish) R.string.put_email else R.string.put_email1

    val putPassword = if (isEnglish) R.string.put_password else R.string.put_password1

2) Translations editor를 사용하면서 하나의 key에 default value와 변환할 언어 value를 입력함으로써 더 효율적으로 관리할 수 있었다. 

    val putEmail = if (isEnglish) R.string.put_email

    val putPassword = if (isEnglish) R.string.put_password

![image](https://github.com/juseonghyun/nbc_sns/assets/134063143/231c01a5-1cd0-4a46-a808-cf005d0304f9)
