## Scope

Whenever you define a variable in the root of the file that variable becomes available in all functions, thus it is a global variable... it's now in the global scope of your document. When variables are defined within functions these variables aren't available outside said function, that's what we call a local scope.  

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



## Closure

A closure is created everytime you create a function. Creating a function enclosed the variables so that the outside scope cant reference to that variable. Only functions within that function can access the variables. Functions enclose the variables within the function.

Error: global scope cant get to the variable because of function closure

