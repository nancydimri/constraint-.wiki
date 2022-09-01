# Constraint  
Constraint is the way to assign legal value to the random variables. Constraints help us to limit the randomness of the variable by specifying the range . The way to create valid test configuration is by the use of constraints .  
To enable the randomization we use rand() and randc() function. 
For using the constraint , first we need to assign the random variables by using the keyword rand or randc . After that declare the constraint statement.  
**Syntax**  
constraint  constraint_name{random_variable[range];}  


***
  The randomization is done in two ways .  
1. Random function system
2. Random Variables 


***
 

## 1.Random Function system**   
This system function is use to give the pseudorandom numbers .  These functions are used inside the "initial begin" block .There are generally two system functions used and these are -
|$urandom()|$random()|$urandom_range()|
|:---------|:---------|:---------------|
|Return 32 bit unsigned random number but the number remains same throughout the simulation unless we change the seed number . For the particular seed number again the random number is fixed and not change throughout the simulation .  | Returns 32 bit signed random number and same as $urandom() not change the value throughout the simulation unless the seed number changed  .| Returns the unsigned value for the given specified range and not change value throughout the simulation time .  Syntax - $random(max,min);|

 
Example -


***

## 2.Random Variables 
Generally, random variable is a variable whose value is unknown or a function that assigns values to each of an experiment's outcomes. 
The class variables which get random values on randomization are called random variables. 
 
**Purpose of random variables** 
When we do direct tests , we need some time to think about the possible conditions or scenarios for the test and there are possibility that we missed some test cases . To solve this random variable concept is introduced .  
In random variable , random values will generate which comes in that particular assigned range .  
_The drawback of random functions is , it cannot change the value throughout the simulation times ._ 


 To use, random variables, class variables need to be declared using the rand and randc type-modifier keywords.  
There is a slight difference between rand and randc is randc is cyclic in nature , it means it will gives the same value after completing the cycle but rand is non cyclic in nature . 



 


