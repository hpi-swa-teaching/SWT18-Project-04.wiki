# First drafts
Here is a good space for everyone to note some nice ideas they've got regarding the project.

## Catching minor typos
This is a test I wrote up, which compares an input string (aString) to an expected command, based upon the previous stringlenght - 1 letters of the input. This expected command is shortened to the length of the input string and both are compared. If they are alike enough the shortened expected command is saved in a collection. This could be used to catch spelling errors as they happen, thus allowing us to constantly monitor and change wrong spelling. It does however not work if there is a spelling error somewhere in the completed command, as then nothing will be expected based upon the wrongly spelled input and thus nothing can be expected afterwards.
```
|lastExpected shortEx aString  shortInput allExpected|
allExpected := OrderedCollection new.
aString := 'ifFl'.
shortInput := aString first: ((aString size) - 1).
lastExpected := OCompletionTable default entriesMatching: shortInput.
lastExpected do: [ :match |
	shortEx := match contents asString first: (aString size).
	((aString alike: shortEx) >= aString size) ifTrue:
		[allExpected add: shortEx]].
```
This examle will output this collection: `an OrderedCollection('ifFi' 'ifFa' 'ifFa')`