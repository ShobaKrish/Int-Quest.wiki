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

[123,132,45,678,92]=> [1231324567892]
list of non negative integer into single

5.anagram- check whether the given string is a anagram 
ex:tac,act


Logic

The following is the logic.

Convert both strings to character arrays.
Sort the character arrays in ascending/descending order, but use the same ordering on both of the character sets.
Create two strings out of the two sorted character set arrays.
Compare the strings.
If they are not equal, they are not Anagrams.