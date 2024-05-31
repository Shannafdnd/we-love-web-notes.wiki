NOTES:

Numbers
Though rarely used, you can convert a number to a string by calling the .toString() method

let answer = 42;
answer.toString(); //"42"
If you take a look at online documentation, you will often see String.prototype.toString(). Why is there a prototype? This is covered in-depth later in this course. For now, every time you see String.prototype.something(), it means there is a method something() that you can call on a String

NaN is often a sign that something is wrong with your code, most often you forgot to convert a string to a number. One of the most common cases is when an object property evaluates to undefined because of a typo and then it's used as if it was a valid number (more on that in later chapters as we learn about objects and object properties)

let str = "42";
Number.parseInt(str, 10); //42
The function name is called Number.parseInt(). Yes, including the Number. bit. This is because there's a global object called Number which contains a method called parseInt()

This Number.parseInt() method expects 2 parameters:

Number.parseInt(string, radix);
The radix is the base of the numerical system that you'd like to use. For most use cases the radix you'd like to use is 10 which represents the way we count numbers in our everyday lives. This system is called the decimal system (because we have 10 fingers, so we use the digits from 0 to 9)

Even though the radix is an optional parameter, you should not skip it. That's because it does not always default to 10. So make sure to always pass the radix as the 2nd parameter.

Number.parseInt(string, radix)

Make sure to always specify the radix to avoid unpleasant surprises

Number.parseInt("123abc", 10); // 123
Number.parseInt("5 meters", 10); // 5
Recap

Convert from string to number Number.parseInt(value, 10).

Number.parseInt() is the name of the function you're calling.
10 is the radix which you should specify.
Make sure to always specify the radix to avoid unpleasant surprises.
You can also use the remainder operator % which returns the division remainder. Here's an example:

8 % 2; // Division remainder is 0
7 % 2; // Division remainder is 1
While there are some other methods you could call on numbers, they are not very commonly used. What is commonly used, however, is the Math object which contains methods such as min(), max(), round(), etc

Chapter Recap

Convert from a number to a string: value.toString()


NaN stands for Not a Number

NaN is often a sign of a bug.
Convert from string to number Number.parseInt(value, 10).

Number.parseInt() is the name of the function you're calling.
10 is the radix which you should specify.
Make sure to always specify the radix to avoid unpleasant surprises.
The remainder operator (%) returns the division remainder between 2 numbers.
Strings I
You can create a string in JavaScript by using the double quotes (") or single quotes (')

Note that .length should not have () after it because it is a property (a value that has already been computed). Whereas .toLowerCase() is a method that requires the () because it's an action that you are performing

"Nice!".length;
 //5
let text = "Hello World";
text.length; // 11
.toLowerCase()

"BLUE".toLowerCase(); // "blue";
.toUpperCase()

"red".toUpperCase(); // "RED";
When solving challenges feel free to use console.log() to visualize a variable or expression. It will show up in the console tab.

Note that console.log() is NOT a replacement for return. You still have to return after the console.log.

Recap

You can create strings with " or '


.length is a property that gives you the length of a string

.toUpperCase() is a function that converts the string to upper case

.toLowerCase() is a function that converts the string to lower case
parentheses () on function calls are required. .length is a property that is already pre-computed; therefore, it does not need parentheses.

console.log(...) is used for debugging and is NOT a replacement for return.
You can access a specific character in a string by using the square brackets syntax []

You have to provide the index of the character that you'd like to access, starting from 0

If you'd like to debug your code and see the result of language[1] in the console, you have to console log it as follows:

console.log(language[1]);
You can also combine the character access with the .length property. So using the same language variable, here's how you get the second to last character from it:

const language = "JavaScript";

language[ language.length - 2 ]; // "p" because it's the second to last character from "JavaScript"
Note that language[ language.length ] will be undefined because character

const language = "JavaScript";
language.at(0); // "J"
language.at(1); // "a"
language.at(-1); // "t"
language.at(-2); // "p"
Since 2022, JavaScript now has a .at() method that reads the character at a certain index, which can also be negative.

Recap

Square brackets [index] are used to access a specific index from a string.
The index starts at 0. So the first character is index 0.
You can combine it with the length of a string to get another character in another position.
The .at() method allows you to read a character at an index (which can also be negative).
A substring is a part or a portion of a string. For example, "rain" is a substring of the string "brain" because you can get "rain" by taking the last 4 characters

substring(indexStart, indexEnd)

This means that when you call substring, you can give it 2 parameters, the first one for the indexStart and the second one for indexEnd

Let's take an example with a variable named language with a value JavaScript, and let's get the substring with indexStart of 1 and indexEnd of 4. This will return a string made up of all the characters from positions 1 to 3 because 4 is the first character that is ignored: Substring example

const language = "JavaScript";
language.substring(1, 4); //"ava"
The indexEnd parameter is optional, which means you can pass the indexStart and it'll assume the indexEnd to be the same as the string length. Here's an example:

language.substring(4); //"Script"
Do not use the .substr method as it's deprecated and works differently. Always use the .substring method.

Recap

A substring is a part or a portion of a string.

string.substring(indexStart, indexEnd) is used to return a portion of the string.

indexStart: the position of the first character you'd like to include.

indexEnd: the position of the first character you'd like to ignore.
the indexEnd argument is optional which means you can leave it out.
In JavaScript, the plus operator (+) will behave differently based on the types of values you use it with

However, you could also use the + to concatenate 2 strings together, which means merging them together into 1 string

"Hello" + "World" //"HelloWorld"
let prefix = "Mrs.";
let name = "Sam";
let string = prefix + " " + name; // "Mrs. Sam"
+= operator

let name = "Sam";
name = name + " Blue";
console.log(name); // "Sam Blue"
You can rewrite the name = name + in a shorter way using the += operator:

let name = "Sam";
name += " Blue";
console.log(name); // "Sam Blue"
Template strings, however, support interpolation and other nifty features

The only difference is that template strings start and end with a backtick ` character

`This is a template string`
let text = `This is a multiline
string that
just works!`
let language = "JavaScript";
`I am learning ${language}`; //"I am learning JavaScript";
Template strings support interpolation! This means you could write a variable in your string, and get its value. The syntax is straightforward, you wrap your variable name with a dollar sign and curly braces. Let's take an example where we have a variable language with a value of JavaScript

Chapter Recap

You can create strings with " or '.

.length is a property that gives you the length of a string.

.toUpperCase() is a function that converts the string to upper case.

.toLowerCase() is a function that converts the string to lower case.
parentheses () on function calls are required. .length is a property that is already pre-computed; therefore, it does not need parentheses.

console.log(...) is used for debugging and is NOT a replacement for return.
Square brackets [index] are used to access a specific index from a string.
The index starts at 0. So the first character is index 0.
You can combine it with the length of a string to get another character in another position.
The .at() method allows you to read a character at an index (which can also be negative).
A substring is a part or a portion of a string.

string.substring(indexStart, indexEnd) is used to return a portion of the string.

indexStart: the position of the first character you'd like to include.

indexEnd: the position of the first character you'd like to ignore.
the indexEnd argument is optional which means you can leave it out.
The + operator is used to add 2 numbers
The + operator is used to concatenate 2 strings
A template string is a string created with the backtick character: `

Template strings can span multiple lines
Template strings support interpolation with the ${variableName} syntax