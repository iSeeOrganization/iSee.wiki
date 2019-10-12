### Background
- Let the entity pool be a text file with white space delimited words. Let the text file to be as follows.

```
  Crazy town folks decided a camp fire on blue moon night at river side square. All were invited and everybody were suppose to perform something and entertain rest. That's how a long night can pass along.
```
- Each word here is an entity.
- Each entity can be uniquely identified by their occurrence in the text file.
  - It can be said to be n'th word, where n'th word would be always unique.
    - e.g. 
    	- ```word(1)``` gives ```'Crazy'```
    	- ```word(2)``` returns ```'town'```
    	- ```word(3)``` yields ```'folks'``` 
    	- Note, here ```word``` to be thought as a function.
    - Or, simple notation could be 
    	- ```[1] -> 'Crazy'```
    	- ```[2] -> 'town'``` 
    	- ```[3] -> 'folks'```.
    	- Here ```->``` to be thought as a function/operation.
  - On a side note, it can also be the offset (no of characters/bytes after which the word occurs in the text file ) and not the occurrence.
  
- So with the function in place, defined enities are ```[1],[2],…[n]```.

- Root ```U``` would be ```{[1], [2], [3], ..., [n]}```

```
U = {[1], [2], [3], ..., [n]}
```
### Casting POVs

#### Casting POV with length of the word as criterion

- One of POV we cast initially is ```LengthOfWord```.
  - Since it has been casted by ```Samyak```, it can be also told to be ```Samyak#LengthOfWord```.
  - The ```LengthOfWord``` POV annonates words by its length.
  - ```[1]``` would be under sub U ```LengthOfWord:5```, ```[2]``` would be under sub U ```LengthOfWord:4``` so on and so forth.
   - Hence, ```LengthOfWord:5 -> {[1],[3],[11] ... }```, ```LengthOfWord:4 -> {[2],[6],[7],[9],[10]}```, so on and so forth.

##### As Diagram,

```
                      ______
                 ____/ [1]  \_____
           U =  /  [2]            \__
                \__        ... [n]   |  or simply {[1], [2], [3], ..., [n]}
                   \___[3]   _______/
                       \____/
                         |
                 ________|______________
                 |                     |
                 | Samyak#LengthOfWord |
                 |_____________________|
                         |
     ____________________|__________________________________________________
     |                |             |          |          |       ...      |
LengthOfWord:1  LengthOfWord:2      3          4          5                n
     |                |             |          |          |       ...      |
 {[5],...}       {[8],...}     {[16],...}    {...}      {...}            {...}

```
##### Querying 
- Now, let's say that we want to list all the word with length 1. We can write following query. See iSQL syntax for more.

	```
	U[Samyak#LengthOfWord:1] -> {[5],…}
	```
	or, after resolving ```[5]```
	
	```
	U[Samyak#LengthOfWord:1] -> {'a',…}
	```
- Also, if the iSeer is implicit it can be simply written as following.
 	```
 	U[LengthOfWord:1] -> {[5],…}
 	```
- Please note,

 	```
	U[*#*:*] -> {[1],[2],[3]…,[n]} 
	```
	i.e. ```U[*#*:*]``` is  root ```U```.
	

#### Casting POV with vowelness of first letter as criterion
- Let's cast upon another POV. This POV annonate the word if it start with vowel or not.

##### As Diagram,

```
                                 ______
                            ____/ [1]  \_____
                      U =  /  [2]            \__
                           \__        ... [n]   |
                              \__ [3] _________/
                                 \__ /
                                    |
                        ____________|_________________
                        |                            |
                        | Samyak#isStartingWithVowel |
                        |____________________________|
                                    |
                   _________________|___________________
                  |                                    |
                 Yes                                   No
                  |                                    |
	   {[5],[12],[16],...}                {[1],[2],[3],[4],[6],[7],[8],...}

```
##### Querying
- Now, time for more complex query. We want to find out all the words that starts with vowel and length is 3.

  ```
  U[Samyak#LengthOfWord:3] intersect U[Samyak#isStartingWithVowel:Yes] -> {[16]}
  ```
- You should get ```{[16],…}```