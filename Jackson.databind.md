### Jackson databind
1. What is Jackson databind:
Jackson databind contains the general-purpose data-binding functionality and tree-model for Jackson Data Processor. It builds on Streaming API (stream parser/generator) package, and uses Jackson Annotations for configuration.
2. Use case for Jackson databind is json data-binding

While the original use case for Jackson was JSON data-binding, it can now be used for other data formats as well, as long as parser and generator implementations exist. Naming of classes uses word 'JSON' in many places even though there is no actual hard dependency to JSON format.

Usually Excetpion and error for common use:

* `com.fasterxml.jackson.databind.exc.InvalidDefinitionException: Cannot construct instance of `` (no Creators, like default construct, exist): cannot deserialize from Object value (no delegate- or property-based Creator)`


Serialization from java object to Json and Deserialization from Json to java Object

### ObjectMapping
ObjectMapping is a Mapper in the databind package of jackson.
This Mapper has the following  functionalities:
1. Mapping from Java object to Json with methods writeValue(), WriteValueAsString()...
2. Mapping fro Json to Java Object with Methods readValue()

Use Case:
