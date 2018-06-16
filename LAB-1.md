_**partner's wiki link :**_
https://github.com/khemasree/CSEE5590_Lab/wiki/Lab1

_**Program-1**_

_**Code Snippet**_

_**In this program, user has to enter the input for the password that needs to validated.**_
_**Used while loop to check all the if conditions. Using if and  else conditions, checked whether the password length is between 6 and 16, whether the password has atleast one lowercase, uppercase,special characters and digits between 0 and 9.**_
_**Loop breaks if the condition is false. If the conditions are false, the flag has been set to -1. If the condition is true, the flag has been set to 0.**_
_**If the flag = 0, Password has met all the specifications.**_
_**If the flag = -1, It does not met all or certain specifications**_

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-1%20Code%20Snippet.PNG)

_**Program-1 Output for correct password**_

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-1%20Output-1.PNG)

_**Program-1 output for incorrect password**_

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-1%20Output-2.PNG)

_**Program-2**_

_**After user enters the sentence, we split the sentence using "split" function. Calculated the length of the list and divided it by 2. If the remainder is equal to zero, sentence has 2 middle words else it has 1 middle word**_

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-2%20CodeSnippet%20-1.PNG)

_**To find the longest word in the sentence, we used sort function and sorted it in ascending order. Longest word will be the last word in the list**_

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-2%20CodeSnippet%20-2.PNG)

_**To reverse the sentence, user ": : -1" function to reverse the words in a list and joined all the words using join function.**_

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-2%20CodeSnippet%20-3.PNG)

_**Program-2 Output**_
![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-2%20Output.PNG)

_**Program-3**_

_**Created a list with random numbers. Created an empty tuple and an empty list. Used 3 for loops to add the adjacent digits.**_
_**Appended the digits into a tuple If the sum of the digits are zero**_
![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-3%20Code%20Snippet.PNG)

_**Program-3 Output**_

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-3%20Output.PNG)

_**Program-4**_

_**Created 2 lists, one for python and the other for web students. Used "&" to find the common students in both the classes.**_
_**Used "^" operator to find the students that are not in common in both the classes**_
![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-4%20Code%20Snippet.PNG)

_**Program-4 Output**_

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-4%20Output.PNG)

_**Program-5**_

_**Created "Customer" and created a constructor with name, number of rooms required, number of people, date of arrival, number of days he stays as variables.**_
_**Also used a private member(encapsulation) in this class**_
![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-5%20CodeSnippet%20-1.PNG)

_**Created instance variable for the required classes**_

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-5%20CodeSnippet%20-10.PNG)

_**Written a logic to find departure date based on arrival date and number of days the person is staying.**_
![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-5%20CodeSnippet%20-2.PNG)

_**Created "Room selection" class as the parent class.**_
_**Written a logic for Price of ordinary room with tax. **_

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-5%20CodeSnippet%20-3.PNG)


_**Price varies depends on number of people and number of rooms he selected.**_
![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-5%20CodeSnippet%20-4.PNG)


_**Created a child class "deluxe room" and inherited variables from parent class using super() method.**_
_**This class takes fixed price and tax from parent class and adds the price of deluxe room in this class**_



![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-5%20CodeSnippet%20-5.PNG)

_**Also used "polymorphism" for get_bed_price() method.**_

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-5%20CodeSnippet%20-6.PNG)

_**Created a child class "Luxury room" and inherited variables from parent class using super() method.**_
_**This class takes fixed price and tax from parent class and adds the price of luxury room in this class**_

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-5%20CodeSnippet%20-7.PNG)

_**Also used "polymorphism" for get_bed_price() method.**_

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-5%20CodeSnippet%20-8.PNG)

_**Created "booking information" class and used multiple inheritance in this class by inheriting variables and methods from all the above class.**_
![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-5%20CodeSnippet%20-9.PNG)

_**Program-5 Output**_
![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-5%20Output.PNG)

_**Program-6**_

_**Created a variable vector and passed random integer variables of size 15 and range from 0 to 20.**_
_**Used "bincount()" function "argsmax()" to find the most frequent element in the list**_

![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-6%20Code%20Snippet.PNG)

_**Program-6 Output**_
![](https://github.com/spriyankag/CSEE5590_Lab/blob/master/LAB-1/Documentation/Program-6%20Output.PNG)