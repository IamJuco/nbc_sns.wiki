## Interface를 이용해서 Image 확대하기

저희가 계획한 앱은 인스타그램을 어느정도 따라해보는것이 목표였습니다.

그러나 사용자 프로필을 클릭하면 사용자 이미지가 확대하는 곳에서 문제가 발생하였습니다. 제가 **원하던것은 프로필과 게시글의 이미지를 클릭하면 화면위에 이미지가 나타나**야 하지만 **RecyclerView Item 안에서만 이미지가 확대** 되는것이였습니다.

![Readme2](https://github.com/juseonghyun/nbc_sns/assets/43128821/3daa35a4-3fd5-4b87-915b-38a8c18f523a)

( 빨간색 박스 부분을 클릭했을때 확대가 되야함 )

이 문제를 해결하기위해 해당 **RecyclerView의 Adapter에서 ViewHolder가 했던 작업을 MainActivity**에서 해야 했습니다.

그 때 해답을 찾은것이 **Interface**였습니다.

![2](https://github.com/juseonghyun/nbc_sns/assets/43128821/51e69b7f-96f1-4765-ac81-d8a96cb58526)

우선 Interface를 만들고 fun click을 만들어 주었습니다.

![1](https://github.com/juseonghyun/nbc_sns/assets/43128821/7cdb4ae1-d2d1-4764-ac5a-6a87ac2d20b8)

MainActivity에 Interface를 상속 해줍니다.

![3](https://github.com/juseonghyun/nbc_sns/assets/43128821/9443c1ee-ab61-413a-9db0-43572898e7d4)

RecyclerView Adapter의 클릭 이벤트에서 click에 유저의 ImgageUri 데이터와 thumnail 데이터를 넣어줬습니다.

![4](https://github.com/juseonghyun/nbc_sns/assets/43128821/f3778475-8939-497b-b691-b63aae403a3c)
![5](https://github.com/juseonghyun/nbc_sns/assets/43128821/af47564a-f0a5-49dd-a411-070612a3b533)

그 후 click을 오버라이딩 해주고 각 데이터에 맞는 이미지들을 Gone처리 해주었습니다. 
또 여기서 하나 알았던것이 이미지를 visibility를 이용해 **INVISIBLE 처리를 해버리면** 이미지는 안보이지만 **전체영역을 차지해서 더이상 터치가 먹히지 않아** GONE으로 처리해주었습니다.

![Readme1](https://github.com/juseonghyun/nbc_sns/assets/43128821/98f956aa-f4f5-4dae-83e0-19dc4ac252b3)

( 정상 작동 하는 모습 )
