# Welcome to the UI-Developer-Interview-Questions wiki!

# Interview Questions

## HTML Questions
**What's the difference between full standards mode, almost standards mode and quirks mode?**
1. What does a doctype do?
2. What's the difference between full standards mode, almost standards mode and quirks mode?
3. What's the difference between HTML and XHTML?
4. Are there any problems with serving pages as application/xhtml+xml?
5. How do you serve a page with content in multiple languages?
6. What kind of things must you be wary of when design or developing for multilingual sites?
7. What are data- attributes good for?
8. Consider HTML5 as an open web platform. What are the building blocks of HTML5?
9. Describe the difference between a cookie, sessionStorage and localStorage.
10. Describe the difference between <script>, <script async> and <script defer>.
11. Why is it generally a good idea to position CSS <link>s between <head></head> and JS <script>s just before </body>? Do 13. you know any exceptions?
14. What is progressive rendering?
15. Have you used different HTML templating languages before?
16. What were some of the key goals and motivations for the HTML5 specification?
**Answer**: HTML5 was designed to replace both HTML 4, XHTML, and the HTML DOM Level 2.

Major goals of the HTML specification were to:

Deliver rich content (graphics, movies, etc.) without the need for additional plugins (e.g., Flash).
Provide better semantic support for web page structure through the introduction of new structural element tags.
Provide a stricter parsing standard to simplify error handling, ensure more consistent cross-browser behavior, and simplify backward compatibility with documents written to older standards.
Provide better cross-platform support (i.e., to work well whether running on a PC, Tablet, or Smartphone).

17. What are some of the key new features in HTML5?
**Answer**: 
Key new features of HTML5 include:

*Improved support for embedding graphics, audio, and video content via the new <canvas>, <audio>, and <video> tags.
*Extensions to the JavaScript API such as geolocation and drag-and-drop as well for storage and caching.
*Introduction of “web workers”.
*Several new semantic tags were also added to complement the structural logic of modern web applications. These include the <main>, <nav>, <article>, <section>, <header>, <footer>, and <aside> tags.
*New form controls, such as <calendar>, <date>, <time>, <email>, <url>, and <search>.

18. What are “web workers”?
**Answer**: [Web workers](http://www.w3schools.com/html/html5_webworkers.asp) at long last bring multi-threading to JavaScript.

A web worker is a script that runs in the background (i.e., in another thread) without the page needing to wait for it to complete. The user can continue to interact with the page while the web worker runs in the background. Workers utilize thread-like message passing to achieve parallelism.

19. 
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
