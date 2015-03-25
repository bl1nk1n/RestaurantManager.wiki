#public class FoodItem  
Author: Samuel Hentschel (samh95)  
Version: March 25, 2015  
##Overview  
Creates a new food object. It provides the variables every subclass of FoodItem should instantiate and the methods all FoodItem objects should use.
##Summary  
**Protected Fields**

Type | Name | Description
---- | ---- | -----------
String | [name](#string-name) | A field to hold the name of the FoodItem.
String | [ingredients](#string-ingredients) | A field to hold the ingredients in the FoodItem.
double | [cost](#double-cost) | A field to hold the cost of the FoodItem.

**Public Constructors**  

Stub | Description
---- | -----------
[FoodItem](#fooditem)\(\) | Creates a new FoodItem and initializes every field to an empty value.

**Public Methods**  

Return | Stub | Description
------ | ---- | -----------
String | [getName](#string-getname)\(\) | Gets the name of the FoodItem.
String | [getIngredients](#string-getingredients)\(\) | Gets the ingredients of the FoodItem.
double | [getCost](#double-getcost)\(\) | Gets the cost of the FoodItem.
String | [getNote](#string-getnote)\(\) | Gets the notes on the preparation of the FoodItem.
void | [setNote](#void-setnotestring-str)\(String str\) | Sets the note to the specified string.
long | [getTimeOrdered](#long-gettimeordered)\(\) | Returns the time the FoodItem was ordered.
void | [setTimeOrdered](#void-settimeordered)\(\) | Sets the time the FoodItem was ordered.
long | [getTimeStartedCooking](#long-gettimestartedcooking)\(\) | Gets the time the FoodItem started cooking.
void | [setTimeStartedCooking](#void-settimestartedcooking)\(\) | Sets the time the FoodItem started cooking.
long | [getTimeFinishedCooking](#long-gettimefinishedcooking)\(\) | Gets the time the FoodItem finished cooking.
void | [setTimeFinishedCooking](#void-settimefinishedcooking)\(\) | Sets the time the FoodItem finished cooking.
long | [getTimeDelivered](#long-gettimedelivered)\(\) | Gets the time the FoodItem was delivered.
void | [setTimeDelivered](#void-settimedelivered)\(\) | Sets the time the FoodItem was delivered.
String | [toString](#string-tostring)\(\) | Returns the FoodItem as a string.  

##Protected Fields  

***
###String name  
A field to hold the name of the FoodItem.  
***  

***
###String ingredients  
A field to hold the ingredients in the FoodItem.  
***  

***
###double cost  
A field to hold the cost of the FoodItem.  
***  

##Public Constructors  

***
###FoodItem\(\)  
Creates a new FoodItem and initializes every field to an empty value.  
***  

##Public Methods

***
###String getName\(\)  
Gets the name of the FoodItem.  

Return  
--Returns the name of the FoodItem.
***  

***
###String getIngredients\(\)  
Gets the ingredients of the FoodItem.  

Return  
--Returns the ingredients in the FoodItem.  
***  

***
###double getCost\(\)  
Gets the cost of the FoodItem.  

Return  
--Returns the cost of the FoodItem.  
***  

***
###String getNote\(\)  
Gets the notes on the preparation of the FoodItem.  

Return  
--Returns the note about preparation of the FoodItem.  
***  

***
###void setNote\(String str\)  
Sets the note to the specified string.  

Parameters  
--**str**- The string to set the note field to.  
***  

***
###long getTimeOrdered\(\)  
Gets the time the FoodItem was ordered.  

Return  
--Returns the time the FoodItem was ordered.  
***  

***
###void setTimeOrdered\(\)  
Sets the time the FoodItem was ordered.  
***  

***
###long getTimeStartedCooking\(\)  
Gets the time the FoodItem started cooking.  

Return  
--Returns the time the FoodItem started cooking.  
***  

***
###void setTimeStartedCooking\(\)  
Sets the time the FoodItem started cooking.  
***  

***
###long getTimeFinishedCooking\(\)  
Gets the time the FoodItem finished cooking.  

Return  
--Returns the time the FoodItem finished cooking.  
***  

***
###void setTimeFinishedCooking\(\)  
Sets the time the FoodItem finished cooking.  
***  

***
###long getTimeDelivered\(\)  
Gets the time the FoodItem was delivered.  

Return  
--Returns the time the FoodItem was delivered.  
***  

***
###void setTimeDelivered\(\)  
Sets the time the FoodItem was delivered.  
***  

***
###String toString\(\)  
Returns the FoodItem as a string.  

Return  
--Returns the food's name, cost, ingredients, and notes.  
***  