## JavaScript
[JS by crockford](https://www.crockford.com/javascript/)
[JS](https://developer.mozilla.org/en-US/docs/Web/JavaScript/A_re-introduction_to_JavaScript)
- Multi-paradigm - Object-oriented programming and functional programming
- Dynamic language - Run time check
- Case Sensitive
- Access the undeclared variable - [ReferenceError](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ReferenceError)
- var or let - default undefined declared but not assigned.
- Hoisting

## Types
- Number
- String
- Boolean
- Symbol
- Object
  - Array
  - Function
  - Date
  - RegEx
- Undefined
- Null

## Number
- Double-precision 64-bit format IEEE 754 values
```
0.1 + 0.2 == 0.30000000000000004;
```
## Boolean
- True
- False

## Strings
- Sequence of unicode char
- Sequences of UTF-16 code units
- Each code unit is represented by a 16-bit number
- Each Unicode character is represented by either 1 or 2 code units

```
'3' + 4 + 5;  // "345"
 3 + 4 + '5'; // "75"
```
## Objects

## Variables
- **let** - Block level variables
```
// myLetVariable is *not* visible out here

for (let myLetVariable = 0; myLetVariable < 5; myLetVariable++) {
  // myLetVariable is only visible in here
}

// myLetVariable is *not* visible out here
```
- **var** - most commonly used, available within the function
```
// myVarVariable *is* visible out here

for (var myVarVariable = 0; myVarVariable < 5; myVarVariable++) { 
  // myVarVariable is visible to the whole function 
} 

// myVarVariable *is* visible out here
```
- **const** - constant values can't change, block level

## Control structure
- if
- if else
- if else if
- while
- do while
- for
```
for (var i = 0; i < 5; i++) {
  // Will execute 5 times
}

for (let value of array) {
  // do something with value
}

for (let property in object) {
  // do something with object property
}
```
- switch

## Operators
- == - No type check (coercion)
```
123 == '123'; // true
1 == true; // true
```
- === - strict ype check
```
123 === '123'; // false
1 === true;    // false
```
- ternary operator
```
var allowed = (age > 18) ? 'yes' : 'no';
```
### Boolean operations
- AND - &&
- OR - ||
- NOT - !

### [Arithmetic Operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators#Arithmetic_operators)
- Addition - +
- Subtraction - -
- Multiplication - *
- Division - /
- Reminder - %
- Exponentiation - **

### [Math](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math)

### [Standard built-in Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects)

### [ASI](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Lexical_grammar#Automatic_semicolon_insertion)

### [HashBang Comment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Lexical_grammar#Hashbang_comments)
