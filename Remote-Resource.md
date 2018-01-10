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
First time you get a `RemoteResource<AppConfig>` instance, it will be an empty container. To init to default values, you have to create and populate an `AppConfig` object, and set as **default config**
```java
```