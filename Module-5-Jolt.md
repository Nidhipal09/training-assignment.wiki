# JSON- JavaScript Object Notation
* A text format for storing and transporting data   
* A data exchange format  
* language independent  

_The JSON format is syntactically similar to the code for creating JavaScript objects._

eg- 
```json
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
```

# What is Jolt?
An **open-source JSON to JSON transformation library** written in **Java** developed by **Bazaarvoice**. 

* Provides a set of transforms, that can be "chained" together to form the overall JSON to JSON transform.
* Changes the **structure** of JSON data, **not specific values** 
* A **declarative** rather than an **imperative** transform.

## Data transformation from one format to another- without Jolt.
1. JSON -> XML -> XSLT or STX -> XML -> JSON

## Alternatives to Jolt-
### 1. jq 
A command-line JSON processor.   
jq is written in portable **C**, and it has **zero runtime dependencies**. You can download a single binary, scp it to a faraway machine of the same type, and expect it to work.

### 2. JsonPath 
Extract data from JSON using XPATH like syntax. Written in **Java**.

### 3. JsonSurfer 
Streaming JsonPath processor dedicated to processing big and complicated JSON data. Written in **Java**. 

## Disadvantages of using Jolt
1. Jolt is **not "stream" based**, so if you have a very large JSON document to transform, you need enough memory to hold it.
2. The transform process will create and discard a lot of objects, so the **garbage collector will have work to do**.
3. The working of Jolt involves **many Java dependencies**. In case, if there is any flaw in those dependencies, it would reflect in Jolt as well.
4. **Error messages are not descriptive** on Jolt Demo app.
5. No stable release.

### Specification
```json
[ 
  { 
    "operation": "", 
    "spec": { 
        
    } 
  } 
] 
```

Where, 
* **operation**- the type of transformation to be applied.   
* **spec**- path of input data (tree structure as displayed in input) and output data (tree structure in the form of dot-notation)    
* _The "specification" for the transform is itself a JSON document with an array to allow chaining multiple operations in one go._   

**LHS**- Left hand side   
Refers to the left side of the transformation. All Json content before colon (:).    
**RHS**- Right hand side   
refers to the right side of the transformation. All Json content after colon (:).    

```json
{
  "rating": {
    "primary": {
     LHS- "value": 3 - RHS
    }
  }
}
```

## Operations

1. Shift: copies data from input to the output tree.
2. Default: applies default values to the tree.
3. Remove: removes data from the tree.
4. Sort: sorts the values. 
5. Cardinality: adjusts the cardinality of input data.
6. Modify-default-beta: will assign a value to a field if it does not exist.
7. Modify-overwrite-beta: will overwrite any value even if the field already exists.

## Wildcards

1. &: uses the content of what is declared in the LHS to compose the structure of the output JSON.
2. *: References all fields and objects in a JSON without having to make their names explicit in the transformation.
3. @: References the value of a field or object in the input JSON.
4. $: References the name of a field or object contained in the input JSON to be used as the value of a field or object in the output JSON.
5. #: For LHS- enter values ​​manually in the output JSON. For RHS- to create lists. 
6. |: References multiple fields or objects of an input JSON.

### 1. shift
Navigate to the Json structure to the field or object we want to get value and then inform where this value should be placed in the output Json.

**1.1 If the specified fields exists**

```json
input 
{
  "student": {
    "name": "John doe",
    "birthDate": "20/10/2001",
    "address": "123 Main St",
    "city": "Anytown",
    "number": "555-1234"
  }
}
```

```json
output 
{
  "employee" : {
    "fullName" : "John doe",
    "address" : {
      "street" : "123 Main St",
      "city" : "Anytown"
    },
    "mobileNumber" : "555-1234",
    "phoneNumber" : "555-1234"
  }
}
```

```json
spec
[
  {
    "operation": "shift",
    "spec": {
      "student": {
        "name": "employee.fullName",
        "address": "employee.address.street",
        "city": "employee.address.city",
        "number": ["employee.mobileNumber", "employee.phoneNumber"]
      }
    }
  }
]
```

