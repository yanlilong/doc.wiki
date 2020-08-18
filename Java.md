1. Arrays.asList with a single argument wastes memory and is less performant than Collections.singletonList
2. sort for Java list
Java List has a sort method to call `Collections.sort`
`default void sort(Comparator<? super E> c) {
 Collections.sort(this, c);}`
3.
In which case use java Enum, in which case use a java class

Technically one could indeed view enums as a class with a bunch of typed constants, and this is in fact how enum constants are implemented internally. Using an enum however gives you useful methods (Enum javadoc) that you would otherwise have to implement yourself, such as Enum.valueOf.
 