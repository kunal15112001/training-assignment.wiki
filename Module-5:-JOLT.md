## JOLT

JOLT stands for **JsOn Language for Transform**. Jolt is Java Based, open-source JSON to JSON transformation library. It uses a specification to transform one JSON structure into another JSON structure. 
JSON to JSON transformations are helpful when we want to send data across applications that have different structures of data.

### JSON:

JSON stands for JavaScript Object Notation is a lightweight data-interchange format, text-based format for representing structured data based on JavaScript object syntax. It is commonly used for transmitting data in web applications but have different structures. JSON is language independent.

JSON data is made up of key-value pairs, which are enclosed in curly braces and separated by commas. The keys are strings, and the values can be strings, numbers, Boolean values, arrays, or other JSON object.

JSON Representation:

```JSON
{
  "key" : "value"
}
```


**JSON Example**

```JSON
{
  "first_name" : "Sammy",
  "last_name" : "Shark",
  "location" : "Ocean",
  "online" : true,
  "followers" : 987 
}
```

### WHY JOLT?

* Easy-to-use JSON-to-JSON transformation: Jolt provides a simple way to transform one JSON structure into another, using a declarative JSON specification.

* Performance: Jolt is designed to be fast and efficient, making it suitable for use in high-performance applications.

* Compatibility: Jolt is compatible with a wide range of JSON data formats, making it easy to work with data from different sources