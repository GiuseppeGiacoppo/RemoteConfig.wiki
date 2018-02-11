A **RemoteResource** is a remote configuration container. It lets you to set default values, fetch updated configuration and get the configuration in every class of your project.

## Your first remote configuration
### Create the JSON object
First of all, you should create a json file containing all the information. For example:
```json
{
	"apiBaseUrl": "http://yourserver",
	"requestTimeout": 15,
	"legal_url": "http://yourserver/legal.html"
}
```
Once the file is uploaded on your server, you can go to step 2.

### Create a POJO
Next step is to create a POJO and include it in your app.
```java
public class AppConfig {
    private String apiBaseUrl;
    private Integer requestTimeout;
    private String legalUrl;

    public String getApiBaseUrl() {
        return apiBaseUrl;
    }
 
    public void setApiBaseUrl(String apiBaseUrl) {
        this.apiBaseUrl = apiBaseUrl;
    }

    public Integer getRequestTimeout() {
        return requestTimeout;
    }
 
    public void setRequestTimeout(Integer requestTimeout) {
        this.requestTimeout = requestTimeout;
    }

    public String getLegalUrl() {
        return legalUrl;
    }

    public void setLegalUrl(String legalUrl) {
        this.legalUrl = legalUrl;
    }
}
```
### Remote Resource instance
Before accessing to your AppConfig remote resource, you have to initialize it. You can do it in your Application `onCreate` method.
```java
RemoteConfig.of(AppConfig.class).initialize(
        new RemoteConfigSettings.Builder<AppConfig>()
                .setInternalRepository(SharedPreferencesLocalRepository.create(this, AppConfig.class))
                .setRemoteRepository(HttpGETRemoteRepository.create(AppConfig.class, "YOUR_JSON_URL"))
                .build()
);
```

Finally, you can get a reference to your AppConfig remote resource
```java
RemoteResource<AppConfig> remoteResource = RemoteConfig.of(AppConfig.class);
```
And to your AppConfig instance

```java
AppConfig appConfig = remoteResource.get();
```

## Set default values
First time you get a `RemoteResource<AppConfig>` instance, it will be an empty container.
To init with default values, you have to create and populate an `AppConfig` object, and set as **default config**
```java
AppConfig defaultConfig = new AppConfig();
defaultConfig.setApiBaseUrl("http://your base url");
defaultConfig.setRequestTimeout(20);
defaultConfig.setLegalUrl(null);
        
remoteResource.setDefaultConfig(defaultConfig);
```
This values will be stored and will be available using the same `RemoteResource` instance
```java
AppConfig appConfig = remoteResource.get();
appConfig.getRequestTimeout(); // it will return 20
```

### Fetch new values
Now it's time to fetch new values
```java
remoteResource.fetch();
```
Optionally, you can add listeners to fetch operation.
After you successfully fetched new configuration, it won't be available until you don't activate it. Call `activateFetched()` to activate it

```java
remoteResource.fetch().addResponseListener(new RemoteResource.FetchResponse() {
                    @Override
                    public void onError(Throwable e) {
                    }

                    @Override
                    public void onSuccess() {
                        remoteResource.activateFetched();
                    }
                });
```

After you successfully fetched new configuration, it won't be available until you don't activate it. To activate:
```java
remoteResource.activateFetched();
```
At this point, your `RemoteResource` will contain updated configuration.