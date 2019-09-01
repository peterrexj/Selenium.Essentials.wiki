You can initialize the web driver either using your custom methods within your project or use methods from _**Selenium.Essentials**_.

_**BrowserHelper**_ is the class which helps in initializing different web drivers

# Initialize Local Web Driver
Local web drivers are those which are opened within the executing computer or local computer (where the test is executing). There are different types of browsers which can be initialized like Chrome, Firefox, Internet Explorer. 

Default Option: For example, if you want to open a chrome browser. The below command will open a chrome browser with default `ChromeOptions`. You need to make sure that the `chromedriver.exe' is located in the executing folder. This can be added as nuget reference to your test project.

```c#
var driver = BrowserHelper.GetChromeBrowser();
```

Advanced Option: If you want to change or have your own `ChromeOptions', you can set the property `ChromeOptions' before you initialize the driver. For example, the below code will set your custom chrome options and then initialize the driver.

```c#
BrowserHelper.ChromeOptions = yourMethodToGetChromeOptions();
var driver = BrowserHelper.GetChromeBrowser();
```

The same can be initialized or applied to Firefox, Internet Explorer, Edge and Safari browser.

# Initialize Remote Web Driver
Remote web drivers are those which are opened in a remote computer, for example when you are using Selenium Grid, SauceLabs, BrowserStack. 
To initialize a remote web driver, you require to pass three properties
1. Remote Hub Url 
2. Command Timeout for the remote web driver
3. Capabilities for the remote web driver (Dictionary which contains all the capabilities that need to be passed to the remote driver)

There is a model which holds these properties `RemoteDriverAccessModel`

For example, to initialize a sauce lab web automation test, which internally uses a selenium grid. 

+ Initialize the `RemoteDriverAccessModel` 
  + Set `RemoteHubUrl`
  + Set `CommandTimeoutInSeconds`
  + Set `Capabilities` 
+ Invoke `BrowserHelper.GetRemoteDriver(remoteDriverAccessModel)`

```c#
var remoteDriverModel = new RemoteDriverAccessModel
{
  RemoteHubUrl = "http://ondemand.saucelabs.com:80/wd/hub", 
  CommandTimeoutInSeconds = 60,
  Capabilities = new Dictionary<string, string>
  {
    { "build", buildNumber }, //buildNumber is a local field which get the value of the current build number
    { "tunnel-identifier", jobNumber }, //jobNumber is a local field which get the current job number
    { "username", sauceUsername }, //sauceUsername is a local field which contains the sacuce lab user name which is required to run test in sauce labs
    { "accessKey", sauceAccessKey }, //sauceAccessKey is a local field which contains the sacuce lab accesskey which is required to run test in sauce labs
    { "browserName", "Safari" }, //type of browser you want to initialize in the remote hub 
    { "platform", "macOS 10.13" }, // operating platform 
    { "version", "11.1" }, //version of the browser you want to initialize 
    { "screenResolution", "1024x768" }, //screen resolution you want to open the browser
    { "name", TestContext.CurrentContext.Test.Name } //test name
  }
};
var driver = BrowserHelper.GetRemoteDriver(remoteDriverModel); //initialize the remote driver

```


