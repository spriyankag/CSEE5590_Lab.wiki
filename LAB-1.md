
_**Program-1**_

_**Code Snippet**_

In this program, user has to enter the input for the password that needs to validated.
Used while loop to check all the if conditions. Using if and  else conditions, checked whether the password length is between 6 and 16, whether the password has atleast one lowercase, uppercase,special characters and digits between 0 and 9.
Loop breaks if the condition is false. If the conditions are false, the flag has been set to -1. If the condition is true, the flag has been set to 0.
If the flag = 0, Password has met all the specifications.
If the flag = -1, It does not met all or certain specifications

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-1%20Code%20Snippet.PNG)

Program-1 Output for correct password

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-1%20Output-1.PNG)

Program-1 output for incorrect password

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-1%20Output-2.PNG)

Program-2

After user enters the sentence, we split the sentence using "split" function. Calculated the length of the list and divided it by 2. If the remainder is equal to zero, sentence has 2 middle words else it has 1 middle word

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-2%20CodeSnippet%20-1.PNG)

To find the longest word in the sentence, we used sort function and sorted it in ascending order. Longest word will be the last word in the list

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-2%20CodeSnippet%20-2.PNG)

To reverse the sentence, user ": : -1" function to reverse the words in a list and joined all the words using join function.

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-2%20CodeSnippet%20-3.PNG)

Program-2 Output
![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-2%20Output.PNG)

Program-3

Created a list with random numbers. Created an empty tuple and an empty list. Used 3 for loops to add the adjacent digits.
Appended the digits into a tuple If the sum of the digits are zero
![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-3%20Code%20Snippet.PNG)

Program-3 Output

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-3%20Output.PNG)

Created 2 lists, one for python and the other for web students. Used "&" to find the common students in both the classes.
Used "^" operator to find the students that are not in common in both the classes
![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-4%20Code%20Snippet.PNG)

Program-4 Output

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-4%20Output.PNG)

Program-5

Created "Customer" and created a constructor with name, number of rooms required, number of people, date of arrival, number of days he stays as variables.
Also used a private member(encapsulation) in this class
![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-5%20CodeSnippet%20-1.PNG)

Created instance variable for the required classes

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-5%20CodeSnippet%20-10.PNG)

Written a logic to find departure date based on arrival date and number of days the person is staying.
![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-5%20CodeSnippet%20-2.PNG)

Created "Room selection" class as the parent class.
Written a logic for Price of ordinary room with tax. 

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-5%20CodeSnippet%20-3.PNG)


Price varies depends on number of people and number of rooms he selected.
![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-5%20CodeSnippet%20-4.PNG)


Created a child class "deluxe room" and inherited variables from parent class using super() method.
This class takes fixed price and tax from parent class and adds the price of deluxe room in this class



![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-5%20CodeSnippet%20-5.PNG)

Also used "polymorphism" for get_bed_price() method.

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-5%20CodeSnippet%20-6.PNG)

Created a child class "Luxury room" and inherited variables from parent class using super() method.
This class takes fixed price and tax from parent class and adds the price of luxury room in this class

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-5%20CodeSnippet%20-7.PNG)

Also used "polymorphism" for get_bed_price() method.

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-5%20CodeSnippet%20-8.PNG)

Created "booking information" class and used multiple inheritance in this class by inheriting variables and methods from all the above class.
![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-5%20CodeSnippet%20-9.PNG)

Program-5 Output
![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-5%20Output.PNG)

Program-6

Created a variable vector and passed random integer variables of size 15 and range from 0 to 20.
Used "bincount()" function "argsmax()" to find the most frequent element in the list

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-6%20Code%20Snippet.PNG)

Program-6 Output
![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-6%20Output.PNG)