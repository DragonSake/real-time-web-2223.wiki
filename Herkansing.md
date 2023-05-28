# Dinsdag 23 mei 2023

## Check guess

De ontvangen berichten wordt omgezet naar kleine letters (lowercase) en er wordt gecontroleerd of ze gelijk zijn met de naam van de champion. Als een gebruiker de juiste champion raadt, wordt er een bericht "guessed_right_champion" verzonden naar alle clients sturen. Daarna wordt er een nieuwe fetch gedaan om een nieuwe champion te genereren voor het spel.

```JS
if (data.message.toLowerCase() === randomChampion.name.toLowerCase()) {
      socket.emit("guessed_right_champion");
      socket.broadcast.emit("guessed_right_champion");
      fetchData();
    } 
```

## Guessed right champion

Wanneer de juiste champion is geraden, krijgt elke gebruiker een bericht te zien dat de juiste champion is geraden.

```JS
socket.on("guessed_right_champion", function () {
  addMessage("Server: The right champion has been guessed!");
});
```

***

## New champion

Wanneer de juiste champion is geraden, krijgt elke gebruiker een bericht te zien dat er een nieuwe champion is geselecteerd en de tags worden geupdate.

```JS
socket.on("new_champion", function (tags, randomChampion) {
  addMessage("Server: A new champion has been selected!");
  document.querySelector("h2").innerHTML = `${tags}`;
  console.log(randomChampion.name);
});
```

***

## Champion name in de console

In de console kan je zien wat het antwoord is. Dit is bedoeld voor mensen die echt niet kunnen raden.

```JS
console.log(randomChampion.name);
```

## Data flow diagram v2

![Data flow diagram](https://github.com/DragonSake/real-time-web-2223/assets/40611000/e6b20cfc-8ed8-4e73-b854-c3f95158dde0)