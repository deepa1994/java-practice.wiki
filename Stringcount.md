package patterns;

public class Stringcount {
public static void main(String[] args) {
 String Str="Deepa";//here String should not be taken as Array bcz in for each given string is taken as single index so using split method string is splitted into sub string and stored in array.
		System.out.println(Str);
		// TODO Auto-generated method stub
		int i=0;
		String splitmetod[]= Str.split("");
		String Compare="e";
		for(String  e:splitmetod){//for each loop is used to check each element
			if(e.equals(Compare)){
				i++;
				
			}
			else{
				System.out.println("No Such Element" +e);
			}
			System.out.println(i);
		}
		
		
		
			
		

	}

}
