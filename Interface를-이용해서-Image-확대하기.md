저희가 계획한 앱은 인스타그램을 어느정도 따라해보는것이 목표였습니다.

그러나 사용자 프로필을 클릭하면 사용자 이미지가 확대하는 곳에서 문제가 발생하였습니다.
제가 원하던것은 프로필과 게시글의 이미지를 클릭하면 화면위에 이미지가 나타나야 하지만 RecyclerView Item 안에서만 이미지가 확대 되는것이였습니다.
![Readme2](https://github.com/juseonghyun/nbc_sns/assets/43128821/77924d42-9a32-4b53-b6a6-7d90df4329ee)
( 빨간색 박스 부분을 클릭 했을때 확대가 되야함 )


이 문제를 해결하기위해 해당 RecyclerView의 Adapter에서 ViewHolder가 했던 작업을 MainActivity에서 해야 했습니다.

그 때 해답을 찾은것이 Interface였습니다.
![2](https://github.com/juseonghyun/nbc_sns/assets/43128821/dfb9ced3-bd72-4baf-a351-90f61bad7372)
우선 Interface를 만들고 click을 만들어주었습니다.

![1](https://github.com/juseonghyun/nbc_sns/assets/43128821/aa30a990-abcc-4ca8-aba7-f16641a68ebf)
MainActivity에 Interface를 상속 해줍니다.


![3](https://github.com/juseonghyun/nbc_sns/assets/43128821/ac3b4902-4bb7-48c6-98d2-1d434f08c44e)
RecyclerView Adapter에서 클릭 이벤트에서 click에 유저의 ImageUri 데이터와 thumnail 데이터를 넣어줬습니다.

![4](https://github.com/juseonghyun/nbc_sns/assets/43128821/c682abd5-a478-4bb3-afe3-a3d1c5440a4d)
![5](https://github.com/juseonghyun/nbc_sns/assets/43128821/b463a53a-4577-4bb2-9168-c785e362f9ef)
그 후 click을 오버라이딩해주고 각 데이터에맞는 이미지들을 Gone처리 해주었습니다.
또 여기서 하나 알았던것이 이미지를 visibility를 이용해 INVISIBLE 처리를 해버리면 이미지는 안보이지만 전체영역을 차지해서 더이상 터치가 먹히지 않아 GONE으로 처리해주었습니다.

![Readme1](https://github.com/juseonghyun/nbc_sns/assets/43128821/23c67584-4db1-4c1a-8a9f-c95c312e03ad)
( 정상 작동 하는 모습 )





