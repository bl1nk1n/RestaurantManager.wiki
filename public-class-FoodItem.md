#public class FoodItem  
##Overview  
Creates a new food object. It provides the variables every subclass of FoodItem should instantiate and the methods all FoodItem objects should use.
##Summary  
**Public Constructors**  

Stub | Description
---- | -----------
[FoodItem\(\)](#fooditem) | Creates a new food item and initializes every field to an empty value.

**Public Methods**  

Return | Stub | Description
------ | ---- | -----------
String | [getName\(\)](#string-getname) | Gets the name of the food item.
String | [getIngredients\(\)](#string-getingredients) | Gets the ingredients of the food item.
double | [getCost\(\)](#double-getcost) | Gets the cost of the food item.
String | [getNote\(\)](#string-getnote) | Gets the notes on the preparation of the food item.
void | [setNote\(String str\)](#void-setnotestring-str) | Sets the note to the specified string.
long | [getTimeOrdered\(\)](#long-gettimeordered) | Returns the time the food item was ordered.
void | [setTimeOrdered\(\)](#void-settimeordered) | Sets the time the food item was ordered.
long | [getTimeStartedCooking\(\)](#long-gettimestartedcooking) | Gets the time the food started cooking.
void | [setTimeStartedCooking\(\)](#void-settimestartedcooking) | Sets the time the food started cooking.
long | [getTimeFinishedCooking\(\)](#long-gettimefinishedcooking) | Gets the time the food finished cooking.
void | [setTimeFinishedCooking\(\)](#void-settimefinishedcooking) | Sets the time the food finished cooking.
long | [getTimeDelivered\(\)](#long-gettimedelivered) | Gets the time the food was delivered.
void | [setTimeDelivered\(\)](#void-settimedelivered) | Sets the time the food was delivered.
String | [toString\(\)](#string-tostring) | Returns the food item as a string.  

##Public Constructors  

***
###FoodItem\(\)  
Creates a new food item and initializes every field to an empty value.  
***  

##Public Methods

***
###String getName\(\)  
Gets the name of the food item.  

Return  
--Returns the name of the food item.
***  

***
###String getIngredients\(\)  
Gets the ingredients of the food item.  

Return  
--Returns the ingredients in the food item.  
***  

***
###double getCost\(\)  
Gets the cost of the food item.  

Return  
--Returns the cost of the food item.  
***  

***
###String getNote\(\)  
Gets the notes on the preparation of the food item.  

Return  
--Returns the note about preparation of the food item.  
***  

***
###void setNote\(String str\)  
Sets the note to the specified string.  

Parameters  
--**str**- The string to set the note field to.  
***  

***
###long getTimeOrdered\(\)  
Gets the time the food item was ordered.  

Return  
--Returns the time the food item was ordered.  
***  

***
###void setTimeOrdered\(\)  
Sets the time the food item was ordered.  
***  

***
###long getTimeStartedCooking\(\)  
Gets the time the food started cooking.  

Return  
--Returns the time the food started cooking.  
***  

***
###void setTimeStartedCooking\(\)  
Sets the time the food started cooking.  
***  

***
###long getTimeFinishedCooking\(\)  
Gets the time the food finished cooking.  

Return  
--Returns the time the food finished cooking.  
***  

***
###void setTimeFinishedCooking\(\)  
Sets the time the food finished cooking.  
***  

***
###long getTimeDelivered\(\)  
Gets the time the food was delivered.  

Return  
--Returns the time the food was delivered.  
***  

***
###void setTimeDelivered\(\)  
Sets the time the food was delivered.  
***  

***
###String toString\(\)  
Returns the food item as a string.  

Return  
--Returns the food's name, cost, ingredients, and notes.  
***  