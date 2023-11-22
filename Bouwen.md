Voor het maken van een carrousel heb je gewoonlijk javascript nodig (zo heb ik het als eerst ontdekt). Echter heb ik research gedaan op het internet en kwam ik een css property gevonden die "scroll-snap" heet.

# Scroll-snap
Voor het maken van de carrousel ga ik gebruik maken van de scroll-snap property in css. Dankzij deze property kan je een carrousel maken wat weinig tot geen javascript nodig heeft (hangt ervan af wat voor carrousel je maakt). Eerst heb ik gekeken naar de support van deze property op verschillende browsers op de site [caniuse](https://caniuse.com/?search=scroll%20snap). Ik heb het volgende gevonden over de scroll-snap property:

![image](https://github.com/Trisjan/dont-repeat-yourself-component-building-block/assets/74552944/9a682e38-aff3-4979-ab4f-c6a35e32dd76)

Zo als te zien is op de afbeelding hierboven wordt de property door bijna alle browsers ondersteunt.

## Gebruik van scroll-snap
Ik heb gebruik gemaakt van de scroll snap om de horizontale scrol een carrousel gevoel te geven. Hier zijn een aantal code snippets:

``` css
    article {
        position: relative;
        display: flex;
        flex-direction: column;
        margin: 1rem 3rem 1rem 0;
        width: 12rem;
        padding: 1rem;
        border-radius: 0.5rem;
        background-color: #FFFFFF;
        scroll-snap-align: start;
        transition: 0.3s;
    }
```

In dit voorbeeld zie je de `scroll-snap`, dit verteld dat het gekozen element altijd goed in beeld zal staan en dat hij daarop "snapt".

***
 
``` css
    section .carousel {
        display: flex;
        flex-direction: row;
        overflow-x: scroll;
        overflow-y: hidden;
        scroll-snap-type: x mandatory;
        scroll-behavior: smooth;
        height: 50%;
    }
```

In dit voorbeeld zie je dat ik gebruik heb gemaakt van de `scroll-snap-type` & `scroll-behaviour`. Dit verteld hoe de scroll werkt. `scroll-snap-type` geeft aan hoe extreem de scroll nodig is (hij staat nu op mandatory dat houdt in dat je niet tussen kaarten in kan staan). De `scroll-behaviour` zorgt ervoor dat het scrollen smooth is.

# Responsive maken
Met het responsive maken van mijn component heb ik gebruik gemaakt van media queries, waardoor ik meer controle heb over hoe mijn website eruitziet op verschillende schermformaten.

``` css
@media (max-width: 1000px) {
}

@media (max-width: 600px) {
}
```

Hierboven zijn mijn media queries te zien. Normaliter begin ik mobile first maar bij dit project ben ik onbewust desktop first begonnen en door de tijdsnood heb ik geen tijd meer gehad om opnieuw te beginnen en dan mobile first.

# Performance
Ik heb voor de performance van mijn website gebruik gemaakt van de lazy loading attribuut. Dit zorgt ervoor dat images alleen worden ingeladen wanneer ze op het scherm verschijnen. Wat dit doet is dat het ten eerste de performance van je website verbeterd, maar ook ervoor zorgt dat bij het eerste keer inladen van de site niet onnodige afbeeldingen buiten beeld worden ingeladen.

``` svelte
<img src="{book.image.url}" alt="foto van {book.title}" loading="lazy">
```

Daarnaast heb ik gebruik gemaakt van de high performance content API url in hygraph. Hiermee wil ik de latency zo laag mogelijk maken en ervoor zorgen dat de data zo snel mogelijk wordt opgehaald.

![image](https://github.com/Trisjan/dont-repeat-yourself-component-building-block/assets/74552944/1584b94a-99ae-4a9d-b083-8fc83b284f44)

Wat ik nog extra zou kunnen doen is het converteren van de images naar een kleinere formaat of bestand. Momenteel heb ik geen idee hoe groot de afbeeldingen zijn maar ik zou ze kunnen uploaden als webp bestanden naar de headless CMS waardoor het inladen nog korter zou kunnen worden.

# Progressive enhancement
Bij het maken van mijn component heb ik op internet gekeken naar carrousels zonder javascript. Al gauw kwam ik een aantal videos tegen met het gebruik van scroll-snap. Ik heb dus mijn carrousel javascript vrij gebouwd. Dit is hoe mijn site eruit ziet zonder dat de javascript aan staat:

<img src="https://github.com/Trisjan/dont-repeat-yourself-component-building-block/assets/74552944/6740f223-f333-4f0b-b762-2f4ed36e0600" width=80%>


# Dynamische data
Ik heb mijn component gemaakt met data uit de headless CMS. Ik heb het volgende hiervoor gedaan

## Utils
Als eerst heb ik de utils bestand aangemaakt. Hiermee kan ik data halen doordat deze de verbinding opbouwt met de variabeles in de .env document.

![image](https://github.com/Trisjan/dont-repeat-yourself-component-building-block/assets/74552944/711705af-4d9c-4140-8901-e29588170f89)


## page.server.js
Hier query ik de data en geef ik deze mee wanneer deze request wordt.

![image](https://github.com/Trisjan/dont-repeat-yourself-component-building-block/assets/74552944/aa4b1517-5130-4160-a775-c4488794ec07)


## Carrousel commponent
Vervolgens gebruik ik de `export let data` code in de script waardoor ik de data kan gebruiken in het component.

![image](https://github.com/Trisjan/dont-repeat-yourself-component-building-block/assets/74552944/5fb25993-cb0f-427f-a334-907fc4ec719b)

## +page.svelte
Uiteindelijk import ik de carrousel en geef ik de data mee.

![image](https://github.com/Trisjan/dont-repeat-yourself-component-building-block/assets/74552944/02f13f89-7b52-40ad-9712-0a368d07cb20)
