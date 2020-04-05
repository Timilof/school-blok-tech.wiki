In this week I put everything together and made the application functional as best i could.
The trickiest part was getting the sockets to work. I had lots of trouble figuring out how to emit to the appropriate rooms, otherwise the mongodb stuff was all new but I think the amount of time I spent on that isn't out of proportion.

## Database structure  
For my application i required two things; a list of people the user had matched with and for each match i needed a place were i could save the history of their chat.  

### Matches page  
For the users' matches I made the following structure in mongoDB.  
<img src="https://i.imgur.com/qgMjPZx.png">  

Here each document represents a match, each has its uniquely generated id (roomID) the respective names and images of both matches as well as the last message that was sent in the chat.  
The roomID is used for when javascript is enabled and the user can use sockets to emit to that specific room.  
The last sent message is updated every time a user sends a message so it represents the last state of the chat.
The rest of the data entries are pretty straightforward.  

All the data from this collection is used to render the first page, the page with all the matches. On this page I make a distinction between matches with whom you have had/are having a conversation with and new matches with whom there is no chat history.  These two lists are rendered on the matches page as links the user can click on to open the individual chat pages where they can chat with their matches!  

### Chat page  

<img src="https://i.imgur.com/50RrFHQ.png">  

For the chats each i create a collection for the chat history of each match. Each document represents a message, each has the message content (the users message as a string), a timestamp of the moment the message was sent as well as the name of the person who sent the message.  
The timestamp is used to represent the time at which a message was sent.  
The value representing who sent the message comes in handy when rendering the messages to make it very clear who sent a message and so I can style it appropriately.  
The message content is straightforward.  

All the data from this collection is used to render the chat messages page. On this page I make a distinction between messages from either party, I style the messages to make it clear from who each message was sent, messages from yourself appear aligned to the right-side and messages from your match appear on the aligned to the left-side.  

The chatting functionality relies on sockets to send the data to the server where we write it to the appropriate collection but on this page users have the ability to un-match from the person they are talking to (this is a necessary function in dating applications for many reasons all of which I am not going to list here).  
The un-matching happens via sockets as well, what happens when you click the button to un-match is that we send an event to the server where we delete the match from the database and make it impossible for either party to access the chat and therefore makes it impossible for the user to message you any longer.  
That is all the functionalities of the chat-page.   

## packages
it had to be a node app but i was free to fill in packages i thought were necessary as long as i could explain why.

#### socketIO
    I used sockets to make rooms to which i could emit the chat messages to. I sort of learned this last year but wasn't any good at it to be honest. I also used this to handle many events between the client and the server without having to re-render any pages. (I thought of removing it to make this progressively enhanced but the pros outweigh the cons in this case and it really makes many small features much easier to implement).
#### Express
    I used Express to render views
#### Ejs
    I used Ejs as my template engine to render a page dynamically.
#### mongoDB
    Online database for storing all my chat data, currently also storing the data of the matches. 
#### dotenv
    For making a secret file available in my server.  
#### Express-session
    If a user has different roles in the chat.
#### bodyparser
    for sending data from the chat input field if the user has js switched off. (for progressive enhancement purposes).

I ended up using the sockets to handle all events coming from the client so I wouldn't need any page reloads, which allows me to not have to pass data as often, also used it to make sure I was emitting to the right clients for each chat.  
I checked for other packages ([Lightstreamer](https://lightstreamer.com/)) that offer similar tools to reach my goal but the availability of documentation and simply the number of people who have done what i wanted to do was so high so I thought socketIO would be the most suitable.  


---  
### linter
  I'm using prettier, an extension for vscode to ensure my code is legible and consistent, I am quite clumsy with nesting so I like using prettier especially if I know I'll have to show other people my work. Other than that I didn't think an actual linter was necessary. I also am not using a validator outside of the regular vscode validator.  

---  

### Coding principles
<ul>
<li>I use double quotes</li>
<li>tabs for indenting</li>
<li>I place a semicolon after each line in js</li>
<li>I write in Es6 so I can make use of arrow function and forEach</li>
</ul>  

this is my setup for extensions:  

<img src="https://i.imgur.com/gDbYtV1.png" width="800">


