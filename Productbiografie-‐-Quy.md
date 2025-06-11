# Productbiografie - Quy
## Leerdoelen
Samen coderen
> Ik kan me zo presenteren tegenover mijn teamgenoten dat mijn ideeën beter overgebracht worden. Hiermee verbeter ik mijn communicatie vaardigheden binnen een team.
Ik stem met het team de code-structuur en naming conventions etc af, zo kan ik beter effectief samenwerken met gedeelde code.
Aan het eind van de meesterproef heb ik code geschreven dat past bij de afspraken binnen het team en ik heb mijn Ideeën zo overgebracht dat het in overweging is gebracht door de andere teamgenoten.

Expirimetele CSS
> Aan het eind van de Meesterproef heb ik actief geëxpirimenteerd met moderne CSS-functionaliteiten die ik tijdens de minor heb gezien zoals anchor-positioning, :has() en container queries.
Ik documenteer wat wel en niet heeft gewerkt om bewust beter te worden in CSS.

Ideeën schetsen
> Ik wil leren om meerdere concepten en visuele uitwerkingen te maken voor het project. Door een aantal verschillende ideeën visueel te schetsen en/of prototypen per uitdaging, wil ik mijn proces onderbouwen en het uiteindelijke ontwerp beter kunnen beargumenteren. Zo kom ik tot een doordachter eindproduct en leer ik beter omgaan met ontwerp-iteraties.

## Week 1
### debrief opdrachtgever
Aan het begin van deze week zijn wij de debrief gaan voorbereiden voor de opdrachtgever, hierbij hebben we een aantal vragen opgesteld. Tijdens de brief zelf zijn deze niet van teopassing gekomen aangezien de opdrachtgever al een duidelijk verhaal had gehouden over do opdracht. Hij heeft tijdens de debrief de keuze gegeven tussen twee opdrachten:

* Opdracht 1: Ontwerp en bouw een ‘mirror’ van de huidige WordPress website van Framer Framed wat als doel heeft om de website zo toegankelijk mogelijk te maken.

* Opdracht 2: Ontsluiting van het bestaande digitale archief van Framer Framed voor een specifieke doelgroep met specifieke eisen op het gebied van toegankelijkheid. 

Toen we terug kwamen van de debrief kwamen we er heel snel op uit om voor opdracht 2 te gaan aangezien opdracht 1 niet bij minor past. De opdrachtgever had opdracht 1 echter wel als prioriteit aangegeven dus we moesten deze week een argumentatie gaan vormen om duidelijk te maken dat opdracht 1 niet passend is als meesterproef.

Ons idee voor opdracht 2 was om een ontsluiting te maken van de huidige Framer-framed database gericht op toegankelijheid voor blind/slechtzienden die een screenreader en gebruikers die genoodzaakt zijn om alleen toetsenbord navigatie te gebruiken.

### conceptualiseren
vanuit het idee dat we opdracht 2 gaan uitvoeren heb ik samen met het team een aantal ideeën geschetst en een mindmap gemaakt om een beeld te krijgen van de opdracht. Ik heb zelf ook een aantal schetsen gemaakt van hoe de flows er uit zou kunnen zien.

<details>
<summary>mindmap</summary>
<img src="https://github.com/user-attachments/assets/dc09bc18-8245-4bb1-9807-be98543ad74c" />
</details>

<details>
<summary>flows</summary>
<img src="https://github.com/user-attachments/assets/0929e9ad-e15b-4e70-9a3f-cb632d5e0e3a" />
</details>

<details>
<summary>concept ideeën</summary>
<img src="https://github.com/user-attachments/assets/1b00bdcc-ac97-44ed-8a4c-7397e53c2931" />
</details>

### database onderzoeken
Deze week ben ik ook begonnen met de database onderzoeken. Ik wou het voorelkaar krijgen om data op te halen en bruikbaar te maken. Ik kwam al gelijk een aantal obstakels tegen, namelijk:

* Er zitten img, iframe en video hard gecodeerd in de content van de database.
* We kunnen niet gemakkelijk bij afbeeldingen van relaties van een object.
* Het is nog niet duidelijk hoe we door de database kunnen navigeren om alle benodigde data voor ons ontwerp op te halen.

Om het eerste probleem op te lossen heb ik gebprobeerd de HTML code die in de cotnent staat te parsen en de elementen te filteren die we niet in het eindproduct willen hebben. Hiervoor heb ik de HTML parser NPM package gebruikt.
<details>
<summary>code elementen uit HTML halen</summary>

