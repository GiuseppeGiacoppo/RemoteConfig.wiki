You can initialize RemoteConfig library with custom settings.

## Initializer
First of all, you have to create an `Initializer` object
```java
RemoteConfig.Initializer initializer =
        RemoteConfig.Initializer.newBuilder(this)
        .setDeveloperMode(true)
        .setLRUCacheSize(5)
        .build();
```
### Developer mode
Developer mode allows the library to print log messages
### LRU Cache Size
The library uses a LRU cache to avoid unnecessary disk access when retrieving configuration object instances. A big number will maintain in memory more configs, even when the ones you use rarely in your code. A small number will maintain your memory clean, but the library will access to disk often to get the informations.

## Set the initializer
When the initializer is created, you can initialize the library as follows:

```java
RemoteConfig.initialize(initializer);
```