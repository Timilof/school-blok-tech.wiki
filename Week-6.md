# Progressive enhancement

This is how I'd progressively enhance my feature. My feature really lends itself to progressive enhancement. So far I have been working with sockets to handle all events and rendering all chats in real-time, to progressively enhance it I thought it would be an easy task to remove the reliability on sockets.  
In short I wanted my app to still function without Javascript. To do this I switched javascript off in the developer settings and got to building.  
To skip a lot of stuff you can say it just works by using bodyParser to get the contents of the input field, write that to the server, after that is done it fetches the new database content and sends that back to the client, where with the help of ejs we reload/render a new page with the new contents of the chat. That's it. Thats a way in which you can progressively enhance a chat.  
The enhanced version though enables us to use javascript and we enhance the users experience in the following way. We add a new event listener on the input field and remove the post method, now socketIO comes in which allows us to send events from client to server and back again which makes it possible to do all kinds of cool things... and all of this in real-time!!  
  
  
So what we do is basically the same as in the base application however we now don't have to reload or re-render the entire chat/page, we can just append the new message. which is great!  
We also now have the ability to add some basic animations for when a user opens a chat (we use an @supports so we make sure the animations are supported by our browser) and we can remove the reload between the chat overview page and the individual chats, I think this does something for conversion rates or something like that [but I'm not sure](https://blog.hubspot.com/marketing/page-load-time-conversion-rates) so take that with a grain of salt.  

I had already been working with native html elements and using the right semantics and was very confident in the ways my feature would hold up even in older browsers.  
I made use of [CanIUse](https://caniuse.com/#search=flexbox) to check my stuff seeing how i am using new features like flexbox. Actually flexbox is the only thing in my css that might not be supported well. 
A check would be like this:  

```
@supports (display: flex) {
  div {
    display: flex;
  }
}
```


My javascript is different though because I am using es6 and some of the functions there will simply break in older browsers (iE).  
Something that would break in those browser are my foreaches, I like using foreach in place of looping So what i did was check if the foreach would be supported. and if not then I won't execute any javascript which sends the user straight to the non enhanced version where you can rely on good old form posts.  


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
       && featureCheck('forEach', document.body, function)
}

if (enableScript()) {
// the rest of all javascript functionalities here...
}
```