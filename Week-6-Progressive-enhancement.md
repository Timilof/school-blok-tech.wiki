# Progressive enhancement

This is how I progressively enhanced my feature. 
In the most basic form my job story without javascript and css, is a form which posts the info to the server and saves it in the backend. Css and javascript arent really necessary.  

My feature really lends itself to progressive enhancement. So far I have been working with sockets to handle all events and rendering all chats in real-time, to progressively enhance it I thought it would be an easy task to remove the reliability on sockets.  

In short I wanted my app to still function without Javascript. To do this I switched javascript off in the developer settings and got to building.  
To skip a lot of stuff you can say it just works by using bodyParser to get the contents of the input field, write that to the server, after that is done it fetches the new database content and sends that back to the client, where with the help of ejs we reload/render a new page with the new contents of the chat. That's it. Thats a way in which you can progressively enhance a chat.  

```
<form action="/chat/<%=partner.id%>" method="post" class="input-container">
        <input id="messageInput" class="input messageInput" placeholder="send a message" type="text" value="" name="messageInput" autocomplete="off" required="required" />
        <button type="submit" class="send">send</button>
</form>
```

The enhanced version enables us to use javascript and we enhance the users experience in the following way. We add a new event listener on the input field and remove the post method, now socketIO comes in which allows us to send events from client to server and back again which makes it possible to do all kinds of cool things... and all of this in real-time!!  
  
removed post method and with javascript added a listener for submitting the form content/message  
```
<div class="input-container">
        <input class="input" type="text" placeholder="send a message" />
        <button class="send">send</button>
      </div>
```  

So what we do is basically the same as in the base application however we now don't have to reload or re-render the entire chat/page, we can just append the new message. which is great!  
We also now have the ability to add some basic animations for when a user opens a chat (we use an @supports so we make sure the animations are supported by our browser) and we can remove the reload between the chat overview page and the individual chats, I think this does something for conversion rates or something like that [but I'm not sure](https://blog.hubspot.com/marketing/page-load-time-conversion-rates) so take that with a grain of salt.  

I had already been working with native html elements and using the right semantics and was very confident in the ways my feature would hold up even in older browsers.  
I made use of [CanIUse](https://caniuse.com/#search=flexbox) to check my stuff seeing how i am using new features like flexbox. Actually flexbox is the only thing in my css that might not be supported well. 
A check would be like this:  

```
.heading{
    display: inline;
    background-color: #fa1693;
    align-self: center;
}

@supports (display: flex) {
    .heading{
        display: flex;
        flex-direction: row;
    }
  }
```


My javascript is different though because I am using es6 and some of the functions there will simply break in older browsers (iE).  
Something that would break in those browser are my for-eaches, I like using foreach in place of looping So what i did was check if the foreach would be supported. and if not then I won't execute any javascript which sends the user straight to the non enhanced version where you can rely on good old form posts.  


I did it like so:  
```
function featureCheck(feature, where, type) {
  return feature in where
      && type ?
          typeof where[feature] === type
          : true
}


function enableScript() {
  return featureCheck('classList', document.body)
      && featureCheck('Array', Array.prototype, 'function')
      && featureCheck('querySelectorAll', document.body, 'function')
      && featureCheck('getElementById', document.body)
      && featureCheck('forEach', document.body, 'function')
}

if (enableScript()) {
  // the rest of all javascript functionalities here...
```

## summary
The barebones html-only application works just fine, the form post won't generate any problems for users even in older browsers. When all the css is supported the application is comfortable to use because even if flexbox isn't supported you can still view and interact with the content, although the display seems a bit off. By adding javascript the user can remove all page reloads. We have a single page render and all interactions allow the user to remain within the same page, no page reload, no full page rendering, socket handles the fetching of the new data and you can see the chats change in real-time with sockets. However even without javascript the app functions on a level where from a user standpoint it is nearly indistinguishable from the javascript-version (the only difference being the page reloads which I guess are noticeable from a user perspective).

sources used:  
Can I Use. (n.d.). Support tables for Html5, css3, etc. Retrieved June 17, 2020, from https://caniuse.com/#search=flexbox
