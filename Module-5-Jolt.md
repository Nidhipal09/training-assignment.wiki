# JSON- JavaScript Object Notation
A text format for storing and transporting data
A lightweight data exchange format
language independent

_The JSON format is syntactically similar to the code for creating JavaScript objects._

eg- 
{
  "Influencers": [
    {
      "name": "Jaxon",
      "age": "42",
      "Works At": "Tech News"
    },
    {
      "name": "Miller",
      "age": "35",
      "Works At": "IT Day"
    }
  ]
}

# What is Jolt?
An **open-source JSON to JSON transformation library** written in **Java** developed by **Bazaarvoice**. 

* Provides a set of transforms, that can be "chained" together to form the overall JSON to JSON transform.
* Changes the **structure** of JSON data, **not specific values** 
* Consumes and produces "hydrated" (an object loaded with data) JSON: _in-memory tree of Maps, Lists, Strings_, etc. 
* A **declarative** rather than **imperative** transform.

## Data transformation from one format to another- without Jolt.
1. JSON -> XML -> XSLT or STX -> XML -> JSON
2. There is another approach where you work backward from the output format to the input, which is complex for any non-trivial transform. Eg, the structure of your template will be dictated by the output JSON format, and you will end up coding a parallel tree walk of the input data and the output format in your template. Jolt works forward from the input data to the output format, which is simpler and does the parallel tree walk for you.

## Alternatives to Jolt-
### 1. jq- 
command-line JSON processor
jq is written in portable **C**, and it has **zero runtime dependencies**. You can download a single binary, scp it to a faraway machine of the same type, and expect it to work.

### 2. JsonPath- 
Extract data from JSON using XPATH like syntax. Written in **Java**.

### 3. JsonSurfer- 
Streaming JsonPath processor dedicated to processing big and complicated JSON data. Written in **Java**. 

## Disadvantages of using Jolt-
1. Jolt is **not "stream" based**, so if you have a very large JSON document to transform, you need enough memory to hold it.
2. The transform process will create and discard a lot of objects, so the **garbage collector will have work to do**.
3. The working of Jolt involves **many Java dependencies**. In case, if there is any flaw in those dependencies, it would reflect in Jolt as well.
4. **Error messages are not displayed clearly** on Jolt Demp app.

### specification- 
[ 
  { 
    "operation": "", 
    "spec": { 
        
    } 
  } 
] 

where, **operation**- the type of transformation to be applied
**spec**- path of input data (tree structure as displayed in input) and output data (tree structure in the form of dot-notation)
_The "specification" for the transform is itself a JSON document with an array to allow chaining multiple operations in one go._

**LHS**- Left hand side
Refers to the left side of the transformation. All Json content before colon (:).
**RHS**- Right hand side
refers to the right side of the transformation. All Json content after colon (:).

{
  "rating": {
    "primary": {
     LHS- "value": 3 - RHS
    }
  }
}

## Operators-

1. Shift: copies data from input to the output tree
2. Default: applies default values to the tree.
3. Remove: removes data from the tree.
4. Sort: sorts the values. 
5. Cardinality: adjusts the cardinality of input data.
6. Modify-default-beta: modify-default-beta will assign a value to a field if it does not exist.
7. Modify-overwrite-beta: modify-overwrite-beta will overwrite any value even if the field already exists.

### 1. Shift
Navigate to the Json structure to the field or object we want to get value and then inform where this value should be placed in the output Json.

{
  "client": {
    "name": "Sample Client",
    "birthDate": "20/10/2001",
    "address": "Sample Client street, 123",
    "country": "United States",
    "number": "8888-8888"
  }
}

{
  "customer" : {
    "fullName" : "Sample Client",
    "address" : {
      "street" : "Sample Client street, 123",
      "country" : "United States"
    },
    "phoneNumber" : "8888-8888",
    "mobileNumber" : "8888-8888"
  }
}


[
  {
    "operation": "shift",
    "spec": {
      "client": {
        "name": "customer.fullName",
        "address": "customer.address.street",
        "country": "customer.address.country",
        "number": ["customer.phoneNumber", "customer.mobileNumber"]
      }
    }
  }
]

Note- 
* Through notation "." (dot), we are able to define levels in the new JSON that we want to create. 
* On this operation, only the fields that are manipulated in the transformation will be considered, so any data in the input JSON that is not used
  will be discarded.


