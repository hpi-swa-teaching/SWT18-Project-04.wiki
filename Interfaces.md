## Keystroke handling
The keystroke handling and processing is only done in the ACController. It's methods 

```handleKeystrokeBefore: aKeyEvent editor: anEditor```

```handleControlEvent: aKeyEvent editor: anEditor```

```handleKeystrokeAfter: aKeyEvent editor: anEditor```

are always executed before and after each Keystroke is processed by the Squeak core. This does introduce the challenge, that oftentimes anything is screwed up and called by one of these methods you cannot type anything anymore.

## Context initialization
The ACContext is initialized before the keystroke is handled by the system. The controller calls its own method ``` initializeContextFor: anEditor ```. This Method will then create and initialize the context with a class (usually nil) source string (the text in the current editor) and a position using the creation-method ``` class: aClass source: aString position: anInteger ```. Afterwards the method ``` compute ``` is called on the newly created context to initiate the computation of all context-relevant information based on the source string.

## Controller -> Model communication
The controller talks to the model first. It defines the String for that the model should do its calculations by calling ``` narrowString: aString ``` on the model instance it has saved in ``` acmodel ``` before the Keystroke is handled by the system.

After it was handled the controller tells the model to do its calculations by calling its method ``` generateEntries ```

## Controller -> View communication
The controller opens the view (ACMenuMorph) multiple times due to legacy code taken from the OCompletion. First the menu is opened before the keystroke is handled by the system to ensure, that it is open to allow for handling after the keystroke went through the system. To open the menu the controller calls its own method ``` openMenuFor: anEditor ```. This Method first closes the existing menu for updating purposes. Afterwards it creates a new menu using the creation-method ``` controller: anACController position: anInteger ``` and sets its ``` model ``` to the ACModel instance the controller saved. Then the ``` open ``` method is called on the created ACMenuMorph which handles the displaying of the morph and its contents.

## Model -> Strategy communication
The model and strategy interaction is both-sided. First of all the model knows what lists or tables to provide if a strategy asks for one. This is executed when the method ``` getListofType: aSymbol ``` is called on the model instance any strategy has saved. 
