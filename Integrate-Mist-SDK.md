There are two ways to integrate Mist SDK.

## **From Jcenter (Recommended)**
Manual adding of .aar to project from [here](https://github.com/mistsys/mist-vble-android-sdk/tree/master/Library)


### # **From Jcenter**
Add the following in your app module build.gradle, This will take care of both Mist Core SDK and DR SDK

`implementation 'com.mist:core-sdk:2.0.0’`

### # **Manual Adding of .aar**
To integrate with Mist SDK you need to include both 'Core SDK' and 'DR SDK' libraries in your Application project.

For integrating Mist core SDK you need to download the 'sdk_framework.aar' from the SDK release folder and place it in libs folder of your application than add following lines in their build.gradle

`implementation(name:‘sdk_framework’, ext:‘aar’)`

For integrating DR SDK you need to download the 'mist-mobile.aar' from the SDK release folder and place it in libs folder of your application than add following lines in their build.gradle

`implementation(name:‘mist-mobile’, ext:‘aar’)`

Also, make sure to add the following in build.gradle so that above libraries can be located and used while compilation

Under dependencies block

`implementation fileTree(include: [‘*.jar’], dir: ‘libs’)`

Under repositories block

`flatDir { dirs ‘libs’ }`

For more details please refer to one of the [Sample Apps](https://github.com/mistsys/mist-vble-android-sdk/tree/master/DemoApp)