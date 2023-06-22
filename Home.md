# Analyseren

## Opdracht
De opdracht bestaat uit het maken van een loveable one-page website voor Ink. De pagina moet bestaan uit verschillende geanimeerde onderdelen waarin het verhaal van Ink duidelijk weergegeven wordt. Ook moet er een sponsor pagina worden ontworpen en gecodeerd.

## User story
_De gebruiker wilt informatie kunnen vinden over Ink. En sponsor worden van de organisatie._

## Definition of done
<img width="1031" alt="image" src="https://github.com/milanrolie/proof-of-concept/assets/112857190/90cfc62c-3171-4379-b9d6-caa687ac9c42">

## Aanpak
Allereerst ben ik op gesprek geweest bij de opdrachtgever. Hier heb ik de opdracht besproken met Jort en Willem. De opdracht bestond uit een one-pager voor een loveable brand dat Willen op de markt heeft gezet. Bij de opdrachtgever heb ik vragen gesteld over wat de bedoeling was van de opdracht, wie de doelgroep was en hoe zij de opdracht gerealiseerd wilde hebben. Door de juiste vragen te stellen is het mij duidelijk geworden wat er moest gebeuren dit project. 

Na het gesprek ben ik met mijn groepje gelijk gaan analyseren hoe wij dit project gingen aanpakken. Ik heb een debriefing geschreven en deze naar de opdrachtgever gestuurd. 

[foto debriefing]

Aan de hand van de debriefing en het gesprek met de opdrachtgever ben ik aan de slag gegaan met het uitzoeken hoe ik de website ging bouwen, wat voor animaties er in kwamen en wie welk onderdeel doet. Dit hebben wij genoteerd in het aangeleverde Figma bestand wat wij gekregen hebben van de opdrachtgever. 

<img width="430" alt="image" src="https://github.com/milanrolie/proof-of-concept/assets/112857190/ccff6cfb-a949-49c5-86e8-caff1b043012">
Een screenshot van het Figma bestand dat wij hebben gemaakt om de taken te verdelen. 

Aan de hand van het verdeelde werk heb ik een project board gemaakt om de taken verder onder te verdelen binnen het groepje. 

<img width="1434" alt="image" src="https://github.com/milanrolie/proof-of-concept/assets/112857190/95089f18-006d-4de1-8ecf-5c0327deaa23">
Hier een screenshot van het gemaakte project board.

# Ontwerpen

## Het idee
De opdrachtgever heeft tijdens het gesprek uitgelegd dat het ontwerp wat zij hebben gemaakt vast stond en wij dit na konden maken maar dan met code. Aan ons was om animaties toe te passen en verschillende hover states aan de pagina mee te geven. Er moest ook een sponsor pagina komen waar de gebruiker zich kan aanmelden om het project te sponseren. Hier ben ik over na gaan denken en ik had al snel een idee in mijn hoofd wat betreft de animaties. In mijn onderdeel wordt er gebruik gemaakt van data die ingeladen wordt in de pagina. Dit wilde ik animeren op een manier waarop je kon zien hoeveel data er in zat. 

[foto volledige figma] 
Hier zie je het aangeleverde Figma bestand dat de opdrachtgever heeft gestuurd. 

## Schetsen
Om mijn animaties goed in kaart te brengen heb ik hier schetsen voor gemaakt. Ik heb deze animatie hetzelfde benaderd als een pagina waarbij de data nog ingeladen moet worden of niet bestaat. Hierdoor heb ik schetsen gemaakt voor de volgende onderdelen. 

### Empty state
[screenshot empty state schets]

### Loading state
[screenshot loading state schets]

### Ideal state
[screenshot loading state schets]


# Bouwen

### Allereest, het skelet
Om goed samen te kunnen werken en een duidelijke structuur te hebben dit project ben ik dit project begonnen met het maken van een skelet van de website. Hierbij heb ik alle sections benoemd, headings gestijlt, margins en paddings benoemd en de CSS variabelen er in gezet. 

``` CSS

/* Spacing */
    --innerSpacing: .5rem;
    --outerSpacing: 1rem;

h1 {
    font-family: var(--header-font);
    font-size: 5em;
    color: var(--justWhite);
    text-transform: uppercase;
}

h2 {
    font-family: var(--paragraph-font);
    font-size: 3.5em;
    color: var(--justWhite);
}

h3 {
    font-family: var(--paragraph-font);
    font-size: 2em;
    color: var(--justWhite);
}
```


```html
<body>
    <header>
        <nav></nav>
    </header>
    <section class="hero"></section>
    <section class="intro"></section>
    <section class="legends"></section>
    <section class="numbers"></section>
    <section class="sponsors"></section>
    <section class="story"></section>
    <section class="news"></section>
    <footer>
        <nav></nav>
    </footer>
</body>
```
Hier is te zien hoe de basis is neergezet, iedereen kon hierbij mooi in zijn eigen section werken. Deze structuur staat ook gelijk met hoe wij het in Figma hadden opgebouwd. 

## HTML
Mijn onderdeel was vrij complex, ik moest gebruik maken vaan veel SVG bestanden die allemaal op de juiste plek moesten staan. 


## CSS 
De CSS van dit onderdeel was vrij simpel. Het toevoegen van een bepaalde functie op het moment dat er al een duidelijke huisstijl staat is erg makkelijk. Omdat wij een living styleguide en ontzettend veel variabelen hebben is het simpel om CSS toe te passen op HTML. Door de juiste classes te geven aan onderdelen wordt de CSS al op de juiste manier toegepast. 