_If no input field matches in the input mentioned in the specification_

{
  "a": "b"
}

[
  {
    "operation": "shift",
    "spec": {
      "a": "aa",
      "x": "xx"
    }
  }
]

{
  "aa" : "b"
}

2. Default

Its use consists in navigating the JSON structure to the desired level and inserting the field or object with its respective value.

{
  "costumer": {
    "name": "Costumer Default"
  }
}

{
  "customer": {
    "name": "Costumer Default",
    "birthDate": "01/01/1970"
  }
}

[  
  {
    "operation": "default",
    "spec": {
      "customer": {
        "birthDate": "01/01/1970"
      }
    }
  }
]



In case of the field declared in the transformation already exists in the input JSON, the transformation will have no effect.

create a new object

{
  "a": "b"
}

[
  {
    "operation": "default",
    "spec": {
      "p": {
        "x": "xx"
      }
    }
  }
]


{
  "a" : "b",
  "p" : {
    "x" : "xx"
  }
}

3. remove

Its use consists in navigating the input JSON structure to the desired level and inform the field to be removed.

{
  "customer": {
    "name": "Costumer Default",
    "birthDate": "01/01/1970"
  }
}

{
  "costumer": {
    "name": "Costumer Default"
  }
}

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

4. sort

sort fields and object in a JSON in alphabetical order.

{
  "employee": {
    "phone": "9 9999-9999",
    "name": "Employee Sort",
    "birthDate": "01/01/1980",
    "role": "JOLT Analyst"
  }
}

{
  "employee": {
    "birthDate": "01/01/1980",
    "name": "Employee Sort",
    "phone": "9 9999-9999",
    "role": "JOLT Analyst"
  }
}

[
  {
    "operation": "sort"
  }
]

5. cardinality

Used to transform simple fields and objects into lists objects and vice-versa.
when we transform a list object to a simples field or object, only the first element of the list will be considered.

{
  "products": {
    "name": "Product A",
    "id": "123-A",
    "value": 10
  }
}

{
  "products": [
    {
      "name": "Product A",
      "id": "123-A",
      "value": 10
    }
  ]
}

[
  {
    "operation": "cardinality",
    "spec": {
      "products": "MANY"
    }
  }
]

{
  "products": [
    {
      "name": "Product A",
      "id": "123-A",
      "value": 10
    },
    {
      "name": "Product B",
      "id": "456-B",
      "value": 20
    }
  ]
}

{
  "products": {
    "name": "Product A",
    "id": "123-A",
    "value": 10
  }
}


[
  {
    "operation": "cardinality",
    "spec": {
      "products": "ONE"
    }
  }
]

6. modify-default-beta

If the field already exists-
{
  "client": {
    "name": "Sample Client",
    "birthDate": "20/10/2001"
  }
}

[
  {
    "operation": "modify-default-beta",
    "spec": {
      "client": {
        "name": "client1"
      }
    }
  }
]


{
  "client" : {
    "name" : "Sample Client",
    "birthDate" : "20/10/2001"
  }
}

If the field doesn't exists-
{
  "client": {
    "name": "Sample Client",
    "birthDate": "20/10/2001"
  }
}

[
  {
    "operation": "modify-default-beta",
    "spec": {
      "client": {
        "city": "Indore"
      }
    }
  }
]

{
  "client" : {
    "name" : "Sample Client",
    "birthDate" : "20/10/2001",
    "city" : "Indore"
  }
}

7. modify-overwrite-beta 

If the field already exists

{
  "client": {
    "name": "Sample Client",
    "birthDate": "20/10/2001"
  }
}

[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "client": {
        "name": "client1"
      }
    }
  }
]


{
  "client" : {
    "name" : "client1",
    "birthDate" : "20/10/2001"
  }
}


If the field doesn't exists

{
  "client": {
    "name": "Sample Client",
    "birthDate": "20/10/2001"
  }
}

[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "client": {
        "city": "Indore"
      }
    }
  }
]


{
  "client" : {
    "name" : "Sample Client",
    "birthDate" : "20/10/2001",
    "city" : "Indore"
  }
}

Four different cases- 
----------------------------------------------------------------------------------
                            **modify-default-beta**    **modify-overwrite-beta**
