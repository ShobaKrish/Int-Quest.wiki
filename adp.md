1.SQL query to identify duplicate rows:

select  ID ,count(id) from tabl group by id having count(id) > 1


2.Use of generic in real world
**Using int** 
class ListOperation  
    {  
        public static int Addition()  
        {  
            List<int> list = new List<int>();  
            list.Add(5);  
            list.Add(9);  
            int result = 0;  
            foreach (int value in list)  
            {  
                result += value;  
            }  
            return result;  
        }  
    }  

**using object**
class Program
{
    static void Main(string[] args)
    {
        List<Address> addressList = new List<Address>();

        addressList.Add(new Address() { 
            Street = "Main Street",
            Zip = "1234"
        });
    }
}

public class Address
{
    public string Street { get; set; }

    public string Zip { get; set; }
}

3.Class diagram to create - ex survey onkey

4.bodmas rule

5. [123,132,45,678,92]=> [1231324567892]
list of non negative integer into single
value = value.Replace(",","");


**using string.join**
**convert int array to string array and replace comma with empty space**
int[] array = {1,2,3,4,5};

string ids = String.Join(",", array.Select(p=>p.ToString()).ToArray());

//output  = "1,2,3,4,5";

5.anagram- check whether the given string is a anagram 
ex:tac,act


Logic

The following is the logic.

Convert both strings to character arrays.
Sort the character arrays in ascending/descending order, but use the same ordering on both of the character sets.
Create two strings out of the two sorted character set arrays.
Compare the strings.
If they are not equal, they are not Anagrams.



class Program  
    {  
        static void Main(string[] args)  
        {  
           //Receive Words from User  
            Console.Write("Enter first word:");  
            string word1 = Console.ReadLine();  
            Console.Write("Enter second word:");  
            string word2 = Console.ReadLine();  
   
            //Add optional validation of input words if needed.  
            //.....  
   
            //step 1  
            char[] char1 = word1.ToLower().ToCharArray();  
            char[] char2 = word2.ToLower().ToCharArray();  
   
            //Step 2  
            Array.Sort(char1);  
            Array.Sort(char2);  
   
            //Step 3  
            string NewWord1 = new string(char1);  
            string NewWord2 = new string(char2);  
   
            //Step 4  
            //ToLower allows to compare the words in same case, in this case, lower case.  
            //ToUpper will also do exact same thing in this context  
            if (NewWord1 == NewWord2)  
            {  
                Console.WriteLine("Yes! Words \"{0}\" and \"{1}\" are Anagrams", word1, word2);  
            }  
            else  
            {  
                Console.WriteLine("No! Words \"{0}\" and \"{1}\" are not Anagrams", word1, word2);  
            }  
   
            //Hold Console screen alive to view the results.  
            Console.ReadLine();  
        }  
    }

https://www.geeksforgeeks.org/given-an-array-of-numbers-arrange-the-numbers-to-form-the-biggest-number/