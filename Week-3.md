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

***

### API data model

![Datamodel](https://github.com/DragonSake/real-time-web-2223/assets/40611000/543a637e-033c-4598-ba93-a3e851fd302e)

***

### Data flow diagram

![Data flow diagram](https://github.com/DragonSake/real-time-web-2223/assets/40611000/5228fc5f-d28a-42b9-9570-b559404c35cf)

***

## Bronnen

https://stackoverflow.com/questions/32195310/pass-data-through-to-the-view-in-express