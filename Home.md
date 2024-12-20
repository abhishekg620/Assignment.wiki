
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>selenium</groupId>
  <artifactId>selenium</artifactId>
  <version>0.0.1-SNAPSHOT</version>
  <dependencies>
  
   <!-- https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-java -->
   <dependency>
       <groupId>org.seleniumhq.selenium</groupId>
       <artifactId>selenium-java</artifactId>
       <version>3.14.0</version>
   </dependency>

   <!-- https://mvnrepository.com/artifact/io.github.bonigarcia/webdrivermanager -->
   <dependency>
       <groupId>io.github.bonigarcia</groupId>
       <artifactId>webdrivermanager</artifactId>
       <version>5.0.3</version>
   </dependency>
   
   <dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>slf4j-simple</artifactId>
    <version>1.7.36</version>
</dependency>


  </dependencies>
</project>



test1()
package Selenium;

import org.openqa.selenium.WebDriver;
import org.openqa.selenium.edge.EdgeDriver;

import io.github.bonigarcia.wdm.WebDriverManager;


public class Test1 {

	public static void main(String[] args) {
		WebDriverManager.edgedriver().setup();
		WebDriver driver = new EdgeDriver();
		
		driver.get("https:/www.google.com");
	}
}


test2 


package Selenium;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.edge.EdgeDriver;

import io.github.bonigarcia.wdm.WebDriverManager;

public class Test2 {
	
	public static void main(String[] args) {
		WebDriverManager.edgedriver().setup();
		WebDriver driver = new EdgeDriver();
		
		driver.get("https://demo.guru99.com/test/radio.html");
		WebElement radio1 = driver.findElement(By.id("vfb-7-1"));
	}


test3;


package Selenium;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.edge.EdgeDriver;

import io.github.bonigarcia.wdm.WebDriverManager;

public class Test3 {

		public static void main(String[] args) {
			WebDriverManager.edgedriver().setup();
			WebDriver driver = new EdgeDriver();
			
			driver.get("https://www.google.co.in/search?q=girish+godbole&sca_esv=9931d7f4e0845048&source=hp&ei=nGthZ6L-OO60vr0Pn9bDgQY&iflsig=AL9hbdgAAAAAZ2F5rM8USrjlntoVFg1Ll_qYbGqEJH6b&ved=0ahUKEwiivK2i5K6KAxVumq8BHR_rMGAQ4dUDCBA&uact=5&oq=girish+godbole&gs_lp=Egdnd3Mtd2l6Ig5naXJpc2ggZ29kYm9sZTIFEAAYgAQyCxAuGIAEGMcBGK8BMgUQABiABDILEC4YgAQYxwEYrwEyBRAAGIAEMgUQABiABDIGEAAYFhgeMgYQABgWGB4yBhAAGBYYHjIGEAAYFhgeSItWUN8CWLxCcAJ4AJABAJgB2QGgAdAUqgEGMC4xMy4yuAEDyAEA-AEBmAIRoAKNFagCCsICChAAGAMY6gIYjwHCAg4QLhiABBixAxjRAxjHAcICERAuGIAEGLEDGNEDGIMBGMcBwgILEAAYgAQYsQMYgwHCAggQABiABBixA8ICCxAuGIAEGLEDGNQCwgIOEAAYgAQYsQMYgwEYigXCAggQLhiABBixA8ICBRAuGIAEwgIOEC4YgAQYsQMYxwEYrwHCAg4QLhiABBixAxiDARiKBcICCxAuGIAEGNEDGMcBwgIIEC4YgAQY1AKYAwfxBSxLMecg9rx6kgcGMi4xMy4yoAem4wE&sclient=gws-wiz");
			
			driver.findElement(By.name("cusid")).sendKeys("122");
			
		}
}




test 4



package Selenium;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.edge.EdgeDriver;

import io.github.bonigarcia.wdm.managers.EdgeDriverManager;

public class Test4 {

	public static void main(String[] args) {
		EdgeDriverManager.edgedriver().setup();
		WebDriver driver = new EdgeDriver();
		
		driver.findElement(By.id("user-name")).sendKeys("standard_user");
		driver.findElement(By.id("password")).sendKeys("secret_sauce");
		driver.findElement(By.id("login-button"));
		
		
		
	}
}




test 5 

package Selenium;

import org.openqa.selenium.WebDriver;
import org.openqa.selenium.edge.EdgeDriver;

import io.github.bonigarcia.wdm.WebDriverManager;

public class test5 {
	
	public static void main(String[] args) {
		
		WebDriverManager.edgedriver().setup();
		WebDriver driver = new EdgeDriver();
		
		driver.get("https://jqueryui.com/droppleble/");
		
		
		driver.get("https:/www.google.com");
		
		
	}
}


