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

## Fetch and Activate a configuration from server with a HTTP GET call
To fetch an updated configuration you need to build a **HttpRequest**
```java
RemoteConfig.HttpRequest request = 
        RemoteConfig.HttpRequest.newBuilder("http://your.configuration.json")
                .setCacheExpiration(60000)
                .build();
```
### Set Cache Expiration
When you fetch a new configuration, it will be stored on your device but it won't be active. Cache expiration lets you to avoid network calls if last fetched configuration is younger that the expiration value (in milliseconds).

The default value is **4 hours**.

### Set Headers
Sometimes you want to set specific headers to the network call. You can set a Map<String,String> that will override the default headers

### Fetch new values
Now it's time to contact the server
```java
remoteResource.fetch(request, new RemoteConfig.Callback() {
    @Override
    public void onSuccess() {
        //Config fetched
    }

    @Override
    public void onError(Throwable t) {
        //Some error happened
    }
});
```
After you successfully fetched new configuration, it won't be available until you don't activate it. To activate:
```java
remoteResource.activateFetched();
```
At this point, your `RemoteResource` will contain updated configuration.