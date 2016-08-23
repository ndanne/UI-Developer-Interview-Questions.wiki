**Q1. What is AngularJS?**

**Ans.** AngularJS is an open-source JavaScript framework developed by Google. It helps you to create single-page applications or one-page web applications that only require HTML, CSS, and JavaScript on the client side. It is based on MV-* pattern and allow you to build well structured, easily testable, and maintainable front-end applications.

AngularJS has changed the way to web development. It is not based on jQuery to perform its operations. In spite of using ASP.NET Web form, ASP.NET MVC, PHP, JSP, Ruby on Rails for web development, you can do your complete web development by using most powerful and adaptive JavaScript Framework AngularJS. There is no doubt, JavaScript frameworks like AngularJS, Ember etc. are the future of web development.

**Q2. Why to use AngularJS?**

**Ans.** There are following reasons to choose AngularJS as a web development framework:

1. It is based on MVC pattern which helps you to organize your web apps or web application properly.
2. It extends HTML by attaching directives to your HTML markup with new attributes or tags and expressions in order to define very powerful templates.
3. It also allows you to create your own directives, making reusable components that fill your needs and abstract your DOM manipulation logic.
4. It supports two-way data binding i.e. connects your HTML (views) to your JavaScript objects (models) seamlessly. In this way any change in model will update the view and vice versa without any DOM manipulation or event handling.
5. It encapsulates the behaviour of your application in controllers which are instantiated with the help of dependency injection.
6. It supports services that can be injected into your controllers to use some utility code to fulfil your need. For example, it provides $http service to communicate with REST service.
7. It supports dependency injection which helps you to test your angular app code very easily.
8. Also, AngularJS is mature community to help you. It has widely support over the internet.

**Q3. What are the advantages of AngularJS?**

**Ans.** There are following advantages of AngularJS:

**Data Binding** - AngularJS provides a powerful data binding mechanism to bind data to HTML elements by using scope.

**Customize & Extensible** - AngularJS is customized and extensible as per you requirement. You can create your own custom components like directives, services etc.

**Code Reusability** - AngularJS allows you to write code which can be reused. For example custom directive which you can reuse.

**Support** – AngularJS is mature community to help you. It has widely support over the internet. Also, AngularJS is supported by Google which gives it an advantage.

**Compatibility** - AngularJS is based on JavaScript which makes it easier to integrate with any other JavaScript library and runnable on browsers like IE, Opera, FF, Safari, Chrome etc.

**Testing** - AngularJS is designed to be testable so that you can test your AngularJS app components as easy as possible. It has dependency injection at its core, which makes it easy to test.

**Q4. What are AngularJS features?**

1. Modules
2. Directives
3. Templates
4. Scope
5. Expressions
6. Data Binding
7. MVC (Model, View & Controller)
8. Validations
9. Filters
10. Services
11. Routing
12. Dependency Injection
13. Testing

**Q5. How to apply validation in AngularJS?**

**Ans.** AngularJS provides you built-in validation directives to validate form client side. This makes your life pretty easy to handle client-side form validations without adding a lot of extra effort. AngularJS form validations are based on the HTML5 form validators.

**_AngularJS directives for form validation_**
Here is a list of AngularJS directive which can be applied on an input field to validate its value.

   &lt;input type="text" ng-model="{ string }" 
   [name="{ string }"] [ng-required="{ boolean }"] 
   [ng-minlength="{ number }"] [ng-maxlength="{ number }"] 
   [ng-pattern="{ string }"] [ng-change="{ string }"] &gt;

**Q21. What is difference between config() and run() method in AngularJS?**

**Ans. Configuration block** – This block is executed during the provider registration and configuration phase. Only providers and constants can be injected into configuration blocks. This block is used to inject module wise configuration settings to prevent accidental instantiation of services before they have been fully configured. This block is created using config() method.

    angular.module('myModule', []). 
    config(function (injectables) { // provider-injector 
    // This is an example of config block. 
    // You can have as many of these as you want. 
    // You can only inject Providers (not instances) 
    // into config blocks. 
    }). 
    run(function (injectables) { 
    // instance-injector 
    // This is an example of a run block. 
    // You can have as many of these as you want. 
    // You can only inject instances (not Providers) 
    // into run blocks 
    });

**Run block** – This block is executed after the configuration block. It is used to inject instances and constants. This block is created using run() method. This method is like as main method in C or C++.
The run block is a great place to put event handlers that need to be executed at the root level for the application. _For example_, authentication handlers.

**Q25. What are Filters in AngularJS?**

**Ans.** Filters are used to format data before displaying it to the user. They can be used in view templates, controllers, services and directives. There are some built-in filters provided by AngularJS like as Currency, Date, Number, OrderBy, Lowercase, Uppercase etc. You can also create your own filters.

**Filter Syntax**

   `{{ expression | filter}}`
   `{{ expression | filter1 | filter2 | ... }}`

**Filter Example**

    <script type="text/javascript>
     {{ 14 | currency }} //returns $14.00 
     {{ 1234 | number:2 }} //returns 1,234.00
    </script>

**Q34. What is auto bootstrap process in AngularJS?**

**Ans.** Angular initializes automatically upon DOMContentLoaded event or when the angular.js script is downloaded to the browser and the document.readyState is set to complete. At this point AngularJS looks for the **ng-app** directive which is the root of angular app compilation and tells about AngularJS part within DOM. When the **ng-app** directive is found then Angular will:

1. Load the module associated with the directive.
2. Create the application injector.
3. Compile the DOM starting from the ng-app root element.

This process is called auto-bootstrapping.
![bootstrap](http://www.dotnet-tricks.com/Content/images/angularjs/bootstrap.png)