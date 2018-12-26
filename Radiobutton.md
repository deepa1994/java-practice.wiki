package org.openqa.selenium;

import java.util.List;
import java.util.concurrent.TimeUnit;

import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.WebDriverWait;

public class Radiobutton {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		System.setProperty("webdriver driver","chromedriver" );
		WebDriver driver=new ChromeDriver();
        driver.manage().timeouts().implicitlyWait(30, TimeUnit.SECONDS);
        driver.get("http://www.qaclickacademy.com/practice.php");
		driver.manage().window().maximize();
		WebDriverWait wait=new WebDriverWait(driver, 20);
		driver.findElement(By.xpath("//input[@value='radio1']")).click();
		System.out.println(driver.findElements(By.xpath("//input[@name='radioButton']")).size());
		
        int count= driver.findElements(By.xpath("//input[@name='radioButton']")).size();
        
        for(int i=0;i<count;i++)
        {
        	String text= driver.findElements(By.xpath("//input[@name='radioButton']")).get(i).getAttribute("value");
        	if(text=="radio2")
        	{
        		driver.findElements(By.xpath("//input[@name='radioButton']")).get(i).click();
        	}
        }
        driver.close();
}}
