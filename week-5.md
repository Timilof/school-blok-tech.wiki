In this week I put everything together and made the application functional as best i could.
The trickiest part was getting the sockets to work. I had lots of trouble figuring out how to emit to the appropriate rooms, otherwise the mongodb stuff was all new but I think the amount of time I spent on that isn't out of proportion.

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


