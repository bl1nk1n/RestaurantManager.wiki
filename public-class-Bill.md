#public class Bill
##Overview  
Creates a bill for the customer at the restaurant.
##Summary  
**Public Constructors**  

Stub | Description
---- | -----------
[Bill\(FoodItem\[\] items\)](#billfooditem-items) | Creates a new bill object that holds all the data about financial aspect of the meal.

**Public Methods**  

Return | Stub | Description
------ | ---- | -----------
double | [subtotal\(\)](#double-subtotal) | Totals the cost of all the items eaten and drank.  
double | [total\(\)](#double-total) | Totals the cost of subtotal with tax included.  
FoodItem\[\] | [getOrders\(\)](#fooditem--getorders) | Gets all the orders that are being put on this bill.  
double | [getSubtotal\(\)](#double-getsubtotal) | Gets the cost of just the food items consumed.  
double | [getTotal\(\)](#double-gettotal) | Gets the cost of all food items consumed with tax included.  
String | [toString\(\)](#string-tostring) | Returns the bill as a string  

##Public Constructors

***
###Bill\(FoodItem\[\] items\)  
Creates a new bill object that holds all the data bout financial aspect of the meal.  

Parameters  
--**items**- The list of food items which are to be included in this bill.  
***  

##Public Methods

***
###double subtotal\(\)  
Totals the cost of all the items eaten and drank.  

Return  
--Returns the subtotal of the bill.  
***  

***
###double total\(\)  
Totals the cost of subtotal with tax included.  

Return  
--Returns the total of the bill.  
***  

***
###FoodItem\[\]  getOrders\(\)  
Gets all the orders that are being put on this bill.  

Return  
--Returns the list of all orders made by the selected chairs.  
***  

***
###double getSubtotal\(\)  
Gets the cost of just the food items consumed.  

Return  
--Returns the total of the food items' cost.  
***  

***
###double getTotal\(\)  
Gets the cost of all food items consumed with tax included.  

Return  
--Returns the total of the bill including all items and tax.  
***  

***
###String toString\(\)  
Returns the bill as a string.  

Return  
--The bill, showing each item and its cost.  Then showing the subtotal and total.  
***