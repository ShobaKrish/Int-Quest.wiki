**Write Program to reverse a no?**
**Palindrome no and reverse no kinda same logic**
using System;

namespace Learn
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Enter a Number");
            int numb = int.Parse(Console.ReadLine());
            int reverse = 0;
            while (numb > 0)
            {
                int rem = numb % 10;
                reverse = (reverse * 10) + rem;
                numb = numb / 10;
               
            }
            Console.WriteLine("Reverse number={0}", reverse);
            Console.ReadLine();
        }
    }
}

Output
----------
Enter a Number
4567
Reverse number=7654


 Palindrome string 

static void Main(string[] args)  
{  
    string _inputstr, _reversestr = string.Empty;  
    Console.Write("Enter a string : ");  
    _inputstr = Console.ReadLine();  
    if (_inputstr != null)  
    {  
        for (int i = _inputstr.Length - 1; i >= 0; i--)  
        {  
            _reversestr += _inputstr[i].ToString();  
        }  
        if (_reversestr == _inputstr)  
        {  
            Console.WriteLine("String is Palindrome Input = {0} and Output= {1}", _inputstr, _reversestr);  
        }  
        else  
        {  
            Console.WriteLine("String is not Palindrome Input = {0} and Output= {1}", _inputstr, _reversestr);  
        }  
    }  
    Console.ReadLine();  
}  


**1.Reverse a srting :**
**1.1 Using the loop**

public static string Reverse(string stringToReverse )
{
char[] stringArray = stringToReverse.ToCharArray();
string reverse = String.Empty;
for(int i=stringArray.Length-1;i>=0;i--)
{
reverse += stringArray[i];
}
 
return reverse;
}

**1.2 Using Reverse method of array class( built -in function)**
public static string Reverse(string stringToReverse )
{
char[] stringArray = stringToReverse.ToCharArray();
string reverse = String.Empty;
 
Array.Reverse(stringArray);
 
return new string(stringArray);
}

**1.3 Using Linq(looping)**

public static string Reverse(string stringToReverse )
{
//calculate length of the string
 
int length=stringToReverse.Length-1;
 
//create character array of the size of the string
char[] reverseString = new char[length+1];
 
//loop through the original string and assign elements in reverse order
stringToReverse.ToCharArray().ToList().ForEach
(
x =>
{
reverseString[length] = x;
length=length - 1;
}
);
 
return new string(reverseString);
}

**1.4 Using Linq with built in **

private static void ReverseStringWithInbuiltMethod(string stringInput)  
 {       
            // using Linq  
  
    var resultstring = new string(stringInput.ToCharArray().Reverse().ToArray());  
    Console.WriteLine(resultstring);  
  
    Console.ReadLine();  
  
 }  