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
