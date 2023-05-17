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
2. Write a Template Velocity, FreeMarker etc that take hydrated JSON(it can be easily manipulated and accessed using programming language-specific syntax and functions)input and write textual JSON output.
3. Write custom Java.

### Advantages
* Easy to use and understand.
* It minimize code change in java as it using transformations.
* Jolt is designed to be fast and efficient, It is optimized for handling large JSON data.
* Jolt have Active Community support.

### Drawbacks:
* JOLT can requires Large amounts of memory while transforming large JSON datasets so it is challenging for users working with systems with low memory capacity.
* More work for Garbage collector due to transformation.

### Alternatives

**Some other interesting JSON manipulation tools are:**

**jq:** JQ is written in C. It is a command-line for processing and transforming JSON data. It provides a simple, powerful, and flexible way to manipulate JSON data. It uses filter, map, and transform JSON data.

**JsonPath:** JSONPath is a query language for JSON data that allows you to extract data from JSON documents. It Extract data from JSON using XPATH like syntax. it uses a dot notation syntax to navigate through the JSON data and extract the required data.

**JsonSurfer:** JsonSurfer is a Java-based library that provides a simple way to extract data from JSON documents. It is built on top of Jackson, which is a popular Java-based JSON processing library. It is stream based so it can handle large JSON efficiently without consuming too much memory.

## Operations in JOLT:

JOLT contains the following types of operation also called Transformation:

* **shift**

* **default**

* **remove**

* **sort**

* **cardinality**

* **modify-default-beta**

* **modify-overwrite-beta**


* **Shift:** The shift operation is one of the most commonly used operations in Jolt. It allows to restructure JSON by shifting data from input tree to the output tree.

**Example of shift:**

input.json

```json
{
  "customer": {
    "name": "Kunal",
    "age": "23",
    "address": "Mukherjee Nagar,111",
    "state": "Madhya Pradesh",
    "number": "84545-23456"
  }
}
```

spec.json

```
[
  {
    "operation": "shift",
    "spec": {
      "customer": {
        "name": "customer.fullName",
        "age": "customer.age",
        "address": "customer.address.street",
        "state": "customer.address.state",
        "number": ["customer.phoneNumber", "customer.mobileNumber"]
      }
    }
  }
]
```

output.json

```json
{
  "customer" : {
    "fullName" : "Kunal",
    "age" : "23",
    "address" : {
      "street" : "Mukherjee Nagar,111",
      "state" : "Madhya Pradesh"
    },
    "phoneNumber" : "84545-23456",
    "mobileNumber" : "84545-23456"
  }
}
```
.dot notation is used to specify the path to the source and destination keys. The source key is specified on the left side of the colon, and the destination key is specified on the right side of the colon.


* **default operation:** default operation is used to add new fields or objects in a JSON if they don't already exist. It is useful when you want to ensure that a field is present in the output JSON, even if it is missing in the input.

**Example of default:**

Input.json

```json
{
  "customer": {
    "name": "Kunal",
    "age": 23
  }
}
```

spec.json

```
[
  {
    "operation": "default",
    "spec": {
      "customer": {
        "email": "kunalbhade2@gmail.com"
      }
    }
  }
]

```

output.json

```json
{
  "customer" : {
    "name" : "Kunal",
    "age" : 23,
    "email" : "kunalbhade2@gmail.com"
  }
}
```

* **remove:** It is used to remove fields or objects from a JSON. It is use in navigating the input JSON structure to the desired level and informing the field to be removed.

**Example of remove:**

input.json

```json
{
  "customer": {
    "name": "Kunal",
    "age": "23",
    "birthDate": "15/11/2001"
  }
}
```

spec.json

```
[
  {
    "operation": "remove",
    "spec": {
      "customer": {
        "birthDate": ""
      }
    }
  }
]
```

output.json

```json
{
  "customer" : {
    "name" : "Kunal",
    "age" : "23"
  }
}
```

* **sort:** sort is used to sort fields and objects in a JSON in alphabetical order. Only the fields and objects' names are ordered and not their values.

**Example of sort:**

input.json

```json
{
  "customer": {
    "name": "Kunal",
    "location": "Dewas"
  }
}
```

spec.json

```
[
  {
    "operation": "sort"
  }
]
```

output.json

```json
{
  "customer" : {
    "location" : "Dewas",
    "name" : "Kunal"
  }
}
```

* **cardinality:** It is used to transform simple fields and objects into lists of objects and vice-versa. we transform a list of objects to a simple field or object, only the first element of the list will be considered.

**Example of cardinality to convert object to list**

input.json

```json
{
  "products": {
    "name": "Mobile",
    "id": "123",
    "value": 2
  }
}
```

spec.json

```
[
  {
    "operation": "cardinality",
    "spec": {
      "products": "MANY"
    }
  }
]
```

output.json

```json
{
  "products" : [ {
    "name" : "Mobile",
    "id" : "123",
    "value" : 2
  } ]
}
```

**Example of cardinality to convert list object to object**

input.json

```json
{
  "products": [
    {
      "name": "Mobile",
      "id": "1A",
      "value": 3
    },
    {
      "name": "Computer",
      "id": "4B",
      "value": 2
    }
  ]
}
```

spec.json

```
[
  {
    "operation": "cardinality",
    "spec": {
      "products": "ONE"
    }
  }
]
```

output.json

```json
{
  "products" : {
    "name" : "Mobile",
    "id" : "1A",
    "value" : 3
  }
}
```

* **modify-default-beta:** The modify-default-beta operation is used to set a default value for a key if the key is not present in the JSON data.

**Example of modify-default-beta:**

input.json

```json
{
  "customer": [
    {
      "name": "Kunal",
      "age": 23
    },
    {
      "name": "Aman",
      "age": 2
    }
  ]
}
```