**Note-**     
* _Through the notation "." (dot), we are able to define levels in the new output JSON that we want to create._
* _In this operation, only the fields that are manipulated in the transformation will be considered, so any data in the input_
_JSON that is not used will be discarded. eg- birthDate_  
* _We are able to put the same value to multiple destinations with the help of an array. eg- "number" is put into two fields "mobileNumber" and "phoneNumber"._

**1.2 If the specified field doesn't exist**

```json
input 
{
  "client": {
    "name": "Sample Client"
  }
}
```

```json
output
{
  "fullName" : "Sample Client"
}
```

```json
spec
[
  {
    "operation": "shift",
    "spec": {
      "client": {
        "name": "fullName",
        "id": "client_id"
      }
    }
  }
]
```

**1.3 Playing with arrays**     
**1.3.1 Array in the input JSON- Array to Map**

Shift treats JSON arrays in the input data as Maps with numeric keys. So on transformation array gets converted to a map.

```json
input
{
  "a": [
    "p",
    "q"
  ]
}
```

```json
output
{
  "a_0" : "p",
  "a_1" : "q"
}
```

```json
spec
[
  {
    "operation": "shift",
    "spec": {
      "a": {
        "*": "&1_&"
      }
    }
  }
]
```

**1.3.2 Map to Array of Map**

```json
input
{
  "p": "x",
  "q": "y"
}
```

```json
output
{
  "R" : [ {
    "p" : "x"
  }, {
    "q" : "y"
  } ]
}
```

```json
spec
[
  {
    "operation": "shift",
    "spec": {
      "*": "R[].&"
    }
  }
]
```

another use- 
```json
input
{
  "p": "x",
  "q": "y"
}
```

```json
output
{
  "R" : [ null, null, {
    "p" : "x",
    "q" : "y"
  } ]
}
```

```json
spec
[
  {
    "operation": "shift",
    "spec": {
      "*": "R[2].&"
    }
  }
]
```

**1.3.3 Array in the spec to place the same value to multiple destinations**

```json
input
{
  "a": 10
}
```

```json
output
{
  "p" : 10,
  "q" : 10,
  "r" : 10
}
```

```json
spec
[
  {
    "operation": "shift",
    "spec": {
      "a": ["p", "q", "r"]
    }
  }
]
```

**1.3.4 Implicit Array creation- multiple fields are assigned the same value in the spec**

```json
input
{
  "a": 10,
  "b": 20
}
```

```json
output
{
  "p" : [ 10, 20 ]
}
```

```json
spec
[
  {
    "operation": "shift",
    "spec": {
      "a": "p",
      "b": "p"
    }
  }
]
```
  
### 2. default
Navigate the JSON structure to the desired level and insert a new field or object with its respective value.

**2.1 If the specified field doesn't exist- create a new field**

```json
input
{
  "customer": {
    "name": "John Smith"
  }
}
```

```json
output
{
  "customer": {
    "name": "John Smith",
    "birthDate": "01/01/1970"
  }
}
```

```json
spec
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
```

**2.2 If the specified object doesn't exist- create a new object**

```json
input
{
  "customer": {
    "name": "John Smith"
  }
}
```

```json
output
{
  "customer": {
    "name": "John Smith",
    "order" : {
      "id" : "90"
    }
  }
}
```

```json
spec
[  
  {
    "operation": "default",
    "spec": {
      "customer": {
        "order": {
          "id": "90"
        }
      }
    }
  }
]
```

**2.3 If the specified field already exists- no effect**

```json
input
{
  "customer": {
    "name": "John Smith"
  }
}
```

```json
output
{
  "customer": {
    "name": "John Smith"
  }
}
```

```json
spec
[  
  {
    "operation": "default",
    "spec": {
      "customer": {
        "name": "John Doe"
      }
    }
  }
]
```

### 3. remove

Navigate the input JSON structure to the desired level and inform the field to be removed.

```json
input
{
  "customer": {
    "name": "John Smith",
    "birthDate": "01/01/1970"
  }
}
```

