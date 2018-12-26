package patterns;

public class stringreverse {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		String Content ="Deepa";// string input
		String reverse = "";//result value must be initialized
		for(int i=Content.length()-1;i>=0;i--){//length()-1 method is used to calculate the string from -1 index and i-- is used to decrement the value from reverse
			System.out.println(reverse = reverse+Content.charAt(i));//Content.charAt(i)is used to get value of characters at each loop of i and reverse +Content.charAt(i)is used to concate the reversed output.
			
			
			
			
		}

	}

}
