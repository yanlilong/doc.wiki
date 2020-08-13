Spring boot deplyment
1. BOOT-INF folder
 Spring Boot application load form Boot-INF folder . Application classes should be placed in a nested BOOT-INF/classes directory. Dependencies should be placed in a nested BOOT-INF/lib directory.
2. The META-INF folder

 the home for the MANIFEST.MF file. This file contains meta data about the contents of the JAR. For example, there is an entry called Main-Class that specifies the name of the Java class with the static main() for executable JAR files.

Spring boot anotation:
@Value
This Annotation is used to inject a system propery, the property is configued in  application.proerties or application.yml