```json
output
{
  "customer": {
    "name": "John Smith"
  }
}
```

```json
spec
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

### 4. sort

sort fields and objects in alphabetical order and on the basis of ASCII value.

**4.1 If only text keys are present**

```json
input
{
  "employee": {
    "phone": "9999-9999",
    "name": "John Smith",
    "birthDate": "01/01/1980",
    "role": "Data Analyst",
    "address": {
      "state": "CA",
      "city": "Anytown"
    }
  }
}
```

```json
output
{
  "employee" : {
    "address" : {
      "city" : "Anytown",
      "state" : "CA"
    },
    "birthDate" : "01/01/1980",
    "name" : "John Smith",
    "phone" : "9999-9999",
    "role" : "Data Analyst"
  }
}

```

```json
spec
[
  {
    "operation": "sort"
  }
]
```

**4.2 If only number keys are present**

```json
input
{
  "customer": {
    "1": "a",
    "2": "b",
    "11": "c",
    "20": "e",
    "112": "d"
  }
}
```

```json
output
{
  "customer" : {
    "1" : "a",
    "11" : "c",
    "112" : "d",
    "2" : "b",
    "20" : "e"
  }
}

```

```json
spec
[
  {
    "operation": "sort"
  }
]
```

**4.3 If both text and number keys are present**

```json
input
{
  "customer": {
    "1": "a",
    "2": "b",
    "11": "c",
    "id": "90",
    "name": "customer1"
  }
}
```

```json
output
{
  "customer" : {
    "1" : "a",
    "11" : "c",
    "2" : "b",
    "id" : "90",
    "name" : "customer1"
  }
}

```

```json
spec
[
  {
    "operation": "sort"
  }
]
```

**4.4 Presence of special characters (~,!,#,$,%,&,*,+,-,/) in the key- They are moved to the top**
```json
input
{
  "customer": {
    "1": "a",
    "~2": "c"
  }
}
```

```json
output
{
  "customer" : {
    "~2" : "c",
    "1" : "a"
  }
}

```

```json
spec
[
  {
    "operation": "sort"
  }
]
```

### 5. cardinality

Used to transform **simple fields and objects into lists objects and vice-versa**.         
When we transform a list object to a simple field or object, only the first element of the list will be considered.

**5.1 A single object to list**

```json
input
{
  "products": {
    "name": "Product A",
    "id": "123-A",
    "value": 10
  }
}
```

```json
output
{
  "products": [
    {
      "name": "Product A",
      "id": "123-A",
      "value": 10
    }
  ]
}

```

```json
spec
[
  {
    "operation": "cardinality",
    "spec": {
      "products": "MANY"
    }
  }
]
```

**5.2 List to a single object**

```json
input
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
```

```json
output
{
  "products": {
    "name": "Product A",
    "id": "123-A",
    "value": 10
  }
}

