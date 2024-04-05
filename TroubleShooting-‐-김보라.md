기능 : 이미지 클릭 시 확대해서 보여주기<p>

이슈 : 클릭 시 위에 보여야 할 확대 이미지가 다른 View 밑에 내려가서 비정상적으로 보임<p>
<img src="https://github.com/juseonghyun/nbc_sns/assets/132502719/18c7c8be-15e0-4acb-8c2b-b184ff188c75" width="250" height="500">
<img src="https://github.com/juseonghyun/nbc_sns/assets/132502719/d713e3b0-a552-44a6-ade4-b3add00e2aa1" width="250" height="500">
<p>
<h3>정상 동작</h3><p>
<img src="https://github.com/juseonghyun/nbc_sns/assets/132502719/52003169-d208-4955-a3ad-0d92994eeb6a" width="250" height="500">
<img src="https://github.com/juseonghyun/nbc_sns/assets/132502719/3ef92d30-882a-481f-b233-23308154879c" width="250" height="500">
<p>
해결1 : 확대 이미지뷰를 코드 맨 아래에 삽입<p>
<p>
해결2 : 확대 이미지뷰에 android:translationZ="1dp" 삽입해서 뷰의 Z축에 값을 줘 맨 위에 보여줌<p>

```
<ImageView
    android:id="@+id/ivEnlargementThumbnail"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:scaleType="centerInside"
    **android:translationZ="1dp"**
    android:visibility="gone"
    android:background="@color/transparentBlack"
    app:layout_constraintStart_toStartOf="parent"
    app:layout_constraintBottom_toBottomOf="parent"
    app:layout_constraintEnd_toEndOf="parent"
    app:layout_constraintTop_toTopOf="parent"
    android:src="@drawable/new_jeans_thumbnail" />
```