```js
function extractImages(htmlString) {
  const imgRegex = /<img[^>]+src="([^">]+)"[^>]*>/gi;
  const imgMatches = [];
  let match;

  // Verzamel alle <img> tags en hun src
  while ((match = imgRegex.exec(htmlString)) !== null) {
    imgMatches.push({
      tag: match[0],   // hele <img ...>
      src: match[1],   // alleen de src
    });
  }

  // Verwijder <img> tags uit de originele content
  const contentWithoutImages = htmlString.replace(imgRegex, '');

  return {
    content: contentWithoutImages.trim(),
    images: imgMatches.map(i => i.src),
  };
}

app
  .use(logger())
  .use('/', sirv('dist'))
  .listen(3000, () => console.log('Server available on http://localhost:3000'));

app.get('/', async (req, res) => {
  const allEvents = [];
  let year = 2005;
  const currentYear = new Date().getFullYear();

  while (year <= currentYear) {
    const url = `https://archive.framerframed.nl/api/get-by-year/${year}/0/200`;
    try {
      const response = await fetch(url);
      const json = await response.json();

      if (json.events && json.events.length > 0) {
        console.log(`Data gevonden voor ${year}`);

        for (const event of json.events) {
          const htmlContent = event.node.content_en || '';
          const root = parse(htmlContent);

          // img tags verzamelsen
          const imgElements = root.querySelectorAll('img');
          const imgSources = imgElements.map(img => img.getAttribute('src'));

          // img verwijder uit content
          imgElements.forEach(img => img.remove());

          // overgebleven content opslaan
          event.node.cleaned_content = root.toString().trim();
          event.node.extracted_images = imgSources;
        }

        allEvents.push(...json.events);
      } else {
        console.log(`Geen data voor ${year}`);
      }
    } catch (error) {
      console.error(`Fout bij ophalen van ${year}:`, error);
    }

    year++;
  }

  const types_nl = new Set();
  const types_en = new Set();
  allEvents.forEach(event => {
  if (event.node?.type_en) types_en.add(event.node.type_en);
  if (event.node?.type_nl) types_nl.add(event.node.type_nl);
  });
  console.log('Alle unieke types:', Array.from(types_nl));
  console.log('Alle unieke types engels:', Array.from(types_en));

  const html = await engine.renderFile('server/views/index.liquid', { allEvents });
  res.send(html);
});
```
</details>

## Week 2

### Dynamisch menu voor statische pagina's
Nu we een idee hebben van wat we willen maken, ben ik begonnen aan het werken aan het ophalen van data en op de juiste plek te plaatsen. Aangezien we momenteel nog niet bij de nieuwe API kunnen die de ontwikkelaar van Framer Framed voor ons maakt heb ik besloten om een dynamisch menu te maken. 

De opdrachtgever heeft aangegeven dat hij graag de statische pagina's van de website die ze momenteel hebben bereikbaar zijn in ons product. Deze pagina's kan ik ophalen met de wordpress API. Deze API geeft id's terug, elke id heeft een link en geeft aan of het een child of parent is voor dropdowns. In de backend haal ik alle pagina's op en filter ik de pagina's die ik niet nodig heb zodat nieuwe statische pagina's automatisch in het menu komen. Ik zorg er ook voor dat de dropdowns dynamisch werken door de childs aan de juiste parents toe te voegen.

<details>
<summary>code dynamisch menu backend</summary>

```js
app.use(async (req, res, next) => {
  try {
    // Pagina-ID's die je wilt uitsluiten uit het menu
    const excludedPageIds = [
      49503, 46253, 45363, 42363, 42391, 42441, 42429, 42387, 42339,
      39909, 35525, 34841, 26211, 25435, 25413, 25323, 24671, 24665,
      25247, 23687, 23247, 22171, 21397, 20873, 20769, 20743, 20247,
      19967, 18555, 18553, 18551, 18549, 17573, 16866, 17081, 16742,
      16735, 15249, 11491, 10877, 10865, 10859, 10851, 10735, 8563,
      8013, 5495, 5483, 5419, 3955, 2668, 1482, 378, 258
    ];

    const response = await fetch('https://framerframed.nl/en/wp-json/wp/v2/pages?per_page=100');
    const allPages = await response.json();

    // Filter 
    const visiblePages = allPages.filter(page => !excludedPageIds.includes(page.id));

    // schildren en parent pages definieren
    const mainPages = visiblePages.filter(page => page.parent === 0);
    const subPages = visiblePages.filter(page => page.parent !== 0);

    // children aan parent toevoegen
    const menu = mainPages.map(parent => ({
      ...parent,
      children: subPages.filter(child => child.parent === parent.id),
    }));

    // Zet menu beschikbaar voor alle views
    res.locals.menu = menu;
  } catch (err) {
    console.error('Fout bij ophalen van menu:', err);
    res.locals.menu = [];
  }

  next();
});