```

```json
spec
[
  {
    "operation": "cardinality",
    "spec": {
      "products": "ONE"
    }
  }
]
```

### 6. modify-default-beta

**6.1 If the field already exists-**

```json
input
{
  "client": {
    "name": "John Smith"
  }
}
```

```json
output
{
  "client" : {
    "name" : "John Smith"
  }
}
```

```json
spec
[
  {
    "operation": "modify-default-beta",
    "spec": {
      "client": {
        "name": "John Doe"
      }
    }
  }
]
```

**6.2 If the field doesn't exists-**

```json
input
{
  "client": {
    "name": "John Smith"
  }
}
```

```json
output
{
  "client" : {
    "name" : "John Smith",
    "country" : "USA"
  }
}
```

```json
spec
[
  {
    "operation": "modify-default-beta",
    "spec": {
      "client": {
        "country" : "USA"
      }
    }
  }
]
```

### 7. modify-overwrite-beta 

**7.1 If the field already exists**

```json
input
{
  "client": {
    "name": "John Smith"
  }
}
```

```json
output
{
  "client" : {
    "name" : "John Doe"
  }
}
```

```json
spec
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "client": {
        "name": "John Doe"
      }
    }
  }
]
```

**7.2 If the field doesn't exist**

```json
input
{
  "client": {
    "name": "John Smith"
  }
}
```

```json
output
{
  "client" : {
    "name" : "John Smith",
    "country" : "USA"
  }
}
```

```json
spec
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "client": {
        "country" : "USA"
      }
    }
  }
]
```

**Four different cases-**  
   
|                            | modify-default-beta | modify-overwrite-beta   |
|----------------------------|---------------------|-------------------------|
|Field already exists        | No effect           | Field value gets changed|
|Field doesn't exists        | New field added     | New field added         |


**modify-default-beta and modify-overwrite-beta also allows us to apply functions to our JSON**         
**1. String-** toLower, toUpper, concat, join, split, substring, trim, leftPad, rightPad, trim   
**2. List-** min, max, avg, intSum, firstElement, lastElement, elementAt, toList, sort    
**3. Number-** abs, intSum, doubleSum, longSum, intSubtract, doubleSubtract, longSubtract, divide, divideAndRound  
**3. Type-** toInteger, toDouble, toLong, toBoolean, toString,
**4. Object-** recursivelySquashNulls, squashNulls

#### String functions-

```json
input
{
  "product": "iPhone 14 Pro",
  "company": "APPLE",
  "address": "123 Main St, Anytown, CA",
  "anyValue": "123",
  "containsSpaces": "     223674   9939   "
}
```

```json
output
{
  "product" : "IPHONE 14 PRO",
  "company" : "apple",
  "address" : [ "123 Main St", "Anytown", "CA" ],
  "anyValue" : "123",
  "containsSpaces" : "     223674   9939   ",
  "productAndCompany1" : "IPHONE 14 PRO, apple",
  "productAndCompany2" : "IPHONE 14 PRO, apple",
  "companySubstring" : "ppl",
  "leftPaddedValue" : "999123",
  "rightPaddedValue" : "123999",
  "withoutSpaces" : "223674   9939"
}
```

```json
spec
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "product": "=toUpper(@(1,product))",
      "company": "=toLower(@(1,company))",
      "productAndCompany1": "=concat(@(1,product),', ', @(1,company))",
      "productAndCompany2": "=join(', ' , @(1,product), @(1,company))",
      "address": "=split(', ', @(1,address))",
      "companySubstring": "=substring(@(1,company), 1, 4)",
      "leftPaddedValue": "=leftPad(@(1,anyValue), 6, '9')",
      "rightPaddedValue": "=rightPad(@(1,anyValue), 6, '9')",
      "withoutSpaces": "=trim(@(1,containsSpaces))"
    }
  }
]
```

#### List functions-

```json
input
{
  "nums": [
    99,
    22,
    11,
    88
  ],
  "strings": [
    "c",
    "a"
  ],
  "x": 100
}
```

```json
output
{
  "nums" : [ 99, 22, 11, 88 ],
  "strings" : [ "c", "a" ],
  "x" : 100,
  "minElement" : 11,
  "maxElement" : 99,
  "arraySum" : 220,
  "arrayAvg" : 55.0,
  "arrayFirstElement" : 99,
  "arrayLastElement" : 88,
  "specificElement" : 11,
  "numsSortedArray" : [ 11, 22, 88, 99 ],
  "stringsSortedArray" : [ "a", "c" ],
  "fieldToList" : [ 100 ]
}
```

```json
spec
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "minElement": "=min(@(1,nums))",
      "maxElement": "=max(@(1,nums))",
      "arraySum": "=intSum(@(1,nums))",
      "arrayAvg": "=avg(@(1,nums))",
      "arrayFirstElement": "=firstElement(@(1,nums))",
      "arrayLastElement": "=lastElement(@(1,nums))",
      "specificElement": "=elementAt(2, @(1,nums))",
      "numsSortedArray": "=sort(@(1,nums))",
      "stringsSortedArray": "=sort(@(1,strings))",
      "fieldToList": "=toList(@(1,x))"
    }
  }
]
```

#### Number functions-

```json
input
{
  "a": 50,
  "b": -10
}
```

```json
output
{
  "a" : 50,
  "b" : 10,
  "sum" : 60,
  "difference" : 40,
  "division" : 5.0,
  "divideAndRound" : 16.67,
  "sum1" : 51,
  "sum2" : 51.9
}

