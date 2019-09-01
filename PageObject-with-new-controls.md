### Page Object Model 
**Page Object Model** is a design pattern to create an Object Repository for web UI elements. Under this model, for each web page in the application, there should be a corresponding page class. This Page class will find the WebElements of that web page and also contains Page methods which perform operations on those WebElements.

Please read through the Page Object Model and its advantages of using in Test Automation.

### IWebElement
**Web Elements** or which is called **IWebElement** is the default type which represents an element in the Page. With IWebElements, you need to write methods to perform special operations against the different type of elements, for example, to check a checkbox or upload a file. 

To overcome some of the usual problems, the new controls clearly differentiates the type of element used in a page and encapsulate its required functionality.

# New Controls
The below is the list of controls available and that can be mapped to what you see in the web page.

<img src="https://github.com/peterrexj/Selenium.Essentials/blob/master/docs/resources/images/Selenium%20Essentials/Slide3.PNG" height="500" />

Every control inherits from the BaseControl, which means, every control will have all the properties of the base control and it has the definition for the common default functionality that an element requires. Here are some of them

| Properties      | Properties             | Methods                    | Methods       |  
| -------------   | -----------------------|--------------------------- |---------------|
| `IsReadonly`    | `Value`                | `GetAttribute(string)`     | `ScrollTo()`  | 
| `IsDisabled`    | `Text`         	   | `Click()`                  | `Clear()`     |
| `IsEnabled`     | `ElementId`            | `WaitAndClick(int)`        | `Highlight()` |
| `IsVisible`     | `Class`                | `ScrollAndClick()`         |               |
| `CssDisplayed`  | `Classes`              | `ClickByJsScript()`        |               |
| `IsDisplayed`   | `Driver`               | `WaitClickAndIgnoreError()`|               |
| `IsHidden`      | `RawElement`           | `SendKeys()`               |               |
| `Exists`        | `ParentControl`        | `SendEnter()`              |               |
| `XpathSelector` | `ParentRawElement`     | `SendTab()`                |               |
| `By`            |                        | `SetFocusByJavascript()`   |               |

It also contains definition for the different wait operations. Combination of these waits can help to avoid System.Thread.Sleep(..). 