app.get('/', async (req, res) => {
  const html = await renderTemplate('server/views/index.liquid', {title: 'Home'}, res);
  res.send(html);
});

const renderTemplate = async (template, data = {}, res = null) => {
  //menu toevoegen aan de data
  if (res && res.locals.menu) {
    data.menu = res.locals.menu;
  }
  return await engine.renderFile(template, data);
};
```
</details>

<details>
<summary>code dynamisch menu HTML</summary>

```html
<nav>
    <ul>
      {% for item in menu %}
        {% if item.children.size > 0 %}
          <li>
            <details>
              <summary>{{ item.title.rendered | strip_html }}</summary>
              <ul>
                {% for child in item.children %}
                  <li>
                    <a href="{{ child.link }}">{{ child.title.rendered | strip_html }}</a>
                  </li>
                {% endfor %}
              </ul>
            </details>
          </li>
        {% else %}
          <li>
            <a href="{{ item.link }}">{{ item.title.rendered | strip_html }}</a>
          </li>
        {% endif %}
      {% endfor %}
    </ul>
  </nav>
```
</details>

### Data ophalen voor detailpagina
Deze week heb ik ook geprobeerd content op te halen voor de detailpagina voor evenementen van Framer Framed. Elk object in de bibliograph database heeft een uuid, met dit id kan ik alle benodigde content en relaties van het object ophalen. vervolgens laat ik deze content zien met behulp van een liquid template. 

Om bij deze pagina te komen is er momenteel een lijst gemaakt die alle evenementen heeft van een bepaald jaar, deze linkt naar de juiste route voor elke uuid. 

<details>
<summary>code lijst van evenementen</summary>

```html
<ul>
  {% for e in event %}
    <li><a href="/event/{{ e.node.uuid }}">{{ e.node.title_nl }}</a></li>
  {% endfor %}
</ul>
```
</details>

<details>
<summary>code detailpagina content ophalen</summary>

```js
app.get('/event/:event', async (req, res) => {Add commentMore actions
  const uuid = req.params.event;

  try {
    // Haal de node-informatie op via UUID
    const url = `https://archive.framerframed.nl/api/node-by-id/${uuid}`;
    const response = await fetch(url);
    const json = await response.json();

    // Render met opgehaalde node
    return res.send(renderTemplate('server/views/detail.liquid', {
      title: json.node.title_nl || json.node.title_en || 'Event detail',
      event: json.node,
      assets: json.assets || [],
      relations: json.rels || []
    }));
  } catch (error) {
    console.error("Fout bij ophalen event:", error);
    return res.status(500).send('Fout bij ophalen eventgegevens.');
  }
});
```
</details>

<details>
<summary>code detailpagina liquid</summary>

```html
{% block content %}
{% if event.title_nl %}
  <h1>{{ event.title_nl }}</h1>
{% elsif event.title_en %}
  <h1>{{ event.title_en }}</h1>
{% else %}
  <h1>Event detail</h1>
{% endif %}

{% if event.content_nl %}
  <div>{{ event.content_nl }}</div>
{% else %}
  <div>{{ event.content_en }}</div>
{% endif %}Add commentMore actions

<p><strong>Start:</strong> {{ event.date_start }}</p>
<p><strong>Einde:</strong> {{ event.date_end }}</p>

<h2>Gerelateerde personen / relaties:</h2>
<ul>
  {% for rel in relations %}
    {% if rel.node.name %}
      <li>{{ rel.node.name }}</li>
    {% endif %}
  {% endfor %}
</ul>

{% endblock %}
```
</details>


Later deze week heb ik ervoor gezorgd dat de juist data in component werd gezet dat Mathijs heeft gemaakt. in `detail.liquid` wordt nu het component gerenderd:
```
{% render 'server/components/detailObject/detailObject.liquid', event: event, relations: relations %}
```
<details>
<summary>code data in component</summary>

```html
<section class="object">
        <div class="object-background">
            <time datetime="17-05-2024" class="year">17-05-2024</time>
        </div>
        <div class="object-container">
            {% if event.title_nl %}
            <h1 class="event">{{ event.title_nl }}</h1>
            {% elsif event.title_en %}
            <h1 class="event">{{ event.title_en }}</h1>
            {% else %}
            <h1 class="event">Event detail</h1>
            {% endif %}
            <ul>
                {% for rel in relations %}
                {% if rel.node.name %}
                <li>
                    <p class="person">{{ rel.node.name }}</p>
                </li>
                {% endif %}
                {% endfor %}
            </ul>
            {% if event.content_nl %}
            <div class="object-content">{{ event.content_nl }}</div>
            {% else %}
            <div class="object-content">{{ event.content_en }}</div>
            {% endif %}
    </section>
```
</details>