Een uitdaging was dat de data die ingevoerd werd op de website nog niet bestaat op het moment dat er nog niets is ingevuld. Hierbij komt dus kijken dat de er data binnenkomt die ook gestyled moet worden. Ik heb geprobeerd deze data met animaties in te laten komen op het moment dat de data wordt ingevuld. Dit is helaas nog niet gelukt, wel zou dit een leuke uitdaging zijn voor de volgende UltiTV sprint.

``` css
 /* Spacing */
    --innerSpacing: .5rem;
    --outerSpacing: 1rem;

    /* Colors */
    --c-white: #FEFEFE;
    --c-whiteColumns: #FEFEFE;
    --c-lightGray: #f7f7f7;
    --c-hoverGray: #f8f8f8;
    --c-mediumGray: #eaeaea;
    --c-darkGray: #afb0af;
    --c-red: #D16950;
    --c-blue: #6f82ed;
    --c-green: #83CB69;
    --c-yellow: #F0C737;
    --c-dark: #252525;

    --c-borderColor: rgba(149, 157, 165, 0.2);

    /* Fonts */
    --primaryFont: 'Outfit', sans-serif;
    --secondairFont: 'Chakra Petch', sans-serif;
}
```

Hier is een voorbeeld te zien van de variabelen die er zijn toegevoegd. 

## Greensock
De functie die wij hebben toegevoegd maakt gebruik van animaties. Deze heb ik gerealiseerd met de GSAP Library. Hiermee heb ik soepele animaties gebruikt die aangeroepen kunnen worden door een functie in JS. Ik heb het op deze manier gedaan zodat de animaties makkelijk gelinkt kunnen worden aan de nieuwe live data die binnenkomt in het dashboard. 

``` javascript
if (content = true) {

gsap.from('.goal-scored', {
    x: "700%",
    delay: .2,
    duration: .7,
    ease: "circ.out"
})

gsap.from('.goal-time', {
    x: "300%",
    delay: .7,
    duration: .8,
    ease: "circ.out"
})
```

# Integreren
We hebben in één branch gewerkt. Omdat we meestal allemaal in een eigen partial werkte ging dit met weinig merge conflicten. GitHub zorgt er dus voor dat we onze code op één plek kunnen zetten. Doormiddel van Cyclic kunnen we de server omgeving runnen en een live versie van ons project publiceren.

# Testen
## Lighthouse
Coming soon..
## Performance
Coming soon..

# Oplevering bij de opdrachtgever

## Communicatie met de opdrachtgever.
In deze sprint heb ik contact gehad met de opdrachtgever. Ik heb met Tom gemaild over zijn beschikbare tijden en over het project waar wij aan het werken waren. Met Milan heb ik contact gehad om een moment in te plannen om de presentatie te houden. Ik vond het leuk dit te organiseren omdat ik het gevoel had dat ik erg betrokken was bij dit project en de opdrachtgever.

## Presenteren
De presentatie die wij hebben gegeven was een succes. Milan was erg tevreden over het werk wat wij hebben opgeleverd. Hij heeft gezegd dat qua design het ontzettend goed in elkaar zit en is enthousiast over de functionaliteiten die wij hebben toegevoegd. Hij heeft nog een aantal feedback punten gegeven die wij mee kunnen nemen naar de volgende sprint die wij voor UltiTV doen.

<img width="913" alt="image" src="https://github.com/milanrolie/Realtime-UltiTV/assets/112857190/d931d54e-7848-4e50-a395-b55afafffd74">
<img width="915" alt="image" src="https://github.com/milanrolie/Realtime-UltiTV/assets/112857190/380aeddb-01a7-4810-8640-cfe547ff0a1d">
<br>
Ik sta er zelf helaas niet bij omdat ik de foto heb gemaakt.. :)
<br>

<img width="432" alt="image" src="https://github.com/milanrolie/Realtime-UltiTV/assets/112857190/aad143eb-c622-483a-9946-bb448b822725">



# Samenwerking
Tijdens deze sprint heb ik met mijn groepje een goede samenwerking gehad. Wij hebben alles duidelijk met elkaar gecommuniceerd en het plan wat wij hadden neergezet ook nageleefd. Ik denk dat door de fijne samenwerking wij ver zijn gekomen in ons project.

Wij hebben aan de hand van het project board gewerkt. Het project board is een fijne tool om gestructureerd aan het werk te gaan. Hiermee hebben wij ook gelijk de taken verdeeld en gekeken wat er nog moest gebeuren. In het board hebben wij ook de term MOSCOW gebruikt. Hiermee hebben wij in een overview naar het project gekeken om te zien wat er haalbaar was voor deze sprint. Er zijn bepaalde onderdelen die je ook terug ziet in de testfase waar wij als groepje nog niet aan toe zijn gekomen. Ook hebben wij verschillende leuke ideeën gehad om het project beter te maken maar helaas hebben wij deze functies ook naar voren moeten schuiven vanwege de tijd die wij hadden voor het project.

[project board]

Ook heb ik met mijn groepje veel kennis gedeeld. Wij hebben ons best gedaan om de elkaar alles te laten begrijpen en de code aan elkaar uitgelegd. 

<img width="595" alt="image" src="https://github.com/milanrolie/Realtime-UltiTV/assets/112857190/99941fe6-b71e-444c-aebc-51881ad84216">

