## Scope

A scope is the variables the code that is being executed at that moment has access to.

Whenever you define a variable in the root of the file that variable becomes available in all functions, thus it is a global variable... it's now in the global scope of your document. When variables are defined within functions these variables aren't available outside said function because only when the function is being executed does this scope within the function become available and only for the scope it is in, that's what we call a local scope.  

### scope in my application

Below you can see how I apply scope to avoid errors due to two variables with the same name in different functions  

```
socket.on("chat message", function(data) {
    if (isNewMatch) {
      chatWindow.innerHTML = "";
    }
    const messageToRender = buildAMessage(data.from, data.msg, data.time);
});

  socket.on("open chat", function(data) {
    chatWindow.innerHTML = "";
    data.forEach(messageObject => {
      const messageToRender = buildAMessage(
        messageObject.from,
        messageObject.msg,
        messageObject.time
      );
      chatWindow.insertAdjacentHTML("beforeend", messageToRender);
});
```

## Context

In short 
```
context === this
```
context is the value of this in the code being executed. 
The context is subject to change because as your code is run often times events are fired from elements in your dom and functions are run (within an object or object literals) and these change the value of this and so your context is changed.

If you fire an event from an element say with a click event or a mouse-over```this``` changes to mirror the element from which the event was fired. Often times you can use this to get the value or any other data from the element or even just to use the element for whatever ends you have in mind.

```
function foo(){
console.log(this)
}

foo(); // window
```

the standard value of your context is the window.
when firing functions that are in the root of your document you will find that the scope is the window (see above).

It is very possible to execute functions with a context of your choosing by binding the context.
If you have functions in an object running them will normally show change the context to the object wherein the function lies, however in javascript it is possible to run a function with a certain context by binding it, that is done so:  
```
const obj = {
foo: function(){
console.log(this)}
}


let boundFoo = obj.foo.bind(window) // using binding you can set the desired context by passing it as a parameter 
obj.foo(); // context is "obj" 
boundFoo(); // context is "window"
```

I didn't really bind anything in my application but i did think this was very cool so here you have it.

#### source for info on context:
LearnCode.academy. (2014, July 25). Javascript Context Tutorial - What makes Javascript Weird...and Awesome Pt5. Retrieved June 17, 2020, from https://www.youtube.com/watch?v=fjJoX9F_F5g&t=

## Closure

Closure is created whenever variables are defined within a function this makes that functions outside the scope cant reference the variables. Only functions within the enclosed scope have access the variables. 

Error: global scope cant get to the variable because of function closure

In javascript basically everything on the inside has access to anything on the outside, meaning that a function enclosed within a function has access to any variables, scope or parameters passed to the enclosing function (this makes sense if you read it out loud). Keeping that in mind is actually what closure is, enclosing variables so only child functions can access them is what using closure is about.  

Closure in my application:  
Here I have a parent function (updateLastMessages) with parameters which are accessible to its child function.  
```
function updateLastMessages(lastMessage, room) {
    chatLinks.forEach(chatLink => {
      if (chatLink.dataset.room == room) {
        chatLink.querySelector(".last-message").textContent = lastMessage;
      }
    });
  }
```

#### info on closure
Web Dev Simplified. (2019, December 3). Learn Closures In 7 Minutes. Retrieved June 17, 2020, from https://www.youtube.com/watch?v=3a0I8ICR1Vg

## Hoisting

Hoisting is when you call a function before it is declared (so when your function call is higher in the document than where the function is actually declared) the javascript engine literally hoists the function up so you can use it anyways. Normally this shouldn't be possible because documents are read top to bottom so you'd have to declare it before you can use it, but javascript just does that (thx Js).  
Even though we call the function in our code first, before the function is written, the code still works. This is because of how context execution works in JavaScript. Hoisting works well with other data types and variables. The variables can be initialised and used before they are declared but giving value to variables that are being hoisted won't work... I don't know how to explain in words so I'll show with some code:  
```
console.log(num); // Returns "undefined" because only the declaration is hoisted. 
var num; // declaration is going to be hoisted.
num = 6; // this will not be hoisted so try to keep that in mind
```

that's basically it.
#### Hoisting in my application:

In my code I place my global variables at the top of my document, as you can see below.  

```
const profile = document.querySelector(".switch-button");
  const profileButton = document.querySelector(".switch-link");
  const usernameField = document.querySelector(".username");
  const profilesPopup = document.querySelector(".popup-profiles");
  const profileImg = document.querySelector(".switch-link img");
  const backButton = document.querySelector(".back-button");
  const sendButton = document.querySelector(".send");
  const chatArea = document.querySelector(".chat-area");
  const chatWindow = document.querySelector(".chat-container");

// global variables up top
```

I have a practice of declaring my function before using them and always declare my global variables at the top of my document. However I do apply hoisting with functions every now and then as seen below where I have a small function that listens for keydown events, hoists and then calls the function ```sendMessage()``` when the Enter-key is pressed.  
```
inputField.addEventListener("keydown", function(e) {
    if (e.key == "Enter") {
      e.preventDefault();
      sendMessage();
    }
  });

  function sendMessage() {
    const message = inputField.value;
    if (message.length < 1) {
      clearInputfieldAndFocus();
      return;
    }
```
#### sources used for hoisting
mozilla. (2020, March 27). Hoisting. Retrieved June 17, 2020, from https://developer.mozilla.org/en-US/docs/Glossary/Hoisting