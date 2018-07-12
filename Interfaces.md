# Keystroke handling
The keystroke handling and processing is only done in the ACController. It's methods 

```handleKeystrokeBefore: aKeyEvent editor: anEditor```,

```handleControlEvent: aKeyEvent editor: anEditor``` and 

```handleKeystrokeAfter: aKeyEvent editor: anEditor```

are always executed before and after each Keystroke is processed by the Squeak core.