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





## Wildcards-


### 1. Shift

If no input field matches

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









