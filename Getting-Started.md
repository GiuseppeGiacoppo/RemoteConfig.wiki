### Add dependency
As first step, add a dependency to this library to your app build.gradle.
```groovy
implementation 'me.giacoppo:remoteconfig:LATEST_VERSION'
```

### Initializing RemoteConfig
As second step, initialize the library in `onCreate()` method in your Application class
```java
RemoteConfig.initializeWithDefaults(this);
```
This will initialize the library with default values. For advanced configuration, see [here](null)

That's it. The initialization phase is done