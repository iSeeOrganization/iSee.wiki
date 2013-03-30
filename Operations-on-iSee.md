NOTE : For now used Javascript code to illustrate. Feel free to imagine the syntax in your language.

##### Create iSee
```javascript
myiSee = new iSEE();
```
or
```javascript
myiSee = iSEE.create();
```

Once created following operations should be possible. This operations basically forms the API for iSee system.

1. ##### Define Entity Pool.
```javascript
myiSee.defineEnityPool();
```
	- Adding entity pool means what ?
		- iSee don't deal with real resources/entities. Instead, it deals with the links made to those entities. Even the final result set is not the real entities but only links to them.
		- However, defining an entity pool limits the kind of entities the iSee system is trying to deal. One can have all the possible URLs ( from entire WWW ) as entity list in which case all the possible entities that one can categorize/tag could be a webpage or a .pdf file or video or sound or JSON representaion. Basically any MIME type. Since, iSee system would be only dealing with URL/URIs we won't have to worry about the actual size of the entity. Simplest way to define an entity pool in this case would be.
				
		```javascript
		function resolve(str) {
			return str;
		}
		``` 
			 
		- As shown in above code while defining the entity pool, we provide a way for iSee system to return a link for a given unique string. If that link is actualized one is expected to get hands on the real entity. We can have simple mapper function which takes some string as argument and returns valid URL. e.g To make Youtube videos ( and only Youtube videos) our entity pool we can simply write a function as follwing 
		
		```javascript
		function resolve(str) {
			return 'http://www.youtube.com/watch?v=' + str;
		}
		``` 
		- Note, ```[]``` is resolving operator. ```[9bZkp7q19f0]``` would give you ```'http://www.youtube.com/watch?v=9bZkp7q19f0'```.

2. ##### Add root ```U```
 ```javascript
 myiSee.defineRoot(iSEE.creteEmptySet());
 ```

3. ##### Add an entity to root ```U```.
4. ##### Cast a ```POV``` with ```POVName```.
5. ##### Annotate/categorize/tag an entity under any ```POV``` of ```U``` and let it come under a sub ```U```.
6. ##### Operations for a given ```U```
	1. List all entities.
	2. List all ```POV```s.
	3. List all sub ```U```s.
	4. Give serialized representation of iSee under it.
	5. List all iSeers.
7. ##### Operations for given ```POV```
	1. List all sub ```U```s.
	2. Give it's iSeers. Name/id of user who created it.
	3. Tell if it is complete ```POV``` ? or stale ?
		- i.e., if all the entities of it's parent ```U``` has been categorized/tagged ? then it would be complete.
	4. Give list of entities already annotated/categorized/tagged.
	5. Give list of entities yet not annotated/categorized/tagged.