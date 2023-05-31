# Community.ejs Zenit

Deze sprint werken wij uit 1 bestand.
Ik heb eerste in de terminal de packages geïnstalleerd daarna heb ik de mappen aangemaakt en de node omgeving geïnstalleerd.
Ik heb de head en footer.ejs erin gezet en de aparte ejs bestand aangemaakt zodat we een basis hebben om te beginnen.

Community.ejs
De community pagina is een statisch pagina waar ouders hun ervaring kunnen delen en doormiddel van de chat icon te klikken kom je terecht bij de chat.

 Ik heb eerst mobile first gecodeerd.

Voor de afbeeldingen heb ik opgelet op performance ik heb de afbeeldingen eerst geconverteerd naar webp en ik heb de een picture element gegeven met breakpoint en een width en height.

Issues
Amber had wat problemen met de chat er waren wat element en variable in de ejs , server en js die verschillende waren en daarom dat de chat niet werkte. 
Ik heb het opgelost door paar kleine aanpassingen te maken in de ejs zoals de link naar JS in de server waren de variable socket en client 

Ik heb ook in de chat toevoegde hoeveel mensen online zijn doormiddel van:

In de chat kan je nu ook zien welke gebruiker aan het typen is doormiddel van:

De chat heeft een username textfield en die wordt meegestuurd met het bericht.

De bericht bevat ook tijd doormiddel van:

De chat bevat ook een sender en een receiver Dorien had mij daarin geholpen doormiddel van: 
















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

