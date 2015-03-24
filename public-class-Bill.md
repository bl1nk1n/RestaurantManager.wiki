##public class  
#Bill
###Overview  
Creates a bill for the customer at the restaurant.
###Summary  
**Public Constructors**  
-[Bill\(FoodItem\[\] times\)](###Bill\(FoodItem\[\]-times\))   
--Creates a new bill object that holds all the data bout financial aspect of the meal.  

**Public Methods**  
-[double subtotal\(\)](###double-subtotal\(\))  
--Totals the cost of all the items eaten and drank.  
-[double total\(\)](###double-total\(\))  
--Totals the cost of subtotal with tax included.  
-[FoodItem\[\] getOrders\(\)](###FoodItem\[\]-getOrders\(\))  
--Gets all the orders that are being put on this bill.  
-[double getSubtotal\(\)](###double-getSubtotal\(\))  
--Gets the cost of just the food items consumed.  
-[double getTotal\(\)](###double-getTotal\(\))  
--Gets the cost of all food items consumed with tax included.  
-[String toString\(\)](###String-toString\(\))  
--Returns the bill as a string  


###Bill\(FoodItem\[\] items\)  
Creates a new bill object that holds all the data bout financial aspect of the meal.  
Parameters  
**items**    The list of food items which are to be included in this bill.

###double subtotal\(\)  
Totals the cost of all the items eaten and drank.  

###double total\(\)  
Totals the cost of subtotal with tax included.  

###FoodItem\[\]  getOrders\(\)  
Gets all the orders that are being put on this bill.  

###double getSubtotal\(\)  
Gets the cost of just the food items consumed.  

###double getTotal\(\)  
Gets the cost of all food items consumed with tax included.  

###String toString\(\)  
Returns the bill as a string.  