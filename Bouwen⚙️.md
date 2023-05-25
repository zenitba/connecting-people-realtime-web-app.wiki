### Index.ejs Roelie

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