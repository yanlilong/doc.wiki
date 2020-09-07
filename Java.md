### 1. Arrays.asList with a single argument wastes memory and is less performant than Collections.singletonList

### 2. sort for Java list
Java List has a sort method to call `Collections.sort`
`default void sort(Comparator<? super E> c) {
 Collections.sort(this, c);}`

### 3.In which case use java Enum, in which case use a java class

Technically one could indeed view enums as a class with a bunch of typed constants, and this is in fact how enum constants are implemented internally. Using an enum however gives you useful methods (Enum javadoc) that you would otherwise have to implement yourself, such as Enum.valueOf.

### Difference between String.valueOf() and obj.toString()

According to the Java documentation, String.valueOf() returns:

    if the argument is null, then a string equal to "null"; otherwise, the value of obj.toString() is returned.

So there shouldn't really be a difference except for an additional method invocation.

Also, in the case of Object#toString, if the instance is null, a **NullPointerException** will be thrown, so arguably, it's **less safe**.

`public static void main(String args[]) {`
  
    `String str = null;`

    `System.out.println(String.valueOf(str));  // This will print a String equal to "null"`  
    
    `System.out.println(str.toString()); // This will throw a NullPointerException`
`}` 


 