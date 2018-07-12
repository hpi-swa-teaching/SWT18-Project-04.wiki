## Keystroke handling
The keystroke handling and processing is only done in the ACController. It's methods 

```handleKeystrokeBefore: aKeyEvent editor: anEditor```

```handleControlEvent: aKeyEvent editor: anEditor```

```handleKeystrokeAfter: aKeyEvent editor: anEditor```

are always executed before and after each Keystroke is processed by the Squeak core. This does introduce the challenge, that oftentimes anything is screwed up and called by one of these methods you cannot type anything anymore.

## Controller -> Model communication
The controller talks to the model first. It defines the String for that the model should do its calculations by calling ``` narrowString: aString ``` on the model instance it has saved in ``` acmodel ``` before the Keystroke is handled by the system.

After it was handled the controller tells the model to do its calculations by calling its method ``` generateEntries ```