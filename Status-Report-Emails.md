## Solution 1 : add feature to current linkage

##### 1. Using API (linkage) retrieve value stored in Custom Field 'First Status Report Due' 

##### 2. use _strptime()_ to convert string to datetime and assign value to _dueDate_

##### 3. Use _timeBuffer_ to find the date the report should be sent (_sendDate_). 

##### 4. Set _todaysDate_ to the current date using _today()_ and use _replace()_ to set time portion to all 0's 

##### 5. If the _sendDate_ is equal to _todaysDate_ set the custom field 'report sent' to 'yes' (this will trigger email automation within portal) 

#### Concerns:

* Likely will still require someone to run/activate it (like the current linkage) (how could we activate by a login or something) 
* what about weekends (will there need a time buffer) 
* if a time buffer is used will also have to check if 'report sent' is already set to 'yes' (make sure buffer only checks past) 
* what if it is run multiple times in a day (above check should resolve this issue) 
* what about 'second' (this should probably be separate and then just have matching 'first report sent' and 'second report sent' custom fields)




