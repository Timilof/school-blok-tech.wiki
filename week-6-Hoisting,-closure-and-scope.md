## Scope

Whenever you define a variable in the root of the file that variable becomes available in all functions, thus it is a global variable... it's now in the global scope of your document. When variables are defined within functions these variables aren't available outside said function, that's what we call a local scope.  

### scope in my application

In my code I place my global variables at the top of my document, as you can see below.  

```
const profile = document.querySelector(".switch-button");
  const profileButton = document.querySelector(".switch-link");
  const usernameField = document.querySelector(".username");
  const profilesPopup = document.querySelector(".popup-profiles");
  const profileImg = document.querySelector(".switch-link img");
  const backButton = document.querySelector(".back-button");
  const unMatchHeart = document.querySelector(".unmatch-heart");
  const unmatchPopup = document.querySelector(".unmatch-popup");
  const unmatchPerson = document.querySelector(".unmatched-person");
  const yesUnmatch = document.querySelector(".yea-unmatch");
  const dontUnmatch = document.querySelector(".dont-unmatch");
  const sendButton = document.querySelector(".send");
  const chatArea = document.querySelector(".chat-area");
  const chatWindow = document.querySelector(".chat-container");

// global variables up top
```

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

If you fire an event from an element say with a click event or a mouse-over```this``` changes to mirror the element from which the event was fired. Often times you can use this to get the value or any other data from the element or even just to use the element for whatever ends.

```
function foo(){
console.log(this)
}

foo(); // window
```

the standard value of your context is the window.
when firing functions that are in the root of your document you will find that the scope is the window (see above).

It is very possible to execute functions with a context of your choosing by binding the context.
If you have functions in an object running them will normally show that the context is the object wherein they are, however in javascript it is possible to run a function with a certain context by binding it, that is done so:  


#### bron context
[https://www.youtube.com/watch?v=fjJoX9F_F5g&t=](bron voor de uitleg van context)

## Closure

A closure is created everytime you create a function. Creating a function enclosed the variables so that the outside scope cant reference to that variable. Only functions within that function can access the variables. Functions enclose the variables within the function.

Error: global scope cant get to the variable because of function closure

