# Socket.io
[![Socket.io](https://miro.medium.com/max/811/1*tOitxCwTNcS3ESstLylmtg.png)](https://socket.io/)  
## What is Socket.io?
Socket.IO enables real-time, bidirectional and event-based communication.  
It works on every platform, browser or device, focusing equally on reliability and speed.  

## Why use Socket.io?
We wanted a real-time chat so that our users could talk with each other and socket.io was one of the recommended options for that.  
Seeing how it was commonly used I also expected to find multiple guides to understanding it.

## Calling the socket.io logic
```js
const app = express()
const http = require('http').Server(app)
const io = require('socket.io')(http)

const events = require('./modules/ioEvents');
io.on('connection', (socket) => {
  events.ioEvents(socket, io);
});

```
To be able to use socket.io you would need a http connection made with express, we call up the events from socket.io in events so we can use those to modules on our socket.io call.  

When you make a form, we gotta ask for the username of the user and the chatroom they wanna join, we redirect this at this point in the url like this:
```js
return res.redirect(`/chatRooms?username=${req.body.username}&room=${req.body.room}`)
```

In the Chatrooms page we call up the the following scripts:
```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/qs/6.9.2/qs.min.js"
  integrity="sha256-TDxXjkAUay70ae/QJBEpGKkpVslXaHHayklIVglFRT4=" crossorigin="anonymous"></script>
<script src="/socket.io/socket.io.js"></script>
<script src="../script/script.js"></script>
```
These are needed to have the chatroom running, the nds and socket.io.js are used for the event handling of socket.io.  
script.js is where we handle the message calling and insert message boxes into our html/hbs.
```js
const {
  username,
  room
} = Qs.parse(location.search, {
  ignoreQueryPrefix: true,
});
```
We use the url to find which username and room the user joined.
```js
chatForm.addEventListener('submit', (e) => {
  e.preventDefault();

  // Get message text
  let msg = e.target.elements.msg.value;

  msg = msg.trim();

  if (!msg) {
    return false;
  }

  // Emit message to server
  socket.emit('chatMessage', msg);

  // Clear input
  e.target.elements.msg.value = '';
  e.target.elements.msg.focus();
});
```
When the user sends a message we trim the message out and send it to the server, after that we clear the input and make it ready for the next message.
```js
function outputMessage(message) {
  const div = document.createElement('div');
  div.classList.add('message');
  const p = document.createElement('p');
  p.classList.add('meta');
  p.innerText = message.username;
  p.innerHTML += `<span id="messageTime">${message.time}</span>`;
  div.appendChild(p);
  const para = document.createElement('p');
  para.classList.add('text');
  para.innerText = message.text;
  div.appendChild(para);
  document.querySelector('.chat-messages').appendChild(div);
}
```
Once the message is send to the server the server will make a message div where it will put the message in the chatbox for everyone to see.
```js
document.getElementById('leave-btn').addEventListener('click', () => {
  const leaveRoom = confirm('Are you sure you want to leave the chatroom?');
  if (leaveRoom) {
    window.location = '../chatInlog';
  } else {}
});
```
And when an user tries to leave using the leave room button there will be a prompt check to see if the user really wants to leave. (Yeah we know that those are annoying sometimes, but sometimes it's needed)

### _Topic worked on by Raekwon Gerold_

### Sources
* [Socket.io Guide](https://socket.io/docs/v4)  
* [Socket.io beginner chat start up](https://socket.io/get-started/chat)  
* [What are websockets](https://www.youtube.com/watch?v=vQjiN8Qgs3c&ab_channel=TheNetNinja)  
* [Using socket.io for real time chat #1](https://www.youtube.com/watch?v=ZwFA3YMfkoc&ab_channel=JavaScriptMastery)  
* [Using Socket.io for real time chat #2](https://www.youtube.com/watch?v=jD7FnbI76Hg&ab_channel=TraversyMedia)  