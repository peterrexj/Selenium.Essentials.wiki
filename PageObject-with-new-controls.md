### Page Object Model 
**Page Object Model** is a design pattern to create an Object Repository for web UI elements. Under this model, for each web page in the application, there should be a corresponding page class. This Page class will find the WebElements of that web page and also contains Page methods which perform operations on those WebElements.

Please read through the Page Object Model and its advantages of using in Test Automation.

### IWebElement
**Web Elements** or which is called **IWebElement** is the default type which represents an element in the Page. With IWebElements where you need to write methods to perform operations for the different type of elements like to check a checkbox or upload a file. There is some disadvantage in using this approach.

To overcome some of them, the new controls which clearly differentiates the type of element used in a page and encapsulate the required functionality.

# New Controls

<img src="https://github.com/peterrexj/Selenium.Essentials/blob/master/docs/resources/images/Selenium%20Essentials/Slide2.PNG" height="500" />

