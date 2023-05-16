## JOLT

JOLT stands for **JsOn Language for Transform**. Jolt is Java Based, open-source JSON to JSON transformation library. It uses a specification to transform one JSON structure into another JSON structure. It focuses on transforming the structure of your JSON data, not values.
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
  "first_name" : "KUNAL",
  "last_name" : "BHADE",
  "location" : "DEWAS",
  "online" : true,
  "followers" : 150
}
```

### WHY JOLT?

Code changes required to transform JSON into desired JSON structure.

Complex approach for JSON to JSON transform. 

**To Transform JSON to JSON, general approaches were:**

1. JSON -> XML -> XSLT or STX -> XML -> JSON 
2. Write a Template Velocity, FreeMarker etc that take hydrated JSON input and write textual JSON output.
3. Write custom Java.

### Advantages
* Easy to use and understand.
* Jolt is designed to be fast and efficient, making it suitable for use in high-performance applications. It is optimized for handling large JSON data.
* Jolt have Active Community support.

### Drawbacks:
* JOLT can require significant amounts of memory, particularly when transforming large JSON datasets or using complex transformation logic. This can be a challenge for users working with limited memory resources or running JOLT on systems with low memory capacity.


### Alternatives

**Some other interesting JSON manipulation tools are:**

**jq:** JQ is written in C language. It is a command line tool by **Stedolan** to extract data from JSON files.

**JsonPath:** Extract data from JSON using XPATH like syntax.

**JsonSurfer:** Streaming JsonPath processor dedicated to processing big and complicated JSON data.

**Operations in JOLT:**

* Shift: It copies data from input to the output tree.