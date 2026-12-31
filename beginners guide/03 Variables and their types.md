# Variables and their types

Unlike Python where you can directly define variables like
```python
x = 123
```
where you can change the data type and their assigned value like
```python
x = 123
x = 456
print(x) # 456
```
```python
y = 789
y = "anyone here??"
print(y) # anyone here??
```
JavaScript let you use `let` and `const`
let us define them and understand with examples.

let: You should use `let` when you are unsure of value and want to change value later. Think of it like your signature which changes as you grow older or hand injuries.

const: Stands for "constant", it means the value you defined is not going to be changed later.
Think of it like your political vote. Once you voted a politician, you can't take your vote back or vote to someone else after voting.
let us understand both of them with actual examples.
let:
```javascript
let snake = "long";
snake = "small";
console.log(snake); // small
```
const:
```javascript 
const snake = "long";
console.log(snake); // long
```
Now if you try to change the variable later in a `const` like we do in a `let` situation
```javascript
const snake = "long";
console.log(snake)
snake = "small"; // it will throw an error
```
Note:
For typing words or paragraphs, you need to use strings `""` and for numbers you should not use strings and type directly for ex
```javascript
let icecream = 2;
```
