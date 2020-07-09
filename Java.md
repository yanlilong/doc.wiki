1. Arrays.asList with a single argument wastes memory and is less performant than Collections.singletonList
2. sort for Java list
Java List has a sort method to call `Collections.sort`
`default void sort(Comparator<? super E> c) {
 Collections.sort(this, c);}`