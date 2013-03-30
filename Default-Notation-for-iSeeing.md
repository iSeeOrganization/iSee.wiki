##### Context
- It should be very easy to iSee entities i.e. to annonate them with ```POVName``` and ```POVValue``` pair. Also, it is just decent to expect that one should easily find if something has been iSee'd or not ? How, can we have simple way to annonate entities while we are iSeeing them is the question ?

##### Proposal
- Proposal is to use ```[```, ```]``` brackets as starting and ending boundries, respectively, for single annonation. Put ```POVName``` and ```POVValue``` with ```:``` delimiter inside the boundry, in that order. Thus single annotation would be  ```[POVName:POVValue]```. Albeit, we value the iSeer as well and one can prepend ```username``` of iSeer before ```POVName```. ```#``` can be used to delimit and distinguish ```username``` from ```[POVName:POVValue]```. An annotation along with username would be then ```[username#POVName:POVValue]```
- Why not just use ```#``` and do away with ```[```, ```]``` ? It would be then in congruence with (now) old habit of using hashtags a la Twitter. In this case annotation could be just ```#POVName:POVValue``` or ```username#POVName:POVValue```. This would work but then whitespace is used as delimiter and one can't have a ```POVName``` or ```POVValue``` with value consisting of white space. e.g ```city:San Francisco```. Well, one can always use ```_``` or ```-``` instead of ```Space```. Like what wikipedia does here at ```http://en.wikipedia.org/wiki/San_Francisco```. Guess, many other workarounds are possible.


##### Benefits
- If iSee annonations are kept to be simple strings it is easy to use it at almost every place e.g Twitter update. 
- It is also easy to just use adept to any existing system. e.g. file meta tagging when files are taught as entities or, any 'notes'/'description' field for any existing software system like ERPs, CRMs or whatever.- 

##### Example
- Say we have a set of URLs that we want to allow to be iSee'd upon.
- They are ...

```
http://www.google.com
http://www.slashdot.com
http://www.altavista.com
http://www.bing.com
http://www.yahoo.com
http://news.ycombinator.com
http://www.facebook.com
http://www.wolframalpha.com
http://www.reddit.com
```

- Let's cast a POV with a criterion as frequency of usage of this URL. Let, POVName be ```usage``` ( Yes, ```usageFrequency``` could have been more precise, but renaming would not be an issue. See more at 'Flexibility in iSee' ). This could help browser prioritize location bar suggestions - justification for it's applicability.
- For this criterion assume that the value range is only ```daily```,```weekly```, ```rarely```, though, this is certainly not restricted. See also, 'Flexibility in iSee'.
- Let's iSee those URLs, with ```usage``` in mind. It would look something like …

```
http://www.google.com [usage:daily]
http://www.slashdot.com [usage:daily]
http://www.altavista.com 
http://www.bing.com [usage:rarely]
http://www.yahoo.com [usage:rarely]
http://news.ycombinator.com [usage:weekly]
http://www.facebook.com [usage:daily]
http://www.wolframalpha.com
http://www.reddit.com
```

- Note that some of the entities are yet not annotated _which is fine_. See more at 'Flexibility in iSee'.
- Ideally, one should also add ```username```. In this usecase ```username``` can be much of significance for any further use as the value assigned are quite subjective and vary from user to user. After putting username the annotation can look like …

```
http://www.google.com [samyak#usage:daily]
http://www.slashdot.com [samyak#usage:daily]
http://www.altavista.com 
http://www.bing.com [samyak#usage:rarely]
http://www.yahoo.com [samyak#usage:rarely]
http://news.ycombinator.com [samyak#usage:weekly]
http://www.facebook.com [samyak#usage:daily]
http://www.wolframalpha.com
http://www.reddit.com
```
- While ```samyak``` is busy thinking about annonating other entities and possible introducing new POVs, ```ram``` has also started annonating. For now, he has taken cue from ```samyak```. He is using the same POV for annotations.

```
http://www.google.com [samyak#usage:daily][ram#usage:daily]
http://www.slashdot.com [samyak#usage:daily][ram#usage:rarely]
http://www.altavista.com 
http://www.bing.com [samyak#usage:rarely][ram#usage:rarely]
http://www.yahoo.com [samyak#usage:rarely][ram#usage:daily]
http://news.ycombinator.com [samyak#usage:weekly]
http://www.facebook.com [samyak#usage:daily][ram#usage:rarely]
http://www.wolframalpha.com[ram#usage:rarely]
http://www.reddit.com
```