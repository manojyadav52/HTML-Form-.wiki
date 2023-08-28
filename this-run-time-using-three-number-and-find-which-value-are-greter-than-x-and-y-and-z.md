import java.util.Scanner;
class Hard
{
	public static void main(String[] args)
	{
		Scanner sr=new Scanner(System.in);
		int x,y,z;  //this is integer type of data ....hello programmer ;
		
		System.out.println("Enter the 1st number:");
		x=sr.nextInt();
		System.out.println("Enter the 2nd Number:");
		y=sr.nextInt();
		System.out.println("Enter the 3rd Number");
		z=sr.nextInt();
		//Compiler check this block and compile after check condition 
		if(x>y && x>z)
		{
			System.out.println("x is greater then y and z:");
		}
		else if(y>x && y>z)
		{
			System.out.println("y is greater then x and z");
		}
		else if(z>x && z>y)
		{
			System.out.println("z is greater than x and y");
		}
		else 
		{
			System.out.println("sorry please try agian leter...!!");
		}
	}
}