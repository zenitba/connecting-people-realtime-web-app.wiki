# Community.ejs Zenit

Deze sprint werken wij uit 1 bestand.
Ik heb eerste in de terminal de packages geïnstalleerd daarna heb ik de mappen aangemaakt en de node omgeving geïnstalleerd.
Ik heb de head en footer.ejs erin gezet en de aparte ejs bestand aangemaakt zodat we een basis hebben om te beginnen.


### Spinner Loader

We hebben een spinner loader toegevoegde op de webiste.

Eerst heb ik de gif converd naar webp want de originele gif bestand is te groot en niet Performance vriendelijk.

![loader](https://github.com/r20222/performance-matters-optimized-website/assets/112856019/66fe2d81-4463-4560-8c16-5baccafe3eee)


**In de body een id gemaakt voor de loader**
```ejs
    <body>

<div id="preloader"></div>
```
**Styling van de loader(Critical CSS)**

De css van de loader staat in de html.

```css
 /*loader */
#preloader{
    background: #E5EFF1 url(img/loader.gif) no-repeat center center;
    background-size: 13%;
    width: 100%;
    height: 100vh;
    position: fixed;
    z-index: 100;
}
```

**JS gekoppeld aan de loader waneer de data ingehaald is is de loader niet meer zichtbaar.**

``` js

/* loader */
var loader = document.getElementById("preloader");
window.addEventListener("load", function(){
  loader.style.display = "none";
})
```

### Community.ejs
De community pagina is een statisch pagina waar ouders hun ervaring kunnen delen en doormiddel van de chat icon te klikken kom je terecht bij de chat.

Ik heb eerst **mobile first** gecodeerd.

Voor de afbeeldingen heb ik opgelet op performance ik heb de afbeeldingen eerst geconverteerd naar webp en ik heb de een img element gegeven met een width en height en styling.

```ejs
  <img class="container-img" alt="avatar" src="/img/sara.webp" width="100%" height="100%" style="width:80px">
```
**Issues**

Amber had wat problemen met de chat er waren wat element en variable in de ejs , server en js die verschillende waren en daarom dat de chat niet werkte. 
Ik heb het opgelost door paar kleine aanpassingen te maken in de **ejs** zoals de link naar **JS** in de **server** waren de variable socket en client 

### Ik heb ook in de chat toevoegde hoeveel mensen online zijn doormiddel van:

```node
// Start de socket.io server op
ioServer.on("connection", (socket) => {
    // Log de connectie naar console
    console.log(`user ${socket.id} connected`);
    count++;
    ioServer.emit("usercount", count);
```
**Disconnect**

```node
   // Luister naar een disconnect van een gebruiker
    socket.on("disconnect", () => {
        // Log de disconnect
        console.log(`user ${socket.id} disconnected`);
        count--;
        ioServer.emit("usercount", count);
    });

```

**In Js haalt hij de de variabele Count op**

```js
let count = document.querySelector("#count");
```
**Hier geeft hij aan hoeveel mensen online zijn in de chat**

```js
// How many users are online
socket.on("usercount", (data) => {
    count.innerHTML = data;
});
```

### In de chat kan je nu ook zien welke gebruiker aan het typen is doormiddel van:

```node
    socket.on("typing", (data) => {
        // Broadcast the 'typing' event and data to all connected clients except the sender
        socket.broadcast.emit("typing", data);
    });
});
```


```js
/*waneer gebruiker typt*/
input.addEventListener("keypress", function () {
    socket.emit("typing", handle.value);
});

/*melding waneer andere gebruiker aan het typt is */
socket.on("typing", (data) => {
    feedback.innerHTML = `<p class="typing"><em> ${data} is aan het typen...</em></p>`;
});
});```


### De bericht bevat ook tijd doormiddel van:

```js
 /*haalt de tijd op en stuurt mee met het bericht*/
 time: new Date().toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" }) /*tijd bij de bericht*/,
```

### De chat bevat ook een sender en een receiver Dorien had mij daarin geholpen doormiddel van: 

**In de document.querySelector("form") geef ik de element die worden meegestuurd**

**De input value is de bericht**

**De handle.value is de gebruikernaam**

**De user: socket.id is de gebruiker unieke id code zodat we de berichten kunnen scheiden tussen verzender en ontvanger.**

```js
 input: input.value,
 handle: handle.value,
 user: socket.id,
```

**Hier geef ik aan wat er mee moet worden gestuurd in de bericht**
```js

function addMessage(message) {
  messages.innerHTML += `
    <li class="message-post message-${message.user === socket.id ? 'send' : 'recieved'}"> //hier berkent hij of de bericht die wordt verstuurd of ontvangt van de gebruiker is met de unieke id code.
    <div class="message-background">
      <p class="time">${message.time}</p> //tijd wordt meegestuurd
      <p>${message.input}</p>  //bericht waarde
    </div>
    <h3 class="message-handle">${message.handle}</h3> //gebruikernaam
    <li>
    `
```

# Index.ejs Roelie

Bij het bouwen van mijn ontwerp voor de index.ejs wilde ik de image mooi responsive maken maar ook denken aan de performance en layout shift voorkomen. Ik vond dit heel lastig om te maken omdat de afbeelding een aspect ratio heeft en ik daardoor niet de precieze width en height mee kan geven in de `<img>` tag.
Daarom heb ik een container om de image geplaatst die de de precieze grootte van de image berekend en inneemt al voordat de image geladen is. Als de image is geladen komt die mooi netjes in de container. Dit voorkomt layout shift. Bekijk de volgende code:

```EJS
<div class="index-img-container">
      <img class="index-img" alt="Vini Mini" src="https://cdn.shopify.com/s/files/1/0530/6718/6365/files/MG_5012_960x640.jpg?v=1642663774" width="100%" 
      height="100%" >
</div>
```

```CSS
.index-img-container{
  position: relative;
  width: 100%;
  height: 0;
  padding-bottom: calc(100% / (375 / 250)); /* Berekening van de aspectverhouding */
  overflow: hidden;
}
.index-img{
  object-fit: cover;
  position: absolute;
}
```

# Chat.ejs Amber