```

```json
spec
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "b": "=abs(@(1,b))",
      "sum": "=intSum(@(1,a),@(1,b))",
      "sum1": "=intSum(@(1,a), 1.9)",
      "sum2": "=doubleSum(@(1,a), 1.9)",
      "difference": "=intSubtract(@(1,a), @(1,b))",
      "division": "=divide(@(1,a), @(1,b))",
      "divideAndRound": "=divideAndRound(2, @(1,a), 3)"
    }
  }
]
```

#### Type functions-

```json
input
{
  "a": "100",
  "b": 200,
  "c": "true",
  "d": "89.98",
  "e": 89.98
}
```

```json
output
{
  "a" : 100,
  "b" : "200",
  "c" : true,
  "d" : "89.98",
  "e" : 89.98,
  "x" : 100.0,
  "y" : 89,
  "z" : 89
}
```

```json
spec
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "a": "=toInteger(@(1,a))",
      "b": "=toString(@(1,b))",
      "c": "=toBoolean(@(1,c))",
      "x": "=toDouble(@(1,a))",
      "y": "=toInteger(@(1,d))",
      "z": "=toInteger(@(1,e))"
    }
  }
]
``` 

#### Object functions-

```json
input
{
  "a": {
    "p": "x",
    "q": null,
    "r": {
      "rp": "y",
      "rq": null
    }
  },
  "b": {
    "p": "x",
    "q": null,
    "r": {
      "rp": "y",
      "rq": null
    }
  }
}
```

```json
output
{
  "a" : {
    "p" : "x",
    "r" : {
      "rp" : "y"
    }
  },
  "b" : {
    "p" : "x",
    "r" : {
      "rp" : "y",
      "rq" : null
    }
  }
}
```

```json
spec
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "a": "=recursivelySquashNulls",
      "b": "=squashNulls"
    }
  }
]
```

## Wildcards
Using wildcards, you can leverage the fact that you know, not just the data and its immediate key, but the whole input path to that data.      

### 1. '&'
* Uses the content of what is declared in the LHS to compose the structure of the output JSON, without the need to make this content explicit in the transformation.

Usage: RHS   
Operation: shift  

```json
{
  "name": "Client Example",
  "email": "client-example@email.com"
}

{
  "client": {
    "name": "Client Example",
    "email": "client-example@email.com"
  }
}

[
  {
    "operation": "shift",
    "spec": {
      "name": "client.&",
      "email": "client.&"
    }
  }
]
```

* path lookup

```json
{
  "a": {
    "b": {
      "c": "x"
    }
  }
}

[
  {
    "operation": "shift",
    "spec": {
      "a": {
        "b": {
          "c": "&1" // &0- "c", &1- "b", &2- "a"
        }
      }
    }
  }
]

{
  "b" : "x"
}
```

* subkey lookup

```json
{
  "a-b-c": "x"
}  

[
  {
    "operation": "shift",
    "spec": {
      "a-*-*": "&(0,2)"
        // &(0,0) - "a-b-c"
        // &(0,1) - "b"
        // &(0,2) - "c"
    }
  }
]

{
  "c" : "x"
}
```



### 2. '*'
* References all fields and objects in a JSON without having to make their names explicit in the transformation.

Usage: LHS    
Operations: shift, remove, cardinality, modify-default-beta, modify-overwrite-beta  

```json
{
  "name": "Customer Example",
  "email": "cliente-exemplo@email.com",
  "document": "1234567890",
  "birthDate": "10/31/1990",
  "address": "Customer Example Street"
}

{
  "customer": {
    "name": "Customer Example",
    "email": "client-example@email.com",
    "document": "1234567890",
    "birthDate": "10/31/1990",
    "address": "Customer Example Street"
  }
}

