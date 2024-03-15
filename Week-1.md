## Analyseren

De start van het project, betekend vaak een kennismaking met de opdrachtgever. Dit hebben wij dan ook gedaan, we zijn moet onze groep samengekomen met de Hallen om een gesprek te voeren over hun bedrijf, en wat er wordt verwacht binnen de opdracht. We kregen 2 weken de tijd om een webpagina te maken waarin minimaal de volgende punten in te vinden moeten zijn:
- Een pagina waarin alle buurtinitiatieven te zien zijn.
- Een mogelijkheid om zelf een initiatief aan te maken.

Nu we kort een idee hebben gekregen van wat er verwacht word, is het tijd om aan de slag te gaan. Hierbij heb ik de leertaak geforked en gecloned naar mijn eigen laptop. Hierbij heb ik de benodigde files toegevoegd om het project te kunnen beginnen. Denk hierbij aan het installeren van het NPM-pakket. Maar ook het maken van de mappen zoals de '/public' en de '/view'.

### Debriefing

Op 4 Maart begon Sprint 8. Daarbij kregen we een nieuwe opdracht met een nieuwe opdrachtgever. Ik heb gekozen voor de opdrachtgever "De Hallen". Om 11 uur hadden we een gesprek met de opdrachtgever, daarin werd nog een keer het idee achter de Hallen verteld, het doel, en de doelgroep. We hebben vragen kunnen stellen aan de opdrachtgever en zijn we samen met Cyd een sitemap + wireframe gaan maken. Daarbij kregen we ook wat input van de opdrachtgever.

Het idee is omdat de de Hallen veel vraag en aanbod krijgt, gaan wij hiervoor een website maken met dynamische data uit een API waarin vraag en aanbod van initiatieven makkelijk samen komt en contact met elkaar kunnen opnemen, een soort vacature/marktplaats site als voorbeeld. Daarin is het design volledig aan ons en hoeven we ons niet te houden aan de huisstijl.

Donderdag 14 maart hebben wij een afspraak om 10 uur bij hun op kantoor in de Hallen, hierbij leveren wij onze eerste versie op en is daarbij Sprint 8 ook voorbij.

## Ontwerpen

Nu kunnen we gaan ontwerpen. Mijn idee is om een onepage-website te gaan maken, met aftakkingen naar andere pagina's. De layout hiervan is deels te zien in het UML-diagram die ik hier heb gemaakt. Dit diagram laat ook de routes zien die ik kan gaan gebruiken voor het opzetten van mijn 'server.js'. Ook is hier te zien in welke pagina's ik mogelijk dynamische content uit de database wil gaan gebruiken.

<img width="600" src="https://github.com/TygoWolven/Sprint8-Data-Flow-Diagram/assets/144010858/bb72946e-69f2-4fdc-b9f0-41217ccc0ed6">

In mijn webpagina lijkt het mij een vet idee om een scroll-animatie te gaan verwerken, mocht ik hier de tijd voor hebben. Dit wil ik dan maken in de vorm van een poort op de homepagina, waar je doorheen 'loopt' zodra je scrolt op de pagina. Op deze manier kom je terecht bij de main-content van de pagina. Maar nogmaals, dit zou extra zijn mocht ik tijd over hebben. 

<img width="600" src="https://github.com/TygoWolven/Sprint8-Server-Side-Website/assets/144010858/93e92ead-f1d6-4237-9608-a94792df387b">

Tijdens de kennismaking hadden we samen met de groep een sitemap en een wireflow gemaakt. Hier is de structuur te zien die we willen nastreven voor dit project. Alleen ik heb deze dan aangepast omdat ik een onepage-website wil gaan maken.

<img width="600" src="https://github.com/TygoWolven/Sprint8-Server-Side-Website/assets/144010858/bc46aa18-b020-4df1-8375-dc299ace464b">

## Bouwen

Bij het bouwen van een onepage-website vind ik het noodzakelijk om hem op te delen in verschillende secties voor elk onderwerp. Daarom ben ik gestart in de 'ejs' om deze secties op te zetten. In de 'CSS' kan ik deze 'sections' allemaal een styling geven waardoor deze netjes onder elkaar weergegeven worden. In deze 'sections' wil ik alle content gaan verwerken. En doordat ik dus deze styling heb meegegeven staat alle content vrijwel direct op de juiste plek. Dat heb ik gedaan op deze manier:

```
section {
    width: 100%;
    height: 100vh;
    position: relative;

    display: flex;
    overflow: hidden;
    align-items: center;
    flex-direction: column;
    justify-content: center;
    background: var(--lightgrey);
}
```
Nu de 'sections' zijn voorbereid kan ik deze content gaan geven. Mij leek het wel interessant om te laten zien hoe ik de dynamische content van de intiatieven heb verwerkt. Ik heb hiervoor een 'forEach' loop aangemaakt, zodat alle initiatieven er op dezelfde manier komen te staan. Binnen deze loop zit een 'list-item' met daarin alle informatie over het initiatief. Deze haal ik uit de database. Bij sommige gegevens zie je dat ik een 'if-statement' gebruik, dit heb ik gedaan zodat als bepaalde data geen content bevat, dat er dan niks wordt laten zien.

```HTML
    <h3 class="listTitle"><span class="extraThin">Dit is wat mensen</span> vragen</h3>
    <ul class="activityList flexLayout">
      <% hallenData.forEach(function(database) { %>
        <% if (database.type == 'vraag' ) { %>
          <li class="activityItem">
            <% if (database.image) { %>
              <img src="https://fdnd-agency.directus.app/assets/<%= database.image %>" alt="Afbeelding voor het initiatief">
            <% } %>

            <div class="description">
              <a href="/initiatief/<%= database.id %>"><h3 class="capsLock"><%= database.title %></h3></a>

              <% if (database.start_date) { %>
                <p>
                  <span><%= database.start_date %>
                  <% if (database.end_date) { %>
                    tot <%= database.end_date %></span>
                  <% } %>
                </p>
              <% } %>
              
              <p><%- database.short_description %></p>
            </div>

            <a href="/initiatief/<%= database.id %>"><button class="Btn capsLock extraBold">Meer informatie</button></a>
          </li>
        <% } %>
      <% }) %>
      <% messages.forEach(message => { %>
        <li class="activityPostedItem">
          <div class="description">
            <h3 class="capsLock"><%= message[0] %></h3>              
            <p><%= message[1] %> tot <%= message[2] %></p>
            <p><%= message[3] %></p>
            <a href="/#contact"><button class="Btn capsLock extraBold">Contact</button></a>
          </div>
        </li>
      <% }) %>
    </ul>
```
## Testen

Deze week heb ik geen speciale tests uitgevoerd. Ik ben tijdens het bouwen telkens wezen kijken of alles werkte naar behoren. Dit deed ik door regelmatig de server opnieuw op te starten als ik wat in de server.js had aangepast. Of door simpelweg de pagina te refreshen bij kleine aanpassingen.

### Code Review

De code-review van deze week was niet erg nuttig. Ik had nog niet heel veel code, en de code wat ik had zag er allemaal goed uit. Hier was verder geen commentaar op.

<br>

_Copyright © 2024. Tygo Wolven. All Rights Reserved._
