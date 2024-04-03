## Analyseren

Dit is de laatste week van het project. Het doel is om nu alles af te ronden voor de aflevering die wij donderdag hebben bij de Hallen. Ik wil een definitief design gaan maken en hierin alle content uit de database halen wat mogelijk is.

## Ontwerpen

Ik heb besloten het idee met de scroll-animatie laten vallen. Dit leek mij te veel werk in een te korte tijd. In plaats hiervan wil ik alles gaan vormgeven aan de hand van box-shadows. Dit geeft een grappig 3D effect, en is consistent toe te passen over de gehele pagina.

## Bouwen

Als achtergrond bij de homepagina zie je allemaal lijntjes. Deze heb ik gemaakt met een 'linear-gradient' in CSS. De gradient gaat van lichtgrijs naar donkergrijs, en door de achtergrond maar een breedte van 60 pixels te geven herhalen de lijnen zich over de hele achtergrond. Hier is ook de code te zien van deze gradient. Met daarbij ook het resultaat dat het geeft.

```
.stripedBackground {
    background: linear-gradient( to right,
    var(--lightgrey) 99%,
    var(--grey) 99%
    );
    background-size: 60px;  
}
```
<img width="600" src="https://github.com/TygoWolven/Sprint8-Server-Side-Website/assets/144010858/ffa3a2f3-ffb1-4056-8563-7bcc7ca70c46">

## Testen

Deze week heb ik een Lighthouse-Test uitgevoerd om te bekijken hoe mijn pagina presteert. Dit waren de resultaten:

<img width="600" src="https://github.com/TygoWolven/Sprint8-Server-Side-Website/assets/144010858/5db0af06-4ba5-4343-8fc3-aabd85f1c72f">

Over het algemeen een goede eerste score! Alleen is de toegankelijkheid lager dan gehoopt. Er is dus nog werk aan de winkel... Er is te zien dat mijn 'images' hun 'alt-attributen' missen. Deze heb ik helemaal over het hoofd gezien omdat ik de 'image' uit de database heb gehaald, en niet zelf heb geschreven in mijn code. Na deze snelle aanpassing is de score al verhoogd naar 88%. Dat is een mooie vooruitgang.

<img width="200" src="https://github.com/TygoWolven/Sprint8-Server-Side-Website/assets/144010858/f87b7490-daf3-45f4-9e9b-734e5d2f3ea3">


## Integreren

Om deze website voor iedereen zichtbaar te krijgen maak ik gebruik van Cyclic. Hierop maak ik gratis een server aan waar mijn website op kan runnen. De [link](https://gold-hatchling-hat.cyclic.app/) van de website is te vinden op de [overzichtspagina](https://github.com/TygoWolven/Sprint8-Server-Side-Website) van deze repository.

## Sprint Review

Op de laatste donderdag van deze sprint zijn we met onze werkgroep bij de Hallen op bezoek geweest. Hier hadden wij afgesproken om met de opdrachtgever een sprint-review te houden. Voordat we hiermee aan de slag gingen kregen we een rondleiding langs alle Hallen. Dit was erg grappig om te zien omdat ik veel over de Hallen had gehoord, maar er zelf nog nooit was geweest.

De sprint-review vond plaats in een kantoor van de Hallen. Hier zaten wij met z'n allen aan een ovale tafel, waar wij om de beurt op onze laptop de website konden presenteren. Tijdens mijn presentatie gaf de opdrachtgever feedback over wat ze zag, en hier ging ik op in met nieuwe vragen. Zo vertelde ze mij dat ze het gevoel had dat er wat miste op de website, waarop ik vroeg aan haar wat ze dan nog wilde zien? Dingen zoals extra pagina's, of misschien andere styling?

### Verkregen Feedback:<br>
De pagina ziet er overzichtelijk uit. De onderdelen die je hebt verwerkt staan in een logische volgorde op je website. Dingen die je mogelijk nog kunt toevoegen zijn dingen zoals een FAQ pagina, en een soort hintje dat je moet gaan scrollen op je website. Ik denk dat als er oudere mensen op je pagina terecht komen ze niet weten dat ze moeten scrollen. Mogelijk voor in de toekomst kun je ook iets meer doen met kleur. 

<br>

_Copyright © 2024. Tygo Wolven. All Rights Reserved._
