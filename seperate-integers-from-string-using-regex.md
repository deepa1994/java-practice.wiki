package patterns;

import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class seperateintegersfromstringusingregex {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
	
		String input = "error 404 occuring";
		Pattern p = Pattern.compile("(\\d+)");
		Pattern p1 = Pattern.compile("([A-Za-z]+)");
		Matcher m = p.matcher(input);
		Matcher m1 = p1.matcher(input);
		while (m.find())
			System.out.println(m.group(1));
		while (m1.find())
			System.out.println(m1.group(1));
		
	}}