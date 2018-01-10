### Add dependency
As first step, add a dependency to this library to your app build.gradle.
```groovy

dependencies {
    ...
    implementation 'me.giacoppo:remoteconfig:LATEST_VERSION'
    ...
}

```
You can get the latest version [here](https://giuseppegiacoppo.github.io/RemoteConfig)

### Initializing RemoteConfig
As second step, initialize the library in `onCreate()` method in your Application class
```java
public class MyApplication extends Application {
  @Override
  public void onCreate() {
    super.onCreate();
    RemoteConfig.initializeWithDefaults(this);
  }
}
```
This will initialize the library with default values. For advanced configuration, see [here](https://github.com/GiuseppeGiacoppo/RemoteConfig/wiki/Advanced-Initialization)

**That's it. The initialization phase is done**