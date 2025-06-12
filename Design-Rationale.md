Design Rationale voor de Meesterproef

# Design Rationale

In de Design Rationale schrijf je de debriefing, de probleemdefinitie, toon je de oplossing en schrijf je een uitleg van de code. De Design Rationale is een verantwoording van je ontwerp. Je maakt met je team één design rationale. Tip: Doe dit in de wiki van je project repo.

source - DLO

# Projectvoorstel
### We willen graag variant 2 maken namelijk:  

_Ontsluiting van het digitale archief van Framer Framed voor een specifieke doelgroep met specifieke eisen op het gebied van toegankelijkheid. (WCAG)_

### Onderbouwing:

We hebben vijf weken de tijd gekregen voor deze opdracht, die fungeert als afsluiting van deze periode. 

In de afgelopen tijd hebben we veel nieuwe kennis opgedaan over HTML, CSS en JavaScript ook met betrekking tot toegankelijkheid (HCD) en zijn we ook aan de slag gegaan met LiquidJS en NodeJS. 

Deze opdracht is een kans om al die opgedane vaardigheden samen te brengen en toe te passen in een concreet project. Daarom hebben wij gekozen voor variant 2 aangezien wij in dit korte tijdframe geen ruimte hebben om nieuwe technieken te leren (Wordpress). Een mirror maken van de bestaande wordpress website met accessibility in gedachte past niet bij het niveau dat wij nodig hebben voor de eindopdracht. 

In overleg met onze docenten zijn wij tot de conclusie gekomen dat variant 2 de enige optie is waarbij we op een goed product en aan onze leerdoelen kunnen komen. Om toch variant 1 op weg te kunnen helpen kunnen wij de elementen waarbij onvoldoende op gescoord is op de WCAG test meenemen in het ontwerp voor variant 2, hiervoor kunnen we een aantal prototypes leveren per element dat onvoldoende heeft gescoord om de site accessible kan maken. Door er dus een creatief proces van te maken in plaats van een lijst af gaan van wat er opgelost moet worden hopen wij op betere accessibility te komen dan momenteel voorgesteld wordt door de WCAG. 

### Eisen voor eindproduct:
Must haves:
* Toegankelijk voor Mensen met een visuele beperking (slechtziend of blind)
* Toegankelijk voor gebruikers van screenreaders of spraaknavigatie
* Moet zoveel mogelijk voldoen aan de 50 toetsingscriteria van WCAG

Nice to haves:
* Toegankelijk voor gebruikers zonder muis

 Toegankelijke applicatie voor mensen met een beperking

We gaan een applicatie maken die bedoeld is voor mensen met een beperking, maar dat betekent niet dat we moeten inleveren op de styling. We ontwerpen een design dat aansluit bij de huisstijl van **Framer Framed**.

### ✅ Toegankelijkheid in de praktijk

We maken de applicatie toegankelijk door:

- **Goede semantische HTML** te schrijven:
  - Zo weinig mogelijk `<div>`-s.
  - Gebruik maken van correcte elementen zoals `<nav>`, `<main>`, `<header>`, `<footer>`, `<article>`, en `<section>`.
  - Een logische hiërarchie in koppen met `<h1>`, `<h2>`, etc.
  - Gebruik van `<button>` voor knoppen en `<a>` voor links.

- **Contrast en zichtbaarheid**:
  - Voldoende kleurcontrast tussen tekst en achtergrond (minimaal **4.5:1** voor tekst).
  - Zorg dat tekst tot **200% vergroot** kan worden zonder verlies van functionaliteit of layout.

- **ARIA-labels**:
  - Interactieve elementen moeten de correcte `aria-labels` hebben.

- **Toetsenbordnavigatie**:
  - Navigatie met het toetsenbord moet mogelijk zijn.
  - Zorg dat de `:focus`-toestand visueel goed zichtbaar is.

- **Formulieren goed labelen**:
  - Elk formulierinvoerveld moet een gekoppeld `<label>` hebben.

- **Gebruik van "Skip links"**:
  - Voeg "skip links" toe om snel naar de hoofdinhoud te kunnen navigeren.


https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-data#specifications


