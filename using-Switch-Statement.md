import java.util.Scanner;
class Member
{
	public static void main(String[] args)
	{
		Scanner ap=new Scanner(System.in);
		int x,y,z;
		System.out.println("Enter the 1st number:");
		x=ap.nextInt();
		System.out.println("Enter the 2nd number:");
		y=ap.nextInt();
		
		System.out.println("Enter your Choice:\n1.add\n2.sub\n3.multi\n4.devied");
		z=ap.nextInt();
		
		switch(z)
		{
			case 1:
			System.out.println("the add of value is:"+(x+y));
			break;
			case 2:
			System.out.println("the sub of value is:"+(x-y));
			break;
			case 3:
			System.out.println("the multi of value is:"+(x*y));
			break;
			case 4:
			System.out.println("the devied of value is:"+(x/y));
			break;
			default:
			System.out.println("Invalie choice ...please try again leter..!!");
			break;
		}
		
	}
}