- It is set algebra complete. Hence following both code snippet should work.

  ```
  {[1],[2],[3]} intersect {[3],[4],[5]} -> {[3]}
  ```
  ```
  {[1],[2],[3]} union {[3],[4],[5]} -> {[1],[2],[3],[4],[5]}
  ```
- One should be able to assign a variable name to a set.

  ```
  a = {[1],[2],[3]};
  b = {[3],[4],[5]};
  result = a intersect b;
  result -> {[3]}
  ```

- Query syntax is
 
  ```
  nameOfParentSet[username#POVName:POVValue] -> {…}
  ```
  - ```nameOfParentSet``` must be iSee set and not just ordinary set. See iSee set.
  - If it is possible to ascertain ```POVName``` without providing ```username```, one can ommit ```username```.
  - It returns a set.
  - Alternative syntax could be following.
  
  ```
  nameOfParentSet@[username#POVName:POVValue]
  ```
  ```
  [username#POVName:POVValue]@nameOfParentSet
  ```
  ```
  FROM nameOfParentSet WHERE username#POVName:POVValue
  ```
  
- ```intersect```, ```union```, ```difference``` should be reserved words
- Should allow regex. e.g. 
  
  ```
  nameOfParentSet[username#POVName:*] -> {…}
  ```




- NOTE :  ```[username#POVName:POVValue]``` notation used also helps while we are categorizing/tagging ( defined as 'iSee'ing' ) objects. See 'Default notation for iSeeing' for more.


###### What is iSee set ?
- iSee set is one which supports various iSee operations upon itself. See Operations on iSee.