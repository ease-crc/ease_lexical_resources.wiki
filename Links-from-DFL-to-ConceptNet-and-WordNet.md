DFL was built by first sifting through some knowledge contained in ConceptNet 5.8 and other knowledge sources. Although differences between DFL and its sources continue to accumulate as knowledge is added or corrected, it will be true that many DFL entities -- in particular, most "primary" entities, i.e. those referring to objects and events rather than their qualities or relations between them -- have a correspondent in ConceptNet. 

Further, many ConceptNet entities have external links to WordNet synsets, and therefore many DFL entities have links to WordNet synsets. This allows linking these entities to other knowledge graphs that use WordNet synsets or have links to such. Also, it gives DFL concepts some human-readable definitions.

To query for links and definitions attached to DFL entities, open a terminal, go to the src folder of your repository clone, and start a python instance.

Here's an example snippet that queries for the definition of dfl:aircraft.n.wn.artifact (note: you don't need the dfl: prefix, but you can use it when calling the getDefinitions function and it will work the same way).

```python
import dfl.wnlinks as wnl
print(wnl.getDefinitions("aircraft.n.wn.artifact"))
```

You would see this in response:

```
aircraft.n.wn.artifact:	02689427-n:	a vehicle that can fly


```

The response gives you also the WordNet synset id as well as a definition. If, for example, you wanted to know all that WordNet has to say about this synset you could send a get request to

[http://wordnet-rdf.princeton.edu/json/id/02689427-n](http://wordnet-rdf.princeton.edu/json/id/02689427-n)

Sometimes you want a quick, human readable overview of an entity, sometimes you might want the id(s) separated so some program can make easier use of them. There are several functions defined in dfl.wnlinks for this, which are described below. Feel free to play a bit with them in your python instance.

### getConceptNetName

Input: a DFL entity name\
Output: name of the corresponding entity in ConceptNet, if it exists\
Example:
```python
wnl.getConceptNetName('aircraft.n.wn.artifact')
# response: '/c/en/aircraft/n/wn/artifact'
```

### getDFLNamesForConceptNetName

Input: a ConceptNet entity name\
Output: a set of names of the corresponding entities in DFL, if any exist\
Example:
```python
wnl.getDFLNamesForConceptNetName('/c/en/aircraft/n/wn/artifact')
# response: {'aircraft.n.wn.artifact'}
```

### getDFLNamesForWordNetID

Input: a WordNet synset id\
Output: a set of names of the corresponding entities in DFL, if any exist\
Example:
```python
wnl.getDFLNamesForWordNetID('02689427-n')
# response: {'aircraft.n.wn.artifact'}
```

### getDefinitions

Input: a DFL entity name\
Output: a string describing in human readable form which synsets and definitions correspond to the DFL entity\
Example:
```python
wnl.getDefinitions("aircraft.n.wn.artifact")
#response: 'aircraft.n.wn.artifact:\t02689427-n:\ta vehicle that can fly\n'
```

### getWordNetSynsetsAndDefs

Input: a DFL entity name\
Output: a list of (synset id, definition) pairs\
Example:
```python
wnl.getWordNetSynsetsAndDefs("aircraft.n.wn.artifact")
#response: [('02689427-n', 'a vehicle that can fly')]
```

### whoIsDFLEntity

Input: a DFL entity name\
Output: a human-readable string listing the links from the DFL entity to ConceptNet entities and WordNet synsets\
Example:
```python
wnl.whoIsDFLEntity("aircraft.n.wn.artifact")
#response: 'ConceptNet 5.8:\t/c/en/aircraft/n/wn/artifact\nWordNet 3.1:\t02689427-n:\ta vehicle that can fly\n'
```
