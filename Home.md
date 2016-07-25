# Welcome to the UI-Developer-Interview-Questions wiki!

# Interview Questions

## HTML Questions
**What's the difference between full standards mode, almost standards mode and quirks mode?**

## CSS Questions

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
