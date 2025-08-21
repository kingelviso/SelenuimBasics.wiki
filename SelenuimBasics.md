# 📝 Selenium Automation Revision Notes  

## 📌 Week 1 — Setup & Basics  
**Snapshot Date:** 2025-08-21  

### 1. Setup  
- Installed NuGet packages:  
  - `Selenium.WebDriver`  
  - `Selenium.Support`  
  - `DotNetSeleniumExtras.WaitHelpers`  
  - `NUnit`, `NUnit3TestAdapter`, `Microsoft.NET.Test.Sdk`  
- Created **NUnit Test Project** in Visual Studio 2022.  
- Added `BaseTest.cs` with `[SetUp]` and `[TearDown]`.  
- Configured **ChromeOptions** to:  
  - Start maximized  
  - Disable password manager popups  
  - Block notifications  

---

### 2. Selenium Basics  
- Selenium = automation that controls the **browser** like a remote control.  
- Key objects:  
  - `IWebDriver` → controls the browser  
  - `WebDriverWait` + `ExpectedConditions` → handles waits for elements/pages  
- Locators:  
  - **Id** (preferred, fastest)  
  - **Name**  
  - **CssSelector** (flexible, powerful)  
  - **XPath** (last resort)  

```csharp
var searchBox = _wait.Until(ExpectedConditions.ElementIsVisible(By.Name("q")));
searchBox.SendKeys("Selenium WebDriver");
```

---

### 3. NUnit Test Structure  
- `[SetUp]` → runs before each test (open browser, init wait).  
- `[TearDown]` → runs after each test (quit browser, capture screenshot if failed).  
- `[Test]` → defines a single test method.  

---

### 4. Page Object Model (POM)  
- Separates **page logic** from **tests**.  
- Each page = its own class with:  
  - `GoTo()` → open the page  
  - Locators (fields/properties)  
  - Action methods (e.g. `LoginAs()`, `AddFirstItemToCart()`)  

---

### 5. First Real Project: SauceDemo  
- Created `LoginPage` and `InventoryPage`.  
- Wrote end-to-end test:  
  - Navigate to login page  
  - Enter username & password  
  - Wait for inventory page  
  - Add first item to cart  
  - Assert cart badge = `"1"`  

```csharp
[Test]
public void Can_Login_And_Add_Item_To_Cart()
{
    var login = new LoginPage(_driver, _wait);
    var inventory = new InventoryPage(_driver, _wait);

    login.GoTo();
    login.LoginAs("standard_user", "secret_sauce");
    inventory.WaitForLoaded();
    inventory.AddFirstItemToCart();

    Assert.That(inventory.CartBadgeCount(), Is.EqualTo("1"));
}
```

---

### 6. Key Lessons Learned  
- **Fields vs Properties vs Locals**  
  - `_driver` → field (class-wide access)  
  - `Driver` → property (controlled access)  
  - `driver` inside method → local (dies after method ends)  
- **null! operator**  
  - Tells compiler *“I’ll assign later”*.  
  - Not required for Selenium fields, plain `null` is fine.  
- **Explicit waits** are better than sleeps.  
- **Avoid popups** with ChromeOptions.  
- **Don’t redeclare fields** in child classes (caused earlier `NullReference` bug).  

---

### 7. Next Steps  
- Data-driven tests with `[TestCase]`.  
- Negative login tests.  
- Externalize config (URLs, creds).  
- Parallel test runs.  
- Integrate with CI/CD (Azure DevOps).  
