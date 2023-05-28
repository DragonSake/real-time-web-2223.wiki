# Monday 8 May 2023

## History

Server side

```JS
const historySize = 50;
let history = [];

io.on("connection", function (socket) {
  socket.on("fetchChampionData", () => {
    fetchData();
  });

  socket.on("user_join", function (data) {
    this.username = data;
    socket.broadcast.emit("user_join", data);
    socket.emit("history", history);
  });

  socket.on("chat_message", function (data) {
    data.username = this.username;
    socket.broadcast.emit("chat_message", data);

    history.push(data);

    if (history.length > historySize) {
      history.shift();
    }
  });
```

Client side

```JS
socket.on("history", function (history) {
  history.forEach(function (message) {
    addMessage(message.username + ": " + message.message);
  });
});
```


## Bronnen

https://stackoverflow.com/questions/32195310/pass-data-through-to-the-view-in-express