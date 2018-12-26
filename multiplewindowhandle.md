package patterns;

import java.io.File;
import java.util.Set;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

public class multiplewindowhandle {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		File file =new File("./src/chromrdriver.exe");
		System.setProperty("Webdriver.chromedriver",file.getAbsolutePath() );
		WebDriver driver = new ChromeDriver();
		driver.get("https://www.naukri.com/");
		String parent=driver.getWindowHandle();//return type should be string as it is returning parent link.
		System.out.println("The parent window is"+parent);
		Set<String> child=driver.getWindowHandles();
		int count=child.size();
        System.out.println(count);
        for(String S:child)
        {
        	if(!parent.equalsIgnoreCase(S)){
        		driver.switchTo().window(S);
        		System.out.println("current child window is"+S);
        		driver.close();
        	}
        }
        
        	
        
	}

}
