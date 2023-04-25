# Maandag 17 april 2023

### Server side

```JS
import express from "express";
import httpModule from 'http';
import { Server } from "socket.io";

const app = express();
const http = httpModule.createServer(app);
const io = new Server(http);
const port = process.env.PORT || 3000;

app.get('/', (req, res) => {
  res.render('index.ejs')
})

// public folder
app.use(express.static('public'))

// use ejs
app.set('view engine', 'ejs')

io.on('connection', (socket) => {
  console.log('a user connected')

  socket.on('message', (message) => {
    io.emit('message', message)
  })

  socket.on('disconnect', () => {
    console.log('user disconnected')
  })
})

http.listen(port, () => {
  console.log('listening on port ', port)
})
```

***

### Client side

```JS
let socket = io()
let messages = document.querySelector('section ul')
let input = document.querySelector('input')

document.querySelector('form').addEventListener('submit', event => {
  event.preventDefault()
  if (input.value) {
    socket.emit('message', input.value)
    input.value = ''
  }
})

socket.on('message', message => {
  messages.appendChild(Object.assign(document.createElement('li'), { textContent: message }))
  messages.scrollTop = messages.scrollHeight
})
```

***

### Concepten

*

*

*

***

### API

https://developer.riotgames.com/docs/lol

http://ddragon.leagueoflegends.com/cdn/13.7.1/data/en_US/champion.json