**Field already exists**    No effect                    Field value gets changed
**Field doesn't exists**    New field added              New field added
----------------------------------------------------------------------------------

modify-overwrite-beta also allows us to apply functions to our JSON.
1. String- toLower, toUpper, concat, join, split, substring, trim, leftPad, rightPad
2. Number- min, max, abs, avg, intSum, doubleSum, longSum, intSubtract, doubleSubtract, longSubtract, divide, divideAndRound
3. Type- toInteger, toDouble, ,toLong, toBoolean, toString, recursivelySquashNulls
4. List- firstElement, lastElement, toList, sort

{
  "STRING": {
    "product": "Product A",
    "company": "company a",
    "value": "100",
    "measureWithSpaces": "  10 meters "
  },
  "NUMBER": {
    "array": [ 3, 5, 2, 7, 1 ],
    "negativeValue": -100,
    "positiveValue": 50
  },
  "TYPE": {
    "value": 10.5,
    "stringBoolean": "true",
    "objectWithNull": {
      "fielWithValue": "ABC",
      "nullField": null
    }
  },
  "LIST": {
    "array": [ "c", "t", "m", "a" ],
    "stringField": "123"
  }
}

[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "STRING": {
        "product": "=toLower(@(1,product))",
        "company": "=toUpper(@(1,company))",
        "product_company": "=concat(@(1,product),'_',@(1,company))",
        "joinProductCompany": "=join(' - ',@(1,product),@(1,company))",
        "splitProductCompany": "=split('[-]',@(1,joinProductCompany))",
        "substringProduct": "=substring(@(1,product),0,4)",
        "value": "=leftPad(@(1,value),6,'A')",
        "measure": "=trim(@(1,measureWithSpaces))"
      },
      "NUMBER": {
        "minArray": "=min(@(1,array))",
        "maxArray": "=max(@(1,array))",
        "absoluteValue": "=abs(@(1,negativeValue))",
        "averageArray": "=avg(@(1,array))",
        "sumArray": "=intSum(@(1,array))",
        "subtrArray": "=intSubtract(@(1,positiveValue), 20)",
        "division": "=divide(@(1,positiveValue),2)",
        "divisionRound": "=divideAndRound(3,@(1,positiveValue),3)"
      },
      "TYPE": {
        "integerValue": "=toInteger(@(1,value))",
        "booleano": "=toBoolean(@(1,stringBoolean))",
        "stringValue": "=toString(@(1,value))",
        "stringBoolean": "=size",
        "objectWithNull": "=recursivelySquashNulls"
      },
      "LIST": {
        "arrayFirstItem": "=firstElement(@(1,array))",
        "arrayLastItem": "=lastElement(@(1,array))",
        "arrayElement": "=elementAt(@(1,array),2)",
        "fieldToList": "=toList(@(1,stringField))",
        "orderedArray": "=sort(@(1,array))"
      }
    }
  }
]

{
  "STRING": {
    "product": "product a",
    "company": "COMPANY A",
    "value": "AAA100",
    "measureWithSpaces": "  10 meters ",
    "product_company": "product a_COMPANY A",
    "joinProductCompany": "product a - COMPANY A",
    "splitProductCompany": [
      "product a ",
      " COMPANY A"
    ],
    "substringProduct": "prod",
    "measure": "10 meters"
  },
  "NUMBER": {
    "array": [ 3, 5, 2, 7, 1 ],
    "negativeValue": -100,
    "positiveValue": 50,
    "minArray": 1,
    "maxArray": 7,
    "absoluteValue": 100,
    "averageArray": 3.6,
    "sumArray": 18,
    "subtrArray": 30,
    "division": 25,
    "divisionRound": 16.667
  },
  "TYPE": {
    "value": 10.5,
    "stringBoolean": 4,
    "objectWithNull": {
      "fielWithValue": "ABC"
    },
    "integerValue": 10,
    "booleano": true,
    "stringValue": "10.5"
  },
  "LIST": {
    "array": [
      "c",
      "t",
      "m",
      "a"
    ],
    "stringField": "123",
    "arrayFirstItem": "c",
    "arrayLastItem": "a",
    "fieldToList": [
      "123"
    ],
    "orderedArray": [ "a", "c", "m", "t" ]
  }
}


 







## Wildcards-











