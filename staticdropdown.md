package org.openqa.selenium;

import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.TimeUnit;

import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.Select;
import org.openqa.selenium.support.ui.WebDriverWait;

public class staticdropdown {

	public static void main(String[] args) throws InterruptedException {
		// TODO Auto-generated method stub
		System.setProperty("webdriver driver","chromedriver" );
		WebDriver driver=new ChromeDriver();
        driver.manage().timeouts().implicitlyWait(30, TimeUnit.SECONDS);
        driver.get("http://www.qaclickacademy.com/practice.php");
		driver.manage().window().maximize();
		WebDriverWait wait=new WebDriverWait(driver, 20);
		
		
        Select dropdown= new Select(driver.findElement(By.id("dropdown-class-example")));
        
       // dropdown.selectByIndex(0);
	    //dropdown.selectByVisibleText("Option1");
		//dropdown.selectByIndex(1);
		//dropdown.selectByValue("option3");
        
        
		List<WebElement> element = driver.findElements(By.xpath("//select[@name='dropdown-class-example']/option"));
		System.out.println("dropdownlist"  + element.size());
		
		List<String> text = new ArrayList<String>();
		
		
		
		
//		
//		for (WebElement e : element){
//			
//			System.out.println(e.getText());
//			
//			
//		}
//		
//		for(int i =0 ; i<element.size() ; i++){
//			element.get(i).getText();
//			
//		}
//		
//		element.get(1).getText();
//		element.get(2).getText();
		Thread.sleep(5000);
		for(int i =0 ; i<element.size() ; i++){
			 text.add(element.get(i).getText());
		
		//System.out.println(text);
			{
				if(text.equals("Option1"
						
						
						
						
						
						
						
						
						
						
						
						
						
						
						
						
						
						
						
						
						
						))
				{
					driver.findElement(By.xpath("//select[@name='dropdown-class-example']/option")).click();
					System.out.println("t");
				}
					
			}
		}
			
//		for (int i=0;i<count;i++)
//		{
//			driver.findElements( By.id("dropdown-class-example")).get(0).click();
//		}

       driver.close();
	}

}