[
  {
    "operation": "shift",
    "spec": {
      "*": "customer.&",
      "document": "customer.ssn"
    }
  }
]
```

* filters the specific prefixed keys

```json
{
  "customer": {
    "b": "y",
    "aa-": "xx",
    "a-b": "xy"
  }
}

[
  {
    "operation": "shift",
    "spec": {
      "customer": {
        "a*": "begins with a"
      }
    }
  }
]

{
  "begins with a" : [ "xx", "xy" ]
}
```

### 3. '@'
References the value of a field or object contained in the input JSON.

Usage: LHS or RHS   
Operations: shift (LHS e RHS), modify-overwrite-beta (RHS), modify-overwrite-beta (RHS)  

```json
{  
    "product": {    
        "code": "123-ABC"  
    }
}

{  
    "key": "code",  
    "value": "123-ABC"
}

[
  {
    "operation": "shift",
    "spec": {
      "value": "product.@(1,key)"
    }
  }
]
```

### 4. '$'
References the name of a field or object contained in the input JSON to be used as the value of a field or object in the output JSON.

Usage: LHS   
Operations: shift  

```json
{
  "product": {
    "name": "Product Example",
    "value": 10,
    "category": "CATEG-1",
    "weight": 25
  }
}

{
  "product": [
    "name",
    "value",
    "category",
    "weight"
  ]
}

[
  {
    "operation": "shift",
    "spec": {
      "product": {
        "*": {
          "$": "product[]"
        }
      }
    }
  }
]
```

### 5. '#'
If used in LHS, it has the function of entering values ​​manually in the output JSON.
In RHS, on the other hand, it is applicable only to create lists and has the function of grouping certain content of the input JSON within the list to be created.

Usage: LHS, RHS   
Operations: shift  

LHS-
```json
{
  "a": "true"
}

[
  {
    "operation": "shift",
    "spec": {
      "a": {
        "true": {
          "#enabled": "x.y"
        }
      }
    }
  }
]

{
  "x" : {
    "y" : "enabled"
  }
}

```

RHS-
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

{
  "products": [
    {
      "code": "PROD-A",
      "price": 10
    },
    {
      "code": "PROD-B",
      "price": 20
    }
  ]
}

[
  {
    "operation": "shift",
    "spec": {
      "products": {                      <- level 2 
        "*": {                           <- level 1    
          "code": "products[#2].&",      <- level 0

          "value": "products[#2].price"  <- level 0 
        }
      }
    }
  }
]
```

### 6. '|'
It allows referencing multiple fields or objects of an input JSON so that, regardless of the name of the field or object, its value is allocated to the same destination in the output JSON.

Usage: LHS   
Operations: shift  

```json
{
  "customer": {
    "fullName": "Customer Example",
    "email": "customer-example@email.com"
  }
}

{
  "customer": {
    "name": "Customer Example",
    "email": "customer-example@email.com"
  }
}

[
  {
    "operation": "shift",
    "spec": {
      "customer": {
        "fullName|customerName": "customer.name",
        "email": "customer.&"
      }
    }
  }
]
```

| WildCard | LHS                                                           | RHS                                                          | Operations                                                                                 |
| -------- | ------------------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `*`      | It is used to loop over an array of objects or map of objects | ❌                                                           | `shift`, `remove`, `cardinality`, `modify-default-beta`, `modify-overwrite-beta`,`default` |
| `$`      | It selects keys also used with `*` to match pattern           | ❌                                                           | `shift`                                                                                   |
| `&`      | It is  used to selecting subparts of a key when used with `*` | It is used to specify key name instead of explicitly writing | `shift`,`modify-default-beta`, `modify-overwrite-beta`                                     |
| `@`      | Select the key of each value when used with `*`               | Used to get value                                            | `shift` (LHS and RHS), `modify-overwrite-beta` (RHS) and `modify-overwrite-beta` (RHS).    |
| `#`      | Used to apply default value or constant value                 | only valid in the context of arrays                          | `shift`                                                                                    |
| `\|`     | Match multiple input keys                                     | ❌                                                           | `shift`                                                                                    |
















