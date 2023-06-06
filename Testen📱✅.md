## Performance Test✅

### Index(Roelie) performance lighthouse test

Ik heb even een lighthouse test gedaan voor de performance. Gelukkig kwam hier al een hoog percentage uit wat betekend dat het al best wel goed is, maar er zouden nog enkele dingen beter kunnen: 

* Betere afmetingen van de afbeeldingen om de laadsnelheid te verbeteren.
* Zo min mogelijk externe URL bronnen gebruiken die laadtijd vertragen.
* Geef elke image, inclusief logo's een width en height mee in de HTML.
* Maak gebruik van font-display: swap om zo te voorkomen dat er geen tekst te zien is als er nog geladen wordt.

![image](https://github.com/zenitba/connecting-people-realtime-web-app/assets/101579892/b9f11720-2635-41f7-b2ab-1a2a10396081)
![image](https://github.com/zenitba/connecting-people-realtime-web-app/assets/101579892/a490a737-a4bd-4bbb-aeb4-a5713457e158)
![image](https://github.com/zenitba/connecting-people-realtime-web-app/assets/101579892/de4217ba-9650-4c86-b43f-2e5ee84d2e7d)



### Community(Zenit) page performance lighthouse test

Bij de test van de community page was ook een aardig hoge score, met onder andere dezelfde verbeterpunten als hierboven maar ook nog andere aandachtspunten zoals:

* Het opschonen van de CSS, haal ongebruikte CSS en witruimtes weg voor een snellere laadtijd.
* Enable text compression.

![image](https://github.com/zenitba/connecting-people-realtime-web-app/assets/101579892/1b2489e8-0810-4942-823a-a2cbb9539283)
![image](https://github.com/zenitba/connecting-people-realtime-web-app/assets/101579892/b1293b3f-2bea-4afe-8c9b-719bc8552de1)
![image](https://github.com/zenitba/connecting-people-realtime-web-app/assets/101579892/28dfed1d-f9f7-4db7-9e1b-351eec577197)


### Chat page(Amber) performance lighthouse test

![image](https://github.com/zenitba/connecting-people-realtime-web-app/assets/101579892/9f99ff77-e17c-4d3e-a55f-0d73391983e6)
![image](https://github.com/zenitba/connecting-people-realtime-web-app/assets/101579892/da2bc6b5-e9a9-4633-8942-7b1eb2331e66)
![image](https://github.com/zenitba/connecting-people-realtime-web-app/assets/101579892/41def02d-af3d-438d-85c7-b5cb0dfcf1dc)



## Accesbility Test✅

### Index(Roelie) accessibility lighthouse test

Uit de accessibility test van de index kwamen nog een aantal verbeterpunten naar voren:

* In de head heeft een icoon geen naam `<a href="#"><i class="fa fa-shopping-cart"></i></a>`, Dit is niet handig voor mensen met screenreader.
* Zorg ervoor dat er in de foot alleen `<li>` items in de  `<ul>`, de `<h3>` hoort niet thuis in een list:
```EJS
  <ul>
                <h3 class="footer-title">Vini Mini</h3> <!-- deze mag niet in een list -->
                <li><a href="" class="footer-link">Producten</a></li>
                <li><a href="" class="footer-link">Stappenplan</a></li>
                <li><a href="" class="footer-link">Over ons</a></li>
                <li><a href="" class="footer-link">Nieuws</a></li>
                <li><a href="" class="footer-link">Doe de test</a></li>
  </ul>
```
* Zorg ervoor dat je de header elementen h1 tot h6 in de goede volgorde gebruikt voor een goede semantiek.
* Voor en achtergrond kleuren hebben te weinig contrast, dit komt door de licht blauwe vini mini kleur.

![image](https://github.com/zenitba/connecting-people-realtime-web-app/assets/101579892/525687b5-0c77-4cd7-8e9b-c5b2bfbb7f4b)
![image](https://github.com/zenitba/connecting-people-realtime-web-app/assets/101579892/157ae12f-7701-4b33-b9b6-804b39ab6e1f)


### Community page(Zenit) accessibility lighthouse test

Bij de lighthouse test van de community page kwamen veel van dezelfde verbeterpunten uit die ook bij de index te zien kwamen.

![image](https://github.com/zenitba/connecting-people-realtime-web-app/assets/101579892/880772c5-81d4-42da-90a9-f1be727f58c1)
![image](https://github.com/zenitba/connecting-people-realtime-web-app/assets/101579892/d87fa50d-eaa2-45c0-aa2a-81b1e64bdc72)


### Na paar aanpassingen te hebben gemaakt is dit de nieuwe resultaat.
De aanpassingen waren:
* kleur veranderd van de icon
* alt artibuut toegevoegd 
* bij de iconen de variabele aria-hidden="true" toegevoegd.


<img width="415" alt="Schermafbeelding 2023-05-31 om 17 28 56" src="https://github.com/zenitba/connecting-people-realtime-web-app/assets/112856019/37c28c32-68bd-41ca-ae71-209243ced31f">

### Chat page(Amber) accessibility lighthouse test

Bij de chatpage kwam ook goede feedback uit de lighthouse test, maar ook feedback die we al eerder hadden gehad over de kleuren:

* Geef de verzend button een duidelijke naam, deze heeft nu geen naam en is dan onduidelijk voor screenreader gebruikers.

![image](https://github.com/zenitba/connecting-people-realtime-web-app/assets/101579892/f1f9b693-736d-4a76-9859-2e98b787457a)


Nadat ik een `title="verzend"` had toegevoegd aan de button kregen we een veel hogere score uit de test:
![image](https://github.com/zenitba/connecting-people-realtime-web-app/assets/101579892/6a04368e-c016-47cf-8924-9f0cf72b97c6)

## User Test✅

<img width="348" alt="Schermafbeelding 2023-06-01 om 10 26 54" src="https://github.com/zenitba/connecting-people-realtime-web-app/assets/112856019/d4fda556-d766-45c5-8400-22b854c03578">

We hebben een usertest gedaan bij Daan de feedback dat Daan ons gaf was:
* 1 homepage inplaats van 2
* Bij contact de chat plaatsen

## Colour contrast Analyser (Amber)
 
Voor de chat.ejs heb ik ook een test gedaan of de chat bubbels wel toegankelijk zijn qua kleuren. Het font had eerst een witte kleur, maar nu heb ik het veranderd naar donkerblauw. Ik heb dit getest met de Colour Contrast Analyser en dit is de uitkomst:

![image](https://github.com/zenitba/connecting-people-realtime-web-app/assets/112861033/9beb48c1-2255-4f78-83a8-f829afd67458)



