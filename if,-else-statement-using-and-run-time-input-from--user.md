import java.util.Scanner;
class Member
{
	public static void main(String[] args)
	{
		Scanner ar=new Scanner(System.in);
		char ch;
		System.out.println("Enter any char :");
		ch=ar.next().charAt(0);
		if(ch=='a')
		{
			System.out.println("this is vowel:"+ch);
		}
		else if(ch=='e')
		{
			System.out.println("this is vowel:"+ch);
		}
		else if(ch=='o')
		{
			System.out.println("this is vowel:"+ch);
			
		}
		else if(ch=='u')
		{
			System.out.println("this is vowel:"+ch);
		}
		else
		{
			System.out.println("Sorry this is not vowel...!!");
		}
		
	}
}