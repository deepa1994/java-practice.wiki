
package patterns;

public class Encapsulationexample {
private int Accountno;
private String Customername;
private String Typeofaccount;
private static int DepositedAmount;
private static int Tenuremonths;

	public int getDepositedAmount() {
	return DepositedAmount;
}

public void setDepositedAmount(int depositedAmount) {
	DepositedAmount = depositedAmount;
}

public int getTenuremonths() {
	return Tenuremonths;
}

public void setTenuremonths(int tenuremonths) {
	Tenuremonths = tenuremonths;
}

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		
		Encapsulationexample Bankdetails=new Encapsulationexample();
		Bankdetails.Accountno=87876;
		Bankdetails.Customername="Deepa";
		Bankdetails.Typeofaccount="Current Account";
		Bankdetails.DepositedAmount=10000;
		Bankdetails.Tenuremonths=12;
		
		if (Tenuremonths<12){
			System.out.println("Tenure months not yet completed");
			}
		else{
			int x=DepositedAmount*2;
			System.out.println("Deposited amount after tenure = " +x);
		}

	}

	public int getAccountno() {
		return Accountno;
	}

	public void setAccountno(int accountno) {
		Accountno = accountno;
	}

	public String getCustomername() {
		return Customername;
	}

	public void setCustomername(String customername) {
		Customername = customername;
	}

	public String getTypeofaccount() {
		return Typeofaccount;
	}

	public void setTypeofaccount(String typeofaccount) {
		Typeofaccount = typeofaccount;
	}

}
