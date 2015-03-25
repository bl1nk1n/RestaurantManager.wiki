#public class Bill
Author: Samuel Hentschel (samh95)  
Version: March 25, 2015  
##Overview  
Creates a bill for the customer at the restaurant.
##Summary  
**Public Constructors**  

Stub | Description
---- | -----------
[Bill](#billfooditem-items)\([FoodItem](public class FoodItem)\[\] items\) | Creates a new Bill object that holds all the data about the financial aspect of the meal.  

**Public Methods**  

Return | Stub | Description
------ | ---- | -----------
double | [subtotal](#double-subtotal)\(\) | Totals the cost of all the [FoodItems](public class FoodItem) in this Bill.  
double | [total](#double-total) | Totals the subtotal with tax included.  
FoodItem\[\] | [getOrders](#fooditem--getorders)\(\) | Gets all the orders that are being put on this Bill.  
double | [getSubtotal](#double-getsubtotal)\(\) |Gets the cost of just the [FoodItems](public class FoodItem) consumed.  
double | [getTotal](#double-gettotal)\(\) | Gets the cost of all [FoodItems](public class FoodItem) consumed with tax included.  
String | [toString](#string-tostring)\(\) | Returns the Bill as a string  

##Public Constructors

***
###Bill\([FoodItem](public class FoodItem)\[\] items\)  
Creates a new Bill object that holds all the data about the financial aspect of the meal. 

Parameters  
--**items**- The list of [FoodItems](public class FoodItem) which are to be included in this Bill.
***  

##Public Methods

***
###double subtotal\(\)  
Totals the cost of all the [FoodItems](public class FoodItem) in this Bill.  

Return  
--Returns the subtotal used by this Bill.   
***  

***
###double total\(\)  
Totals the subtotal with tax included.  

Return  
--Returns the total used by this Bill.  
***  

***
###[FoodItem](public class FoodItem)\[\]  getOrders\(\)  
Gets all the orders that are being put on this Bill.  

Return  
--Returns the array holding all the orders on this Bill.  
***  

***
###double getSubtotal\(\)  
Gets the cost of just the [FoodItems](public class FoodItem) consumed.  

Return  
--Returns the subtotal of the Bill.  
***  

***
###double getTotal\(\)  
Gets the cost of all [FoodItems](public class FoodItem) consumed with tax included.  

Return  
--Returns the total of the Bill.  
***  

***
###String toString\(\)  
Returns the bill as a string.  

Return  
--The Bill, showing each item and its cost.  Then showing the subtotal and total.  
***