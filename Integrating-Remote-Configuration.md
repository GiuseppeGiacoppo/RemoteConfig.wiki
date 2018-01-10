## Get a remote configuration
First step to get a remote configuration is to create one and make it available to download.

### Create the JSON object
First of all, you should create a json file containing all the information. For example:
```json
{
	"apiBaseUrl": "http://yourserver",
	"requestTimeout": 15,
	"legal_url": "http://yourserver/legal.html"
}
```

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