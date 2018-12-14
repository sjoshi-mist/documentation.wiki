Get started by setting up Mist SDK in you code base:

### # **Using Jcenter**
Add the following in your app module build.gradle, This will take care of both Mist Core SDK and DR SDK

`implementation 'com.mist:core-sdk:2.0.0’`

### # **Manually Adding .aar**
While manually setting up SDK, include both 'Mist Core SDK' and 'DR SDK' in you application project. 
* Download 'sdk-framework.aar' and 'mist-mobile.aar' from [SDK release folder](https://github.com/mistsys/mist-vble-android-sdk/tree/master/Library) 
* Add following to app/build.gradle in dependencies
* * * 1. `implementation(name:‘sdk_framework’, ext:‘aar’)`
* * `implementation(name:‘mist-mobile’, ext:‘aar’)`
* * *`implementation fileTree(include: [‘*.jar’], dir: ‘libs’)`
* In project/build.gradle, add following in repositories
* * `flatDir { dirs ‘libs’ }`

For more details please refer to one of the [Sample Apps](https://github.com/mistsys/mist-vble-android-sdk/tree/master/DemoApp)