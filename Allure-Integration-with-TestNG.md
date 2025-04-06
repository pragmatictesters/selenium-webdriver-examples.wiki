
# Allure Integration with TestNG & Screenshots for Failed Tests

This guide will walk you through the process of integrating Allure with TestNG and capturing screenshots for failed tests.

---

## Step 1: Add Allure Dependencies in `pom.xml`

Add the following dependencies to your `pom.xml`:

```xml
<dependencies>
    <!-- Allure TestNG Dependency -->
    <dependency>
        <groupId>io.qameta.allure</groupId>
        <artifactId>allure-testng</artifactId>
        <version>2.29.1</version>
    </dependency>

    <!-- Allure Maven Plugin (for generating reports) -->
    <dependency>
        <groupId>io.qameta.allure</groupId>
        <artifactId>allure-maven</artifactId>
        <version>2.15.2</version>
    </dependency>

    <!-- Selenium Dependency (if not already included) -->
    <dependency>
        <groupId>org.seleniumhq.selenium</groupId>
        <artifactId>selenium-java</artifactId>
        <version>4.29.0</version>
    </dependency>

    <!-- TestNG Dependency -->
    <dependency>
        <groupId>org.testng</groupId>
        <artifactId>testng</artifactId>
        <version>7.11.0</version>
    </dependency>
</dependencies>
```

---

## Step 2: Add the Allure Listener to TestNG XML

In your `testng.xml`, add the Allure listener:

```xml
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">
<suite name="Selenium Test Suite">

    <listeners>
        <listener class-name="io.qameta.allure.testng.AllureTestNg" />
    </listeners>

    <test name="SampleTest">
        <classes>
            <class name="com.example.selenium.SampleTest" />
        </classes>
    </test>
</suite>
```

Alternatively, you can add the listener to your test classes using the `@Listeners` annotation:

```java
@Listeners(io.qameta.allure.testng.AllureTestNg.class)
public class SampleTest {
    @Test
    public void testMethod() {
        // Your test steps
    }
}
```

---

## Step 3: Configure Surefire Plugin to Generate Allure Results

Update your `pom.xml` to ensure Allure result files are generated correctly by configuring the `maven-surefire-plugin`:

```xml
<build>
    <plugins>
        <!-- Maven Surefire Plugin -->
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-plugin</artifactId>
            <version>3.0.0-M5</version>
            <configuration>
                <suiteXmlFiles>
                    <suiteXmlFile>src/test/resources/testng.xml</suiteXmlFile>
                </suiteXmlFiles>
            </configuration>
        </plugin>

        <!-- Allure Maven Plugin -->
        <plugin>
            <groupId>io.qameta.allure</groupId>
            <artifactId>allure-maven</artifactId>
            <version>2.15.2</version>
            <executions>
                <execution>
                    <goals>
                        <goal>serve</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

---

## Step 4: Capture Screenshots on Test Failure

To capture screenshots when a test fails, implement a listener to take screenshots upon failure. Here's how you can do it:

### 1. **Create a utility method for capturing screenshots:**

```java
import org.apache.commons.io.FileUtils;
import org.openqa.selenium.OutputType;
import org.openqa.selenium.TakesScreenshot;
import org.openqa.selenium.WebDriver;
import java.io.File;
import java.io.IOException;

public class ScreenshotUtil {
    public static void takeScreenshot(WebDriver driver, String testName) {
        File screenshot = ((TakesScreenshot) driver).getScreenshotAs(OutputType.FILE);
        try {
            FileUtils.copyFile(screenshot, new File("target/allure-results/screenshots/" + testName + ".png"));
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

### 2. **Add a listener to capture screenshots on test failure:**

Create a listener class to capture screenshots for failed tests:

```java
import org.testng.ITestContext;
import org.testng.ITestListener;
import org.testng.ITestResult;
import org.openqa.selenium.WebDriver;

public class TestListener implements ITestListener {
    WebDriver driver;

    public void onTestFailure(ITestResult result) {
        String testName = result.getName();
        // Capture screenshot on test failure
        ScreenshotUtil.takeScreenshot(driver, testName);
    }

    @Override
    public void onTestStart(ITestResult result) {}
    @Override
    public void onTestSuccess(ITestResult result) {}
    @Override
    public void onTestSkipped(ITestResult result) {}
    @Override
    public void onTestFailedButWithinSuccessPercentage(ITestResult result) {}
    @Override
    public void onStart(ITestContext context) {}
    @Override
    public void onFinish(ITestContext context) {}
}
```

### 3. **Register the listener in your `testng.xml`:**

```xml
<suite name="Selenium Test Suite">
    <listeners>
        <listener class-name="com.example.selenium.TestListener" />
        <listener class-name="io.qameta.allure.testng.AllureTestNg" />
    </listeners>
    <!-- Test definitions -->
</suite>
```

### 4. **Ensure `allure-results/screenshots/` Exists:**

Allure will expect screenshots to be placed under the `target/allure-results/screenshots/` directory.

---

## Step 5: Run Your Tests and Generate Allure Report

- Run the tests using:

```bash
mvn clean test
```

- Generate and serve the Allure report:

```bash
allure serve target/allure-results
```

---

## Step 6: View the Report with Screenshots

Once the report is generated, open it in the browser. The failed tests should display their screenshots in the Allure report.

---

## ✅ Summary

- **Dependencies**: Added Allure, TestNG, and Selenium dependencies to `pom.xml`.
- **Listeners**: Configured TestNG listener to integrate Allure and custom listener to capture screenshots.
- **Screenshots**: Captured failed test screenshots using `TakesScreenshot` and saved them in the `target/allure-results/screenshots/` folder.
- **Report**: Generated Allure reports with screenshots of failed tests.

---