spec.json

```
[
  {
    "operation": "modify-default-beta",
    "spec": {
      "customer": {
        "*": {
          "location": "Indore"
        }
      }
    }
  }
]

```

output.json

```json
{
  "customer" : [ {
    "name" : "Kunal",
    "age" : 23,
    "location" : "Indore"
  }, {
    "name" : "Aman",
    "age" : 2,
    "location" : "Indore"
  } ]
}
```


* **modify-overwrite-beta:** The modify-overwrite-beta operation is used to modify the value of a key in the JSON data. If 1field exists it changes the Field value to new one.

**Example of modify-overwrite-beta**

input.json

```json
{
  "user": {
    "name": "Kunal",
    "age": 23
  }
}
```

spec.json

```
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "user": {
        "name": "Aman",
        "age": 20,
        "marks": 70
      }
    }
  }
]
```

output.json

```json
{
  "user" : {
    "name" : "Aman",
    "age" : 20,
    "marks" : 70
  }
}
```

**LHS AND RHS operations**

The LHS and RHS operations are used to specify the source and destination keys in the transformation specification.

LHS
The LHS operation is used to specify the source key in the transformation specification.

RHS
The RHS operation is used to specify the destination key in the transformation specification.

All the JSON content before : will be LHS and after : will be RHS.

One wildcard can have different functions depending on its use (LHS e RHS).


## Wildcards in JOLT

* Asterisk *
* Ampersand &
* At the rate @
* Hash #
* Pipe |
* Dollar $


### 1.Asterisk *

The * wildcard is used to match any key in the JSON data. In a json object which consists numbers of key-value pairs, the * wildcard will match all the keys. It works something like looping through all the keys.

**Usage:** LHS

**Operations:** shift, remove, cardinality, modify-default-beta and modify-overwrite-beta

**Example of * :**

input.json

```json
{
  "user": {
    "name": "Kunal",
    "phone": "181111",
    "email": "kunal@gmail.com",
    "location": "Dewas"
  }
}
```

spec.json

```
[
  {
    "operation": "shift",
    "spec": {
      "user": {
        "*": "user.&",
        "name": "user.Firstname"
      }
    }
  }
]

```

output.json


```json
{
  "user" : {
    "Firstname" : "Kunal",
    "phone" : "181111",
    "email" : "kunal@gmail.com",
    "location" : "Dewas"
  }
}

```


### 2. Ampersand &

It uses the content of what is declared in the LHS to compose the structure of the output JSON, without the need to make this content explicit in the transformation.

**Usage:** RHS

**Operation:** shift

**Example Of &**

input.json

```json
{
  "name": "Kunal",
  "email": "kunal2@email.com",
  "country": "India"
}
```

spec.json

```
[
  {
    "operation": "shift",
    "spec": {
      "name": "customer.&",
      "email": "customer.&"
    }
  }
]

```

output.json

```json
{
  "customer" : {
    "name" : "Kunal",
    "email" : "kunal2@email.com"
  }
}
```


### 3. At the rate @

References the value of a field or object contained in the input JSON

**Usage:** LHS and RHS

**Operations:** shift (LHS and RHS), modify-overwrite-beta (RHS) e modify-overwrite-beta (RHS).

input.json

```json
{
  "key": "code",
  "value": "123-ABC"
}
```

spec.json

```
[
  {
    "operation": "shift",
    "spec": {
      "value": "product.@(1,key)"
    }
  }
]

```

output.json

```json
{
  "product" : {
    "code" : "123-ABC"
  }
}
```

### 4. Hash #

If used in LHS, it has the function of entering values ​​manually in the output JSON.
In RHS, on the other hand, it is applicable only to create lists and has the function of grouping certain content of the input JSON within the list to be created.

**Usage:** LHS and RHS

**Operations:** shift

input.json


```json
{
  "products": [
    {
      "code": "PROD-A",
      "value": 10
    },
    {
      "code": "PROD-B",
      "value": 20
    }
  ]
}
```

spec.json

```
[
  {
    "operation": "shift",
    "spec": {
      "products": {
        "*": {
          "code": "products[#2].code",
          "value": "products[#2].value"
        }
      }
    }
  }
]
```

output.json

```json
{
  "products": [
    {
      "code": "PROD-A",
      "value": 10
    },
    {
      "code": "PROD-B",
      "value": 20
    }
  ]
}
```

### 5. Pipe |

It allows referencing multiple fields or objects of an input JSON so that, regardless of the name of the field or object, its value is allocated to the same destination in the output JSON.

**Usage:** LHS

**Operations:** shift

input.json

```json
{
  "user": [
    {
      "name": "Kunal",
      "email": "kunalbhade2@gmail.com"
    },
    {
      "fullName": "Gourav",
      "email": "gourav@gmail.com"
    }
  ]
}
```

spec.json

```
[
  {
    "operation": "shift",
    "spec": {
      "user": {
        "*": {
          "name|fullName": "user.name",
          "email": "user.email"
        }
      }
    }
  }
]
```

output.json

```json
{
  "user" : {
    "name" : [ "Kunal", "Gourav" ],
    "email" : [ "kunalbhade2@gmail.com", "gourav@gmail.com" ]
  }
}
```

### 6 Dollar $

References the name of a field or object contained in the input JSON to be used as the value of a field or object in the output JSON.

**Usage:** LHS

**Operation:** Shift

input.json

```json
{
  "customer": {
    "name": "kunal",
    "age": 23,
    "location": "Dewas"
  }
}
```

spec.json

```
[
  {
    "operation": "shift",
    "spec": {
      "customer": {
        "*": {
          "$": "customer[]"
        }
      }
    }
  }
]
```

output.json

```json
{
  "customer" : [ "name", "age", "location" ]
}
```