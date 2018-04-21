# Related work in Squeak
Here all of the stuff we may have to take a closer look at is collected in order to be able to come back to it later if needed.
## The OCompletion packages
They handle the current auto-completion, we may end up implementing something quite similar, just while trying to correct wrong spelling.\
A good start is the **ECMenuMorph Class** which is the menu opened for the completion suggestions.\
**ECModel** seems to store the entries, meaning this contains the completion suggestions. The class used in the Worspace is the subclass **OModel**.\
The possible completions are saved in the **OCompletionTable default** for messages and **OCompletionTable classes** for classes.\
This is somehow magically filled, we **may want to subclass and use it**.
### Interface of OCompletionTable
The main message to call seems to be `entriesMatching: aString` Example:
```
OCompletionTable default entriesMatching: 'ifTr' 
{ODatedEntry(ifTrue:ifFalse:,selector) . ODatedEntry(ifTrue:,selector)}
```
```
OCompletionTable classes entriesMatching: 'Morp'  
{ODatedEntry(Morph,selector) . ODatedEntry(MorphicEvent,selector) . ODatedEntry(MorphicProject,selector)}
```
This way we can check every string on whether is is a selector/class or not, and complete it using the entries.