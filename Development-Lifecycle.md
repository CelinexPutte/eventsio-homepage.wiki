# Analyseren

Op maandag 9 januari heb ik een briefing gehad bij mijn opdrachtgever. Van tevoren had ik opgezocht welke informatie ik nodig had. de briefing verliep een beetje rommelig omdat het zelf ook studenten zijn en ze niet zo goed wisten wat ze wilden. Dit resulteert wel in dat ze mij erg vrij laten met deze opdracht. Uiteindelijk heb ik zo veel mogelijk informatie verzameld en duidelijke afspraken gemaakt. De volgende dag heb ik de debriefing opgestuurd en deze was goedgekeurd. De volledige debriefing staat bij het tabje ['Debriefing'](https://github.com/CelinexPutte/the-startup-responsive-interactieve-website/wiki/Debriefing).

Er bestaat nog geen website. Er is alleen een logo en de kleuren zijn bekend.


# Ontwerpen

## Low-fi schetsen

Ik ben begonnen met ideeën te verkennen door middel van low-fi schetsen:

<img src=https://user-images.githubusercontent.com/112859814/212272952-67ca5cb7-5324-4c94-b089-b2bf47b2bcc1.jpg alt="Low-fi schets 1" width=25%>
<img src=https://user-images.githubusercontent.com/112859814/212272959-3110d1bb-817d-4f86-8ce2-03789b50683d.jpg alt="Low-fi schets 2" width=25%>
<img src=https://user-images.githubusercontent.com/112859814/212272963-476c7178-5b06-45cc-891b-f36e7df06329.jpg alt="Low-fi schets 3" width=25%>
<img src=https://user-images.githubusercontent.com/112859814/212272966-ce324f3d-89ca-4023-8abe-2299569bf13f.jpg alt="Low-fi schets 4" width=25%>
<img src=https://user-images.githubusercontent.com/112859814/212272967-86064418-b258-4adb-9384-03a76720e5f3.jpg alt="Low-fi schets 5" width=25%>
<img src=https://user-images.githubusercontent.com/112859814/212274358-1fe6bd41-f858-4301-852a-662566144974.jpg alt="Low-fi schets 6" width=25%>

## High-fi schetsen

Vervolgens heb ik op mijn tablet een high-fi schets gemaakt:

<img src=https://user-images.githubusercontent.com/112859814/212274272-41f001e3-5cf2-4b08-8c48-57e33a98cf52.jpg alt="High-fi schets mobiel" width=25%>
<img src=https://user-images.githubusercontent.com/112859814/212274259-ce4d7a76-ffcc-4e23-800b-7f3eb3ef7a75.jpg alt="High-fi schets desktop" width=50%>

## Breakdownschets

Hiervan heb ik ook een breakdownschets gemaakt:

<img src=https://user-images.githubusercontent.com/112859814/212275724-2690d75a-2629-4308-a1ee-d9c28cd09939.jpg alt="Breakdownschets" width=25%>

## Definitieve schets

Na feedback van de opdrachtgever, is dit de definitieve schets geworden:

<img src=https://user-images.githubusercontent.com/112859814/212275046-821a1693-b8f1-461a-a75a-ed85ac14b19f.jpg alt="Definitieve schets mobiel" width=25%>
<img src=https://user-images.githubusercontent.com/112859814/212275034-1ea2de5c-5258-4338-a229-3fc6cfebd3f7.jpg alt="Definitieve schets desktop" width=50%>


# Bouwen

Doordat dit een compleet nieuwe opdracht was, ben ik ook met mijn code weer helemaal opnieuw begonnen. Deze keer heb ik mobile first gewerkt. Ik heb hiervoor het formaat van de iPhone SE gebruikt. 

Ik heb zoveel mogelijk met `flexbox` gewerkt om de website responsive te maken. 

Verder heb ik alle kleuren en vaste afstanden in variabelen in de `:root` gezet.

Ik heb een hamburger menu gemaakt met JavaScript. Hiervoor heb ik een beetje afgekeken bij de code van mijn eerdere hamburger menu voor een ander project. Het verschil is dat ik nu wel snap wat ik schrijf in de code.

Voor dit project heb ik een carrousel gemaakt met afbeeldingen. Hiervoor heb ik met `scrollsnap` gewerkt. Ik had wat moeite met de indicator puntjes, dus die heb ik uiteindelijk weg gelaten. Het idee was om op een groot scherm de carrousel 3 afbeeldingen breed te maken, maar ook dit was voor nu niet gelukt.

Verder heb ik 2 media queries geschreven. Eentje voor medium screen en eentje voor large screen. Bij medium screen worden alle elementen in het midden geplaatst. Bij large screen komen afbeeldingen en tekst naast elkaar in plaats van onder elkaar.

# Integreren

Alle code staat op GitHub. Deze is ook gerefactord. Zo kan een volgende developer makkelijk verder met mijn code. Ook staat de pagina live.


# Testen

Ik heb een aantal testen gedaan. Deze waren voornamelijk gericht op toegankelijkheid.

## Lighthouse

<img src=https://user-images.githubusercontent.com/112859814/215039081-1d32d22b-1dcf-4b66-a727-0be65d542a8d.jpg alt="Lighthouse test" width=25%>

Van tevoren had ik al naar het contrast gekeken. Oranje en wit heeft een slecht contrast. Deze haalt zelfs niet de AA richtlijnen. Echter heb ik er bij de `<h1>` toch voor gekozen om deze oranje te maken. Ik heb het contrast geprobeerd beter te maken door er een `text-shadow` aan te geven. Helaas kwam deze ook zo nog steeds niet door de test.

## Handmatige tests

**Keyboard**

Er is een logische tab volgorde door de pagina. De linkjes werken als er op enter gedrukt wordt.

**Screenreader**

De screenreader leest alles goed voor. Op sommige plekken heb ik aria-labels toegevoegd om het duidelijker te maken. 

