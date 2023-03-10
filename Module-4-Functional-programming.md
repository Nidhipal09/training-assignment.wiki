## Imperative programming- 
**how to do something.**   
eg-   
```java
for (let i = 0; i < arr.length; i++) {
     increment += arr[i];
}
```

or   
**For making a cup of tea-**     
1. Go to the kitchen.
2. If there is a kettle in the room, and it has enough water for a cup of tea, turn on the kettle.
3. If there is a kettle in the room, and it doesn't have enough water for a cup of tea, fill the kettle with enough water for a cup of tea, then turn on the kettle.
4. And so on

## Declarative programming- 
**what you want to do, without saying how.**      
eg-        
```java
SELECT * FROM customers
```

or    
**Ask the cook to make you a cup of tea (I don't care how you do it, just bring me some tea).**   

## Functional programming- 
A sub-paradigm from Declarative programming, affects the way we write functional code. It generally leads to less code, because JavaScript already has a lot of the in-built functions we commonly need. 

**Code is written once and changed many times.**   

_Imperative programming, due to familiarity is easier to write but difficult to read._             
_Functional programming, due to unfamiliarity is difficult to write but easier to read._

# What functional programming isn't?
Usage of the following functionalities is not encouraged.

### 1. Loops
        while
        do...while
        for
        for...of
        for...in
### 2. Variable declarations with var or let
### 3. Void functions
### 4. Object mutation (for example: o.x = 5;)
### 5. Array mutator methods
        copyWithin
        fill
        pop
        push
        reverse
        shift
        sort
        splice
        unshift
### 6. Map mutator methods
        clear
        delete
        set
### 7. Set mutator methods
        add
        clear
        delete

* _**Immutability & pure functions- easier to debug the program**_            
* _**Replacing procedural loops with functions- Increase the readability of the program**_


# Pure functions
A pure function must satisfy both of the following properties:

### 1. Referential transparency: 
The function always gives the same return value for the same arguments. This means that the function cannot depend on any mutable state.
### 2. Side-effect free: 
The function cannot cause any side effects. Side effects may include I/O (e.g., writing to the console or a log file), modifying a mutable object, reassigning a variable, etc.

```java
//pure
function multiply(a, b) {
  return a * b;
}
```

```java
let a=10;

// Impure because it relies on a mutable (reassignable) variable.
function add(b) {
  return a+b;
}

// Impure because it causes a side-effect by logging into the console.
function multiply(a, b) {
  console.log('Arguments: ', a, b);
  return a * b;
}
```

### benefits of pure functions:
1. They're easier to debug because they don't depend on mutable states.
2. The return value can be cached or "memoized" to avoid recomputing it in the future.


# Immutability

```java
const b=1;

function add(a) {
  return a+b;
}
```

**The JavaScript language provides the Object.freeze method to prevent an object from being mutated.**

```java
// CASE 1: The object is mutable and the variable can be reassigned.
let o1 = { foo: 'bar' };

// Mutate the object
o1.foo = 'something different';

// Reassign the variable
o1 = { message: "I'm a completely new object" };

//-------------------------------------------------------------------------------------

// CASE 2: The object is still mutable but the variable cannot be reassigned.
const o2 = { foo: 'baz' };

// Can still mutate the object
o2.foo = 'Something different, yet again';

// Cannot reassign the variable
// o2 = { message: 'I will cause an error if you uncomment me' }; // Error!

//-------------------------------------------------------------------------------------

// CASE 3: The object is immutable but the variable can be reassigned.
let o3 = Object.freeze({ foo: "Can't mutate me" });

// Cannot mutate the object
// o3.foo = 'Come on, uncomment me. I dare ya!'; // Error!

// Can still reassign the variable
o3 = { message: "I'm some other object, and I'm even mutable -- so take that!" };

//-------------------------------------------------------------------------------------

// CASE 4: The object is immutable and the variable cannot be reassigned. This is what we want!!!!!!!!
const o4 = Object.freeze({ foo: 'never going to change me' });

// Cannot mutate the object
// o4.foo = 'talk to the hand' // Error!

// Cannot reassign the variable
// o4 = { message: "ain't gonna happen, sorry" }; // Error
```

**Immutability on an array-**

```java
const a = Object.freeze([4, 5, 6]);

// Instead of: a.push(7, 8, 9);
const b = a.concat(7, 8, 9);

// Instead of: a.pop();
const c = a.slice(0, -1);

// Instead of: a.unshift(1, 2, 3);
const d = [1, 2, 3].concat(a);

// Instead of: a.shift();
const e = a.slice(1);

// Instead of: a.sort(myCompareFunction);
const f = R.sort(myCompareFunction, a); // R = Ramda

// Instead of: a.reverse();
const g = R.reverse(a); // R = Ramda
```

**Immutability on a map-**
```java
const map = new Map([
  [1, 'one'],
  [2, 'two'],
  [3, 'three']
]);

// Instead of: map.set(4, 'four');
const map2 = new Map([...map, [4, 'four']]);

// Instead of: map.delete(1);
const map3 = new Map([...map].filter(([key]) => key !== 1));

// Instead of: map.clear();
const map4 = new Map();
```

**If you need a performance boost, then consider using Immutable.js.**

# Function composition-

```java
function h(x) {
  return x + 1;
}

function g(x) {
  return x * x;
}

function f(x) {
  return x.toString();
}

// y = (f ∘ g ∘ h)(1)
const y = f(g(h(1)));
console.log(y); // '4'
```


# Recursion
no loops (for, for...of, for...in, while, do)

```java
function recursiveFactorial(n) {
  // Base case -- stop the recursion
  if (n === 0) {
    return 1; // 0! is defined to be 1.
  }
  return n * recursiveFactorial(n - 1);
}
```

# Higher-order functions
eg- filter, map, and reduce

```java
const vehicles = [
  { make: 'Honda', model: 'CR-V', type: 'suv', price: 24045 },
  { make: 'Honda', model: 'Accord', type: 'sedan', price: 22455 },
  { make: 'Mazda', model: 'Mazda 6', type: 'sedan', price: 24195 }
];

const averageSUVPrice = vehicles
  .filter(v => v.type === 'suv')
  .map(v => v.price)
  .reduce((sum, price, i, array) => sum + price / array.length, 0);

console.log(averageSUVPrice); // 33399
```

# Currying-
currying is the process of taking a function that accepts n arguments and turning it into n functions that each accept a single argument. The arity of a function is the number of arguments that it accepts. A function that accepts a single argument is unary, two arguments binary, three arguments ternary, and n arguments is n-ary. Therefore, we can define currying as the process of taking an n-ary function and turning it into n unary function. 

```java
function add(firstNum, secondNum){
	return firstNum + secondNum;
}

// Lets curry this function

function curryAdd(firstNum){
	return function(secondNum){
            return firstNum + secondNum;
    }
}

let add10 = curryAdd(10);
add10(2); // Returns 12
```

# Partial application- 
fixing a number of arguments to a function

```java
function buildUri (scheme, domain, path) {
  return `${scheme}://${domain}/${path}`
}
```

We call like this:

```
buildUri('https', 'twitter.com', 'favicon.ico')
```

This produces the string https://twitter.com/favicon.ico.

This is a handy function if you’re building lots of URLs. If you work mainly on the web, though, you’ll rarely use a scheme other than http or https:

```java
const twitterFavicon = buildUri('https', 'twitter.com', 'favicon.ico')
const googleHome = buildUri('https', 'google.com', '')
```

Note the commonality between these two lines: Both pass https as an initial argument. We’d prefer to cut out the repetition and write something more like:

```
const twitterFavicon = buildHttpsUri('twitter.com', 'favicon.ico')
```

