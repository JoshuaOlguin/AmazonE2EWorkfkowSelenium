# Amazon E2E Workflow with Selenium

End-to-end test automation for the Amazon shopping flow with .NET 8, C#, NUnit and Selenium WebDriver.

The tests search for a product, select the first available result, compare the price on the results page and the product detail page, add the product to the cart, verify the counter and subtotal, and finally empty the cart.

## Technologies

- .NET 8
- C#
- NUnit 4
- Selenium WebDriver 4
- ChromeDriver
- GitHub Actions
- OpenTelemetry and Azure Application Insights

## Automated flow

The project validates two shopping scenarios:

1. Xbox Series X 1TB
2. PlayStation 5 Disc Edition Console

The following checks are performed for each scenario:

- Accessing `https://www.amazon.com/`
- Handling informational messages on the home page
- Searching for the product
- Validating the results page title
- Selecting the first result with an available price
- Comparing the price across the results page, detail page and cart
- Adding the product to the cart
- Verifying the cart counter
- Removing the product
- Confirming that the cart is empty

## Architecture

The solution applies the Page Object pattern:

```text
Framework/          Lifecycle and WebDriver configuration
Models/             Test data models
Pages/              Amazon Page Objects
TestData/           Test data in JSON format
Tests/              NUnit test cases
Utilities/          Common utilities and file reading
.github/workflows/  Automatic and manual execution in GitHub Actions
```

## Requirements

- Windows, to follow the project's current configuration
- .NET SDK 8.0
- Google Chrome
- A ChromeDriver version compatible with the installed version of Chrome

Selenium.WebDriver.ChromeDriver is added as a project dependency, so you usually don't need to install ChromeDriver separately.

## Running locally

Clone the repository and run:

```bash
git clone https://github.com/JoshuaOlguin/AmazonE2EWorkfkowSelenium.git
cd AmazonE2EWorkfkowSelenium
dotnet restore AutomatedScript.sln
dotnet build AutomatedScript.sln --configuration Release
dotnet test AutomatedScript.sln --configuration Release --no-build
```

In the local environment, the tests run in a visible Chrome window.

To run in headless mode, you can set `CI=true` before starting the tests:

```powershell
$env:CI="true"
dotnet test AutomatedScript.sln --configuration Release --no-build
Remove-Item Env:CI
```

## Reports and screenshots

When a test fails, the framework saves a screenshot to:

```text
TestResults/Screenshots/
```

The screenshot is attached to the NUnit test context, and the GitHub Actions workflow publishes it as an artifact.

To generate TRX results:

```bash
dotnet test AutomatedScript.sln --configuration Release --no-build --logger "trx;LogFileName=TestResults.trx;OutputDirectory=TestResults"
```

The results file is generated at `TestResults/TestResults.trx`.

## Running in GitHub Actions

The automatic workflow runs on `push` and `pull_request` events for the `Master` and `main` branches.

There is also a manual workflow, available from **Actions > Run Manually NUnit and Selenium Tests and Test Result Visualization**, which lets you select the branch to test.

Both workflows:

- Use Windows and .NET 8
- Run the Selenium tests in headless Chrome
- Generate NUnit results in TRX format
- Save screenshots of failed tests
- Publish the results and screenshots as artifacts