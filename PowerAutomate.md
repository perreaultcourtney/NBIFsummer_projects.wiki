## Functions   
* Can be used to assign/determine a value in an expression. 
> ex: _"accountName": "@parameters('customerName')"_   
(taken from reference guide, linked below) 
* syntax when writing functions within expressions (peak code)
>general: "@_functionName_(\<item\>)  

>nesting: "@_functionName_(_functionName2_(\<item\>))"    
\*\*output of _functionName2_(<item>) is the input of _functionName_\*\*    

>using reference from output: "@_functionName_(\<item\>)._propertyName_"    
\*\*output of _functionName_(<item>) has a property _propertyName_\**

* Symbols and functions:     

|Symbol/Function Name|Use/Purpose|Example|
|:------------------:|:---------:|:-----:|
|@|allows function within expression||
|?| returns null rather than thrrowing excep.|
|parameters()|get the value for a given key|parameters('refNumber') returns RIF_2015_004|


*** 
## Dynamic Content  

***  
## Trigger Conditions

* Using a flow logic element to determine a condition always creates a run. 
* Trigger conditions allow the Flow to determine if it should even run at all. 
* _Dynamic Content_ is not available for Trigger so must use expressions/functions. 
* The function must return a boolean value. 
* How to: 
> 1. select the three dots in the top right corner of the Trigger Card. 
> 2. select 'Settings'
> 3. select 'Trigger Conditions   
> \* to use more than one condition, select '+ Add' at the bottom.






*** 
## References
* Intro to Trigger Conditions (with example):    
https://www.timlinenterprises.com/microsoft-power-automate-flow-trigger-conditions/   
    
* Reference for Functions:   
https://docs.microsoft.com/en-us/azure/logic-apps/workflow-definition-language-functions-reference