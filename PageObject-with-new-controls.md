### Page Object Model 
**Page Object Model** is a design pattern to create an Object Repository for web UI elements. Under this model, for each web page in the application, there should be a corresponding page class. This Page class will find the WebElements of that web page and also contains Page methods which perform operations on those WebElements.

Please read through the Page Object Model and its advantages of using in Test Automation.

### IWebElement
**Web Elements** or which is called **IWebElement** is the default type which represents an element in the Page. With IWebElements, you need to write methods to perform special operations against the different type of elements, for example, to check a checkbox or upload a file. 

To overcome some of the usual problems, the new controls clearly differentiates the type of element used in a page and encapsulate its required functionality.

# New Controls
The below is the list of controls available and that can be mapped to what you see in the web page.

<img src="https://github.com/peterrexj/Selenium.Essentials/blob/master/docs/resources/images/Selenium%20Essentials/Slide3.PNG" />

Every control inherits from the BaseControl, which means, every control will have all the properties of the base control and it has the definition for the common default functionality that an element requires. Here are some of them

<img src="https://github.com/peterrexj/Selenium.Essentials/blob/master/docs/resources/images/Selenium%20Essentials/Slide4.PNG" />

## Wait Operations

Wait operations are the most important aspect of Web or Mobile automation. Properly managing wait operations on the elements leads to the consistent execution of the automation scripts without failure. Try not to use Thread.Sleep(..) in your application and usage of Sleep(..) can be avoided by mixing wait operations in your script. 

You can wait until an element goes invisible before you continue with the next operation. For example, clicking on a button which makes a ajax request that bring up spinner or wait control visible in the page, and now you can wait for that spinner control to go invisible before you continue with the next operation. Having Thread.Sleep(..) is a static wait and degrades your script performance. 

Every control comes with the below default wait operation and returns **bool** if the condition was met. 

<img src="https://github.com/peterrexj/Selenium.Essentials/blob/master/docs/resources/presentations/Selenium%20Essentials/Slide5.PNG" />

### Override default wait operations (optional)
_**waitTimeSec (int)**_: Is the total amount of time to wait. By default, all wait operations wait against the default wait period set during the load (which can be changed on the test initialization) `SeAppConfig.DefaultTimeoutWaitPeriodInSeconds` . Override this parameter to wait for less or more time depending on your scenario. For example, you can wait for 2 seconds in certain operations and continue if you don’t find or you can wait for 180 seconds on a spinner to go invisible which takes more time during submit operations.

_**throwExceptionWhenNotFound (bool)**_: Determines whether to throw an exception if the condition was not met during the waiting process and the default is set to `true`. For example, for a scenario, when you want to see if the element is visible and then click only if available by not throwing an exception if not found. 

```c#
if (_element.WaitUntilElementVisible(waitTimeSec: 2, throwExceptionWhenNotFound: false)) {
	element.Click();
}
```

_**errorMessage (string)**_: Custom message to throw when the wait operation fails to meet the condition. This can be used as an assertion for the wait operation and will help in debugging and is always a good practice to use the proper message for all your wait operations in the scripts.

```c#
_element.WaitUntilElementVisible(waitTimeSec: 10, errorMessage: “The Login button was not visible is the UI, make sure the element is displayed to proceed with the automation”);
```

The above line will throw an exception if the element is not visible, but instead of throwing the default error message from Selenium, you will get “_The Login button was not visible is the UI, make sure the element is displayed to proceed with the automation_” and will help in the investigating your script failure from the CI CD pipelines and make your life easier.

