

# Welcome to the UI-Developer-Interview-Questions wiki!

# Interview Questions

## HTML Questions
**What's the difference between full standards mode, almost standards mode and quirks mode?**
***
1. What does a *doctype* do?

2. What's the difference between full standards mode, almost standards mode and quirks mode?

3. What's the difference between HTML and XHTML?

4. Are there any problems with serving pages as *application/xhtml+xml*?

5. How do you serve a page with content in multiple languages?

6. What kind of things must you be wary of when design or developing for multilingual sites?

7. What are data- attributes good for?

8. Consider HTML5 as an open web platform. What are the building blocks of HTML5?

9. Describe the difference between a cookie, sessionStorage and localStorage.

    (or)

   What is HTML5 Web Storage? Explain localStorage and sessionStorage.

**Answer**:
With HTML5, web pages can store data locally within the user’s browser.

* Earlier, this was done with cookies. However, Web Storage is more secure and faster. The data is not included with every server request, but used ONLY when asked for.

* The data is stored in name/value pairs, and a web page can only access data stored by itself. Unlike cookies, the storage limit is far larger (at least 5MB) and information is never transferred to the server.

**The difference between localStorage and sessionStorage involves the lifetime and scope of the storage.**

* Data stored through localStorage is permanent: it does not expire and remains stored on the user’s computer until a web app deletes it or the user asks the browser to delete it. 
* SessionStorage has the same lifetime as the top-level window or browser tab in which the script that stored it is running. When the window or tab is permanently closed, any data stored through sessionStorage is deleted.

Both forms of storage are scoped to the document origin so that documents with different origins will never share the stored objects. But sessionStorage is also scoped on a per-window basis. If a user has two browser tabs displaying documents from the same origin, those two tabs have separate sessionStorage data: the scripts running in one tab cannot read or overwrite the data written by scripts in the other tab, even if both tabs are visiting exactly the same page and are running exactly the same scripts.

10. Describe the difference between &lt;script&gt;,&lt;script async&gt; and &lt;script defer&gt;.

11. Why is it generally a good idea to position CSS &lt;link&gt;s between &lt;head&gt;&lt;/head&gt; and JS &lt;script&gt;s just before &lt;/body&gt; ? Do you know any exceptions?

12. What is progressive rendering?

13. Have you used different HTML templating languages before?

14. What were some of the key goals and motivations for the HTML5 specification?

**Answer**: HTML5 was designed to replace both HTML 4, XHTML, and the HTML DOM Level 2.

Major goals of the HTML specification were to:

Deliver rich content (graphics, movies, etc.) without the need for additional plugins (e.g., Flash).
Provide better semantic support for web page structure through the introduction of new structural element tags.
Provide a stricter parsing standard to simplify error handling, ensure more consistent cross-browser behavior, and simplify backward compatibility with documents written to older standards.
Provide better cross-platform support (i.e., to work well whether running on a PC, Tablet, or Smartphone).

15. What are some of the key new features in HTML5?

**Answer**: Key new features of HTML5 include:

* Improved support for embedding graphics, audio, and video content via the new &lt;canvas&gt;, &lt;audio&gt;, and &lt;video&gt; tags.
* Extensions to the JavaScript API such as geolocation and drag-and-drop as well for storage and caching.
* Introduction of “web workers”.
* Several new semantic tags were also added to complement the structural logic of modern web applications. These include the &lt;main&gt;, &lt;nav&gt;, &lt;article&gt;, &lt;section&gt;, &lt;header&gt;, &lt;footer&gt;, and &lt;aside&gt; tags.
* New form controls, such as &lt;calendar&gt;, &lt;date&gt;, &lt;time&gt;, &lt;email&gt;, &lt;url&gt;, and &lt;search&gt;.

16. What are “web workers”?

**Answer**: [Web workers](http://www.w3schools.com/html/html5_webworkers.asp) at long last bring multi-threading to JavaScript.

A web worker is a script that runs in the background (i.e., in another thread) without the page needing to wait for it to complete. The user can continue to interact with the page while the web worker runs in the background. Workers utilize thread-like message passing to achieve parallelism.

17. Write the code necessary to create a 300 pixel by 300 pixel &lt;canvas&gt;. Within it, paint a blue 100 pixel by 100 pixel square with the top-left corner of the square located 50 pixels from both the top and left edges of the canvas.

&lt;canvas id="c" width="300" height="300"&gt;&lt;/canvas&gt;

&lt;script&gt;

  var canvas = document.getElementById( "c" );
  var drawing_context = canvas.getContext( "2d" );
  drawing_context.fillStyle = "blue";
  drawing_context.fillRect( 50, 50, 100, 100 );

&lt;/script&gt;



