# Keystroke handling
The keystroke handling and processing is only done in the ACController. It's methods 

```handleKeystrokeBefore: aKeyEvent editor: anEditor```

```handleControlEvent: aKeyEvent editor: anEditor```

```handleKeystrokeAfter: aKeyEvent editor: anEditor```

are always executed before and after each Keystroke is processed by the Squeak core. This does introduce the challenge, that oftentimes anything is screwed up and called by one of these methods you cannot type anything anymore.