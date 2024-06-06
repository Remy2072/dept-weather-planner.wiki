## Analyseren 🧐
In de analyseer fase haal ik de benodigde informatie bij elkaar zodat ik een gestructureerd en overzichtelijk project heb.

### Projectbord
Ik maak gebruik van een projectbord, in het projectbord hou ik mijn voortgang bij doormiddel van user-story's.
<br>
[Link naar projectbord](https://github.com/users/Remy2072/projects/4)

### API
In dit project maken we gebruik van de API van DEPT®. Van DEPT® kregen we ook en getailleerde instructie hoe we gebruik moeten maken van de API
<br>
[API instructie](https://dtnl-frontend-case.vercel.app/fdnd)

### Ontwikkelomgeving 
Ik ga de code schrijven in de Visual Studio Code-editor. Daarin kloon ik deze repository en installeer ik **NPM**, **Node.js**, en **Nodemon**. Vervolgens ga ik de skeletstructuur van het project in elkaar zetten, zodat ik meteen aan de slag kan.

### Briefing / Debriefing 
Op 3 juni zijn mijn team en ik naar DEPT® geweest. We kregen een rondleiding en een presentatie over het bedrijf. Daarna heeft DEPT® de opdracht uitgelegd en hebben we als team een briefing/debriefing geschreven.
<br>
[Briefing _ Debriefing _ DEPT®.pdf](https://github.com/user-attachments/files/15567875/Briefing._.Debriefing._.DEPT.pdf)

## Ontwerpen ✏️
DEPT® heeft voor ons al een gedetailleerd design gemaakt in Figma.

### Figma design | style guide
[Figma link](https://www.figma.com/file/OF6FD9FgurzKTF6kw9Utk5/Dept-case---extended-version)

### Breakdown
Voor de web pagina heb ik samen met mijn team een breakdown gemaakt zodat we een duidelijk idee hebben wat we nodig hebben kwa html css en js
![571ce64f_1](https://github.com/Remy2072/proof-of-concept/assets/70781820/573d1df4-8c61-4fb1-8436-e211c056c596)

## Bouwen 🛠️
Ik heb 2 componenten kunnen bouwen in de eerste week het eerste component is een blok die voor een gedeelte blauw is waar tekst op staat en het andere component is een footer.

### EJS
```ejs
<section class="area-1">
    <div class="content-wrapper">
        <img src="/img/dept.svg" alt="DEPT® logo">
        <h1>DEPT® weather planner</h1>
        <div class="read-more-container">
            <div class="read-more">
                <p>
                    Picture this: an application that doesn't just tell you the weather, 
                    but also helps you plan your activities around it. Imagine knowing exactly the perfect day to plan that hike, 
                    or when to avoid the outdoor concert due to an unexpected shower. That's exactly what the Dept Weather Planner offers you.
                    <span class="read-more-text">
                        Built with cutting-edge technologies, our weather planner brings you accurate, real-time weather data with a slick and user-friendly interface. 
                        But it's not just a weather app; it's an intuitive daily planner that syncs with the weather. With a range of activities to choose from, 
                        it suggests the best options based on current and forecasted weather conditions. 
                    </span>
                </p>
                <button class="read-more-btn">Read less</butt>
            </div>
        </div>
    </div>
 </section>
```
### CSS
```css
/* Grid area 1 */
.area-1 {
    display: flex;
    justify-content: flex-end;
    grid-area: area-1;
    background-color: var(--purple);
    padding: 1rem;
}

.content-wrapper {
    width: 100%;
}

h1 {
    margin-top: 4.375rem;
    font-size: var(--heading-4);
    color: var(--white);
    font-weight: 400;
}

.read-more {
    margin-top: 1.875rem;
    color: white;
    font-weight: 100;
    line-height: 1.8;
}

.read-more-text {
    display: inline-block;
    margin-top: 1.875rem;
}

.read-more-text--show {
    display: none;
}

.read-more-btn {
    border: none;
    color: var(--white);
    cursor: pointer;
    font-weight: 100;
    font-size: 1rem;
    display: inline-block;
    border-bottom: 0.5px solid var(--white);
    background-color: transparent;
}
```
### JAVASCRIPT
```js
// Area 1 read more button
document.querySelector('.read-more-container').addEventListener('click', event => {
    const target = event.target;

    if (!target.classList.contains('read-more-btn')) return;

    const container = target.closest('.read-more-container');
    const text = container.querySelector('.read-more-text');

    text.classList.toggle('read-more-text--show');

    target.textContent = target.textContent === 'Read more' ? 'Read less' : 'Read more';
});
```
### NODE
```node
// Import necessary npm packages
import express from 'express';
import fetchJson from './helpers/fetch-json.js';

// Define API URLs
const apiUrl = 'https://dtnl-frontend-case.vercel.app/api/';
const forecastUrl = `${apiUrl}get-forecast`;
const currentWeatherUrl = `${apiUrl}get-weather`;
const thingsToDoUrl = `${apiUrl}get-things-to-do`;

// Create a new express app
const app = express();

// Set ejs as the template engine and define views directory
app.set('view engine', 'ejs');
app.set('views', './views');

// Serve static resources from 'public' directory
app.use(express.static('public'));

// Enable URL-encoded data parsing
app.use(express.urlencoded({ extended: true }));

// Define the route for the home page
app.get('/', async (req, res) => {
  try {
    const [forecastData, currentWeatherData, thingsToDoData] = await Promise.all([
      fetchJson(forecastUrl),
      fetchJson(currentWeatherUrl),
      fetchJson(thingsToDoUrl)
    ]);

    res.render('index', {
      allcast: forecastData.forecast || [],
      weather: currentWeatherData.temperature || [],
      weatherinfo: currentWeatherData.weatherInfo || {},
      thingsToDo: thingsToDoData.activities || []
    });
  } catch (error) {
    console.error('Error fetching data:', error);
    res.status(500).send('Error fetching data.');
  }
});

// Set the port number for the express app
const port = process.env.PORT || 8000;
app.set('port', port);

// Start the express server and log the port number
app.listen(port, () => {
  console.log(`Application started on http://localhost:${port}`);
});
```

## Integreren ⚙️

### Commits 
Ik heb tijdens de eerste week aardig wat commits gemaakt. Ik heb een version systeem bedacht waardoor de commits netjes blijven en leesbaar. Iedere keer dat ik een stukje van de site af heb dan maak ik er een commit van.
<img width="1279" alt="Scherm­afbeelding 2024-06-06 om 21 58 17" src="https://github.com/Remy2072/proof-of-concept/assets/70781820/86bea61f-9963-45da-ae58-c15952796917">

### Live link
Ik heb de website nog niet live gezet, ik ben momenteel aan het zoeken naar een goede gratis hosting die niet traag is.

## Testen 👨‍🔬
In deze week heb ik op meerdere manieren getest. 

### User test 
De user test verliep goed met je toetsenbord alleen kom je overal goed doorheen en kan je alle interactieve delen gebruiken.

### Responsive 
De website was responsive op alle versies zo werkten het op mobiel tablet en desktop.

### Lighthouse test
De lighthouse test was netjes ik miste alleen een label maar voor de rest was de score meer dan prima.
<img width="1792" alt="Scherm­afbeelding 2024-06-06 om 22 04 24" src="https://github.com/Remy2072/proof-of-concept/assets/70781820/26389ada-55ed-4ac7-8c70-4edabc405359">