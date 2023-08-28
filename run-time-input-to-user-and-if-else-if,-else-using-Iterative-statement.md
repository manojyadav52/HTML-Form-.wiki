import java.util.Scanner;
class Member
{
	public static void main(String[] args)
	{
		Scanner er=new Scanner(System.in);
		int x,y,z;
		System.out.println("Enter the 1st number:");
		x=er.nextInt();
		System.out.println("Enter the 2nd number:");
		y=er.nextInt();
		
		System.out.println("Enter your choice:\n1.add\n2.sub\n3.multi\n4.devid");
		z=er.nextInt();
		if(z==1)
		{
			System.out.println("the sum of value is:"+(x+y));
		}
		else if(z==2)
		{
			System.out.println("the sub of value is:"+(x-y));
		}
		else if(z==3)
		{
			System.out.println("the multiliction of value is:"+(x*y));
		}
		else if(z==4)
		{
			System.out.println("the devided of value  is:"+(x/y));
		}
		else
		{
			System.out.println("invalid choice please try again leter....!!");
		}
	}
}