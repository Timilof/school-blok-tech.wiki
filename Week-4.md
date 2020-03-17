
In week 4 i started building the application based on the sketches i made and ideas i had in mind, starting with a basic routing and doing research into what I would need in order to put it all together.  


### Wireflow
<img src="https://i.imgur.com/U25Dm5v.jpg">  

For my feature everything starts on the chat overview screen. If the user has active chats he can access those simply by clicking on the chat link. It's the same if the user has new matches however the difference is that if and when a user engages in conversation the non-active match becomes an active chat. That's it.

### Sitemap
<img src="https://i.imgur.com/Yq0HvBG.jpg" width="500">  

Above is the sitemap of the feature I'll be building. It is extremely simple, the user has two pages they can navigate between; chat overview page and the chat page. I make a distinction between a new chat and entering an already existing chat but the pages will in fact be the same save for that one has a zero state and the other has the chat history.

## packages
it had to be a node app but i was free to fill in packages i thought were necessary as long as i could explain why.

#### socketIO
    I used sockets to make rooms to which i could emit the chat messages to. I sort of learned this last year but wasn't any good at it to be honest. I also used this to handle many events between the client and the server without having to re-render any pages. (I thought of removing it to make this progressively enhanced but the pros outweigh the cons in this case and it really makes many small features much easier to implement).
#### Express
    I used Express for the 
#### Ejs
    I used Ejs as my template engine to render a page dynamically.
#### mongoDB
    Online database for storing all my chat data, currently also storing the data of the matches. 
#### dotenv
    For making a secret file available in my server.  


---  
## Design and UX

Making the app I tried to involve my learnings from the research fase when designing. So what I kept in mind were warm colors, rounded corners, good contrast and also to put a cute emoji or icon somewhere seeing as that came back a few times.

#### colors  
  
So for the colors I wanted something basic and with which the link to dating would be made easily. I looked for warm colors and picked a pastel pink, a shade of red and white.  
Most apps use a white background seeing as it's very calm and an easy argument to make.  

<img src="https://i.imgur.com/Yq0HvBG.jpg" width="700">  

here are the colors i use in the app.


#### UX  
  I did what most apps do and made the chat extremely simple, as not to overwhelm the user.  
  furthermore I try to give the user feedback where necessary/expected to make it easier to understand actions and navigate easier through the app.  
The rest of the chat is relatively straightforward.  

