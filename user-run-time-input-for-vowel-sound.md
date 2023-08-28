import java.util.Scanner;
class Member
{
	public static void main(String[] args)
	{
		Scanner er=new Scanner(System.in);
		char ch;
		System.out.println("Enter the any alphabet:");
		ch=er.next().charAt(0);
		
		switch(ch)
		{
			case 'a':
			System.out.println("this is vowel:"+ch);
			break;
			case 'e':
			System.out.println("this is vowel:"+ch);
			break;
			case 'i':
			System.out.println("this is vowel:"+ch);
			break;
			case 'o':
			System.out.println("this is vowel:"+ch);
			break;
			case 'u':
			System.out.println("this is vowel:"+ch);
			break;
			default :
			System.out.println("invalid choice...please try again leter...");
		}
		
		
	}
}