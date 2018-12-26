package patterns;

import java.util.Scanner;

public class Stringanagrams {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
    int i,j,len,len1,len2,found,notfound;
    String S1;
    String S2;
    Scanner scan=new Scanner(System.in);
    System.out.println("enter the first string S1");
    S1=scan.nextLine();
    System.out.println("enter the second string s2");
    S2=scan.nextLine();
     len1=S1.length();
     len2=S2.length();
     if(len1==len2){
    	 len=len1;
    	 found=0;
    	 for(i=0;i<len;i++){
    		 for(j=0;j<len;j++){
    			 if(S1.charAt(i)== S2.charAt(j)){
    			 found=1;
    			
    		 }
    			 if(found==0){
    				 notfound=1;
    				 {
    					 if(notfound==1){
    						 System.out.println("The given string is not an anagram");
    					 }
    					 else{
    						 System.out.println("The given string is anagram");}{
    						 System.out.println(S1.charAt(i));
    						 System.out.println(S2.charAt(j));
    					 }
    				 }
    				 
    				 
    				 }
    			 }
    	 }
     }
    
    
	

}
}
