Remote Config library includes a default `GetterModule` which lets you to download a json file from your server, parse it and use this configuration with a few lines of code.

If you don't want to use JSON files or you need a more advanced retrieving system, you can write your own module.

## Create a custom GetterModule
Create a class and implement the `RemoteResource.GetterModule<T>` interface
```java
public class CustomGetterModule<T> implements RemoteResource.GetterModule<T> {
    @Override
    public void find(RemoteConfig.Request request, RemoteResource.ResponseListener<T> callback) {
        T config = null;

        // do your logic

        if (config != null)
            callback.onSuccess(config);
        else {
            callback.onError(t);
        }
    }
}
```

