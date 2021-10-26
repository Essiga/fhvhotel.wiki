Class attribute names should not start with `_` use the `this` keyword when necessary instead.

Everything should be in english!

Variable names:
thisIsAVariableName

Class names:
ThisIsAClassName

Method names:

thisIsAMethodName()

(See https://www.oracle.com/java/technologies/javase/codeconventions-namingconventions.html)

Html file names should be lower case and contain only letters, digits, and underscores.

Use speaking variable and function names. It's better to have longer names than unclear ones.

Use comments sparingly. The problem with comments is that often the code changes but the comment might not, it's better to have no comment than to have a wrong comment that might only confuse.

Use small methods --> Divide and Conquer
All the code within one method should be at the same level of abstraction

Try to keep as much `private` as possible
If possible avoid getters and setters

Always try to program towards interfaces. This way it's easy to change the implementation


Immer default constructor mit anlegen wenn zusätzlicher constructor angelegt wird (? still relevant ?)

Write code like this
``` Java
if () {
//code
}
```

Use this order within a class:

Attribute
Constructor
Getter/Setter
Methoden