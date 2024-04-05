## Photo picker를 통해 불러온 이미지 uri 권한 처리

현재 앱은 이미지를 uri로 관리하고 있고, 이미지를 표시해야 할 때 uri로 이미지를 불러옵니다.

프로필 화면에서 사용자의 프로필을 변경할 때, Photo Picker를 이용했습니다. <br/> Photo picker를 이용하면 읽기 권한 요청 없이도 사용자로부터 미디어 파일을 입력 받을 수 있습니다. 

[Photo Picker 공식 문서](https://developer.android.com/training/data-storage/shared/photopicker)

<img src="https://github.com/juseonghyun/nbc_sns/assets/48354989/36862c7b-083c-4f35-8c25-bb5e2d1c3a2c.png" width="200" height="400"/>


하단에 있는 게시물을 눌렀을 때 나오는 화면에서도 uri를 이용해 프로필 이미지를 보여주고 있었고, 여기서는 문제가 없었습니다.

<img src="https://github.com/juseonghyun/nbc_sns/assets/48354989/8f2a4b7d-eb52-4482-8dd4-fc9eda6cad07.png" width="200" height="400"/>
<img src="https://github.com/juseonghyun/nbc_sns/assets/48354989/c0250e77-fd26-430c-bd97-89b5109fe2b7.png" width="200" height="400"/>


프로필 화면이 표시되는 Activity가 backstack에서 제거되고 다시 프로필 화면을 표시할 때 포토피커를 이용해 가져온 이미지에 대한 uri 권한이 없다는 exception이 발생했습니다.

```
FATAL EXCEPTION: main
Process: com.example.nbc_sns, PID: 22501
java.lang.RuntimeException: Unable to start activity ComponentInfo{com.example.nbc_sns/com.example.nbc_sns.ui.profile.ProfileActivity}: java.lang.SecurityException: Calling uid ( 10209 ) does not have permission to access picker uri: content://media/picker/0/com.android.providers.media.photopicker/media/1000000044
    at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:3782)
    at android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:3922)
    at android.app.servertransaction.LaunchActivityItem.execute(LaunchActivityItem.java:103)
    at android.app.servertransaction.TransactionExecutor.executeCallbacks(TransactionExecutor.java:139)
    at android.app.servertransaction.TransactionExecutor.execute(TransactionExecutor.java:96)
    at android.app.ActivityThread$H.handleMessage(ActivityThread.java:2443)
    at android.os.Handler.dispatchMessage(Handler.java:106)
    at android.os.Looper.loopOnce(Looper.java:205)
    at android.os.Looper.loop(Looper.java:294)
    at android.app.ActivityThread.main(ActivityThread.java:8177)
    at java.lang.reflect.Method.invoke(Native Method)
    at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
    at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
Caused by: java.lang.SecurityException: Calling uid ( 10209 ) does not have permission to access picker uri: content://media/picker/0/com.android.providers.media.photopicker/media/1000000044
    at android.os.Parcel.createExceptionOrNull(Parcel.java:3057)
    at android.os.Parcel.createException(Parcel.java:3041)
    at android.os.Parcel.readException(Parcel.java:3024)
    at android.database.DatabaseUtils.readExceptionFromParcel(DatabaseUtils.java:190)
    at android.database.DatabaseUtils.readExceptionWithFileNotFoundExceptionFromParcel(DatabaseUtils.java:153)
    at android.content.ContentProviderProxy.openTypedAssetFile(ContentProviderNative.java:814)
    at android.content.ContentResolver.openTypedAssetFileDescriptor(ContentResolver.java:2043)
    at android.content.ContentResolver.openTypedAssetFileDescriptor(ContentResolver.java:1981)
    at android.graphics.ImageDecoder$ContentResolverSource.createImageDecoder(ImageDecoder.java:283)
    at android.graphics.ImageDecoder.decodeDrawableImpl(ImageDecoder.java:1873)
    at android.graphics.ImageDecoder.decodeDrawable(ImageDecoder.java:1865)
    at android.widget.ImageView.getDrawableFromUri(ImageView.java:1019)
    at android.widget.ImageView.resolveUri(ImageView.java:988)
    at android.widget.ImageView.setImageURI(ImageView.java:562)
    at androidx.appcompat.widget.AppCompatImageView.setImageURI(AppCompatImageView.java:132)
    at com.example.nbc_sns.ui.profile.ProfileActivity.updateUserProfile(ProfileActivity.kt:100)
    at com.example.nbc_sns.ui.profile.ProfileActivity.initView(ProfileActivity.kt:91)
    at com.example.nbc_sns.ui.profile.ProfileActivity.onCreate(ProfileActivity.kt:75)
    at android.app.Activity.performCreate(Activity.java:8595)
    at android.app.Activity.performCreate(Activity.java:8573)
    at android.app.Instrumentation.callActivityOnCreate(Instrumentation.java:1456)
```


Photo picker를 이용해서 가져온 이미지에 대한 권한은 앱이 지속되는 동안 유지될 것으로 생각했으나, photo picker를 실행한 activity가 back stack에서 제거될 경우, photo picker uri에 대한 접근 권한이 사라지는 것 같습니다.

그래서 기기를 재실행하거나, 앱이 멈추기 전까지 해당 uri에 접근할 수 있는 권한을 요청하는 코드를 추가했습니다.

```kotlin
val flag = Intent.FLAG_GRANT_READ_URI_PERMISSION
context.contentResolver.takePersistableUriPermission(uri, flag)
```

