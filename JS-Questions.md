1. Explain event delegation
2. Explain how this works in JavaScript
3. Explain how prototypal inheritance works
4. What do you think of AMD vs CommonJS?
5. Explain why the following doesn't work as an IIFE: function foo(){ }();.
6. What needs to be changed to properly make it an IIFE?
7. What's the difference between a variable that is: null, undefined or undeclared?
8. How would you go about checking for any of these states?
9. What is a closure, and how/why would you use one?
10. What's a typical use case for anonymous functions?
11. How do you organize your code? (module pattern, classical inheritance?)
12. What's the difference between host objects and native objects?
13. Difference between: function Person(){}, var person = Person(), and var person = new Person()?
14. What's the difference between .call and .apply?
15. Explain Function.prototype.bind.
16. When would you use document.write()?
17. What's the difference between feature detection, feature inference, and using the UA string?
18. Explain Ajax in as much detail as possible.
19. What are the advantages and disadvantages of using Ajax?
20. Explain how JSONP works (and how it's not really Ajax).
21. Have you ever used JavaScript templating?
22. If so, what libraries have you used?
23. Explain "hoisting".
24. Describe event bubbling.
25. What's the difference between an "attribute" and a "property"?
26. Why is extending built-in JavaScript objects not a good idea?
27. Difference between document load event and document DOMContentLoaded event?
28. What is the difference between == and ===?
29. Explain the same-origin policy with regards to JavaScript.
30. Make this work:
    duplicate([1,2,3,4,5]); // [1,2,3,4,5,1,2,3,4,5]
31. Why is it called a Ternary expression, what does the word "Ternary" indicate?
32. What is "use strict";? what are the advantages and disadvantages to using it?
33. Create a for loop that iterates up to 100 while outputting "fizz" at multiples of 3, "buzz" at multiples of 5 and "fizzbuzz" at multiples of 3 and 5
34. Why is it, in general, a good idea to leave the global scope of a website as-is and never touch it?
35. Why would you use something like the load event? Does this event have disadvantages? Do you know any alternatives, and why would you use those?
36. Explain what a single page app is and how to make one SEO-friendly.
37. What is the extent of your experience with Promises and/or their polyfills?
38. What are the pros and cons of using Promises instead of callbacks?
39. What are some of the advantages/disadvantages of writing JavaScript code in a language that compiles to JavaScript?
40. What tools and techniques do you use debugging JavaScript code?
41. What language constructions do you use for iterating over object properties and array items?
42. Explain the difference between mutable and immutable objects.
  * What is an example of an immutable object in JavaScript?
  * What are the pros and cons of immutability?
  * How can you achieve immutability in your own code?
43. Explain the difference between synchronous and asynchronous functions.
 * What is event loop?
44. What is the difference between call stack and task queue?
45. Explain the differences on the usage of foo between function foo() {} and var foo = function() {}

******_____

## JS Questions

1. Verify a prime number?
2. Find all prime factors of a number?
3. Get nth Fibonacci number?
4. Find the greatest common divisor of two numbers?
5. Remove duplicate members from an array?
6. Merge two sorted array?
7. Swap two numbers without using a temp variable?
8. Reverse a string in JavaScript?
9. Reverse words in a sentence?
10. Reverse words in place?
11. Find the first non repeating char in a string?
12. Remove duplicate characters from a sting?
13. Verify a word as palindrome?
14. Generate random between 5 to 7 by using defined function.
15. Find missing number from unsorted array of integers.
16. Check whether any two numbers in an array sums to a given number?
17. Find the largest sum of any two elements?
18. Total number of zeros from 1 upto n?
19. Match substring of a sting?
20. Create all permutation of a string?

***

### 1. check Prime
**Question**: How would you verify a prime number?

**Answer**: a prime number is only divisible by itself and 1. So, i will run a while loop and increase by 1. (look at the _Code example_: If you dont get it. this is not your cake. do learn javaScript basics and come back.)
    
    function isPrime(n){
      var divisor = 2;

      while (n > divisor){
        if(n % divisor == 0){
         return false; 
       }
       else
          divisor++;
      }
      return true;
    }

    > isPrime(137);
      = true
    > isPrime(237);
      = false
    
### 2. Prime Factors
**Question**: How could you find all prime factors of a number?

**Answer**: Run a while loop. start dividing by two and if not divisible increase divider until u r done.

    function primeFactors(n){
      var factors = [], 
          divisor = 2;
  
      while(n>2){
        if(n % divisor == 0){
           factors.push(divisor); 
          n= n/ divisor;
       }
        else{
         divisor++;
        }     
     }
     return factors;
     }

> primeFactors(69);
  = [3, 23] 

## JS Frameworks Questions

## Other Questions
