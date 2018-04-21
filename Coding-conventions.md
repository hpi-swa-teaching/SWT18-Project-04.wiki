# Coding conventions

Our coding Conventions for the project go here.

## General
1. All of our Classes get the project-specific prefix AC (**A**uto**C**orrection)
2. Always use a specific message for constants used (thus avoid magic values)
3. Comment in english
4. Keep class comments up-to-date every time you modify the class
5. Always define two accessor messages per instance variable
6. Don't leave a free line in between message header and body.

## Coding style
1. A dot (**.**) ends every statement except for
* return statements `^ self`
* the last statement in a block, there the dot has to go after the bracket  `statement].`
2. There is no space in between the statement and the dot `statement.`
3. There is a space in between the return and the statement to be returned `^ statement`
4. Temporary variables should not be capitalized
5. Temporary variables should not have the same name as instance variables or messages
6. Temporary variables should only be used for one purpose
7. Messages taking blocks as argument should be written as follows:\
`ifTrue:[statement].`
```
ifTrue:[
   statement1.
   statement2].
```
8. Reciever should be seperated from message in a cascade
```
self
   message1;
   message2;
   yourself.
```
