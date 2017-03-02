Classie is a utility/helper class which is inspired by popular classie.js. It allows checking adding, removing and toggling of Style classes of a node.

[Note: It may hurt OOPS lingo]

To check styleclass(es) 
```java
Classie.has(node,"test"); // single style class
Classie.has(node,"magic","unicorn","test"); // multiple style classes
```


Classie can remove styleclass(es) by name or by regex pattern

```java
Classie.remove(node,"spider-man"); //by name
Classie.removeByPattern(node,".*-man"); //by pattern
```