## Code
waarom we dit project op deze manier hebben opgezet
### Structuur
Dit project is opgebouwd in liquidJS.
```
.
├── client/                 # Frontend assets (JS, CSS)
├── public/                 # Publieke assets (zoals afbeeldingen)
│   └── fonts/              # Fonts (in gitignore zetten)
├── server/                 # Servercode, views, componenten en layouts
│   ├── components/         # Herbruikbare Liquid componenten
│   ├── layouts/            # Layout templates (zoals base.liquid)
│   └── views/              # Pagina-templates
├── package.json            # Projectconfiguratie en scripts
├── vite.config.js          # Vite build-configuratie
└── ...
```
De belangrijkste mappen hierin zijn:
- client/, Bevat alle frontend-bestanden.
- server/, Bevat de server, views en componenten.
- public/, voor fonts en statische assets
- package.json, Bevat scripts om te starten, bouwen en ontwikkelen.
- vite.config.js, Regelt de build van client-bestanden naar de dist/ map.

### Variabelen
Voor dit project gebruiken we een set variabelen, om te zorgen dat kleuren gelijk zijn aan elkaar. Hierbij gebruiken wij een set basisvariablen:
 * --color-text
 * --color-background
 * --color-background-secondair
 * --color-title

Hiernaast gebruiken we variabelen voor de accentkleuren. Deze zijn gebaseerd op een kleurenblindvriendelijk kleurenpallet. De namen zijn aangepast voor de verschillende types element in de site. 
 * --color-publication
 * --color-person
 * --color-collective
 * --color-organisation
 * --color-event
 * --color-serie
 * --color-year

### Component nesting
Elk aangemaakt component heeft zijn eigen css bestand. Om te zorgen dat alleen het relevante component word aangesproken door de css, heeft de container van de component altijd een class. De CSS word in deze class genest. 

<img width="513" alt="Screenshot 2025-05-22 at 11 07 51" src="https://github.com/user-attachments/assets/8dde0727-5597-4909-b89f-c7dae7d9dce7" />
<img width="404" alt="Screenshot 2025-05-22 at 11 07 41" src="https://github.com/user-attachments/assets/d787f941-b90b-4613-a1d0-160ea2e39417" />


# waarom / waarop zijn de keuzes gebaseerd
- voor en nadelen van keuzes

### need to explain shit about the back-end?
(like routes or API's)
(hoe we de database behandeld) waarom welke routes wel/niet

### toegankelijkheid (hoe heeft het ons project beinvloed)
- header?
- textgrootte?
- skiplink (footer?)

### progressive enhancement
We hebben ervoor gekozen om de sub relaties op de detailpagina's niet te tonen, omdat dat veel te veel informatie was. We hebben in plaats daarvan details en summary gebruikt om de gebruiker de optie te geven deze extra informatie te bestuderen. 

### overweging site structuur
We hebben voor een paginastructuur gekozen met de huidige informatie aan de linkerkant van het scherm en diens relaties aan de rechterkant (op desktop). We hebben deze structuur gekozen omdat het heel overzichtelijk is, en in tegenstelling tot de huidige bibliograph map toegankelijk met toetsenbord. De structuur zorgt ervoor dat als je met een screenreader op de pagina gaat, eerst alle huidige informatie word opgelezen en daarna de informatie van de relaties. Dit zorgt ervoor dat je linear door kan klikken naar de verschillende pagina's. 

We hebben overwogen om breadcrumbs toe te voegen voor de verschillende pagina's. Een argument tegen breadcrubs is dat site onoverzichtelijker zou voor screenreaders door de hoeveelheid links, die we tot nu toe tot een minimum hebben gehouden. Dit zou echter verholpen kunnen worden door een skiplink voor de header en breadcrumbs.
We hebben deze plannen helaas niet kunnen uitvoeren doordat er niet genoeg tijd was.


### disable images
De feature om images aan en uit te kunnen zetten hebben we gemaakt op aanvraag van de opdrachtgever. Hierdoor reduceren we laadtijd en de hoeveelheid internet nodig om de site te bezoeken. Hierdoor kunnen mensen in andere landen (waar internet veel duurder is) ook gebruik maken van de site.
