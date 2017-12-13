pem.xml 생성

src/test/java/basicTest.java 클래스 만들기

````
package com.selenium.template.selenium_testng;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.support.ui.ExpectedCondition;
import org.openqa.selenium.support.ui.WebDriverWait;
import org.testng.annotations.Test;

public class BasicTest {
	private void googleExampleThatSearchesFor(final String searchString) {
		WebDriver driver = new FirefoxDriver();
		driver.get("http://www.google.com");
		WebElement searchField = driver.findElement(By.name("q"));
		searchField.clear();
		searchField.sendKeys(searchString);
		System.out.println("Page title is: " + driver.getTitle());
		searchField.submit();
		(new WebDriverWait(driver, 10)).until(new ExpectedCondition<Boolean>() {
			public Boolean apply(WebDriver driverObject) {
				return driverObject.getTitle().toLowerCase().startsWith(searchString.toLowerCase());
			}
		});
		System.out.println("Page title is: " + driver.getTitle());
		driver.quit();
	}

	@Test
	public void googleCheeseExample() {
		googleExampleThatSearchesFor("Cheese!");
	}

	@Test
	public void googleMilkExample() {
		googleExampleThatSearchesFor("Milk!");
	}

}
````

mvn clean install 을 수행하면 필요 파일들을 다운로드 받아준다.

```
Running com.selenium.template.selenium_testng.BasicTest
Configuring TestNG with: org.apache.maven.surefire.testng.conf.TestNG652Configurator@6f2b958e
Tests run: 2, Failures: 2, Errors: 0, Skipped: 0, Time elapsed: 10.485 sec <<< FAILURE!
googleCheeseExample(com.selenium.template.selenium_testng.BasicTest)  Time elapsed: 0.133 sec  <<< FAILURE!
java.lang.IllegalStateException: The path to the driver executable must be set by the webdriver.gecko.driver system property; for more information, see https://github.com/mozilla/geckodriver. The latest version can be downloaded from https://github.com/mozilla/geckodriver/releases
	at com.google.common.base.Preconditions.checkState(Preconditions.java:754)
	at org.openqa.selenium.remote.service.DriverService.findExecutable(DriverService.java:124)
	at org.openqa.selenium.firefox.GeckoDriverService.access$100(GeckoDriverService.java:41)
	at org.openqa.selenium.firefox.GeckoDriverService$Builder.findDefaultExecutable(GeckoDriverService.java:141)
	at org.openqa.selenium.remote.service.DriverService$Builder.build(DriverService.java:339)
	at org.openqa.selenium.firefox.FirefoxDriver.toExecutor(FirefoxDriver.java:158)
	at org.openqa.selenium.firefox.FirefoxDriver.<init>(FirefoxDriver.java:120)
	at org.openqa.selenium.firefox.FirefoxDriver.<init>(FirefoxDriver.java:98)
	at com.selenium.template.selenium_testng.BasicTest.googleExampleThatSearchesFor(BasicTest.java:13)
	at com.selenium.template.selenium_testng.BasicTest.googleCheeseExample(BasicTest.java:31)

googleMilkExample(com.selenium.template.selenium_testng.BasicTest)  Time elapsed: 0.001 sec  <<< FAILURE!
java.lang.IllegalStateException: The path to the driver executable must be set by the webdriver.gecko.driver system property; for more information, see https://github.com/mozilla/geckodriver. The latest version can be downloaded from https://github.com/mozilla/geckodriver/releases
	at com.google.common.base.Preconditions.checkState(Preconditions.java:754)
	at org.openqa.selenium.remote.service.DriverService.findExecutable(DriverService.java:124)
	at org.openqa.selenium.firefox.GeckoDriverService.access$100(GeckoDriverService.java:41)
	at org.openqa.selenium.firefox.GeckoDriverService$Builder.findDefaultExecutable(GeckoDriverService.java:141)
	at org.openqa.selenium.remote.service.DriverService$Builder.build(DriverService.java:339)
	at org.openqa.selenium.firefox.FirefoxDriver.toExecutor(FirefoxDriver.java:158)
	at org.openqa.selenium.firefox.FirefoxDriver.<init>(FirefoxDriver.java:120)
	at org.openqa.selenium.firefox.FirefoxDriver.<init>(FirefoxDriver.java:98)
	at com.selenium.template.selenium_testng.BasicTest.googleExampleThatSearchesFor(BasicTest.java:13)
	at com.selenium.template.selenium_testng.BasicTest.googleMilkExample(BasicTest.java:36)
```
위와 같은 오류는 Mac에서 실행시 geckodriver 가 없어서 발생함.
