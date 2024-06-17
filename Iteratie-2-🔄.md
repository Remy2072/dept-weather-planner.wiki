## Analyseren 🧐

### Principes & Conventies
Ik heb verschillende principes & conventies gebruikt tijdens dit project n di gebruik ik ook bij ieder component om het op te bouwen zo is het een mooi project wat denkt aan alle soorten users.

- Mobile first
- Progressive enhancement
- Indenting 4 spaces / 2 tabs
- Px to REM 

## Bouwen 🛠️
In week 2 heb ik de laatste twee componenten gemaakt. Ik begon met alles hard code erin te zetten zodat de styling er was en zodat de website aangevuld was voor de presentatie. Verder in de week ben ik begonnen met data ophalen en een heleboel schoonheidsfoutjes in de code weg te halen zodat de site en netter uit zag.

### EJS
Hier zie je een stukje ejs waar ik het huidige weer ophaal en een lijst toon met allemaal activiteiten voor bepaalde weersomstandigheden.  
```ejs
<section data-scroll-theme class="area-3">
    <div class="content-wrapper">
        <div class="widget">
            <h3 class="widget-temp"><%= weather3.temp %>˚</h3>
            <div>
                <h4 class="widget-heading"><%= weather2[1].title %></h4>
                <p class="widget-text"><%= weather2[1].description %></p>
            </div>
        </div>
        <div class="activities">
            <h5 class="activities-heading">Some things you could do:</h5>
            <% activities2.forEach(activities2 => { %>
            <ul class="activities-list">
                <li class="list-item">
                    <img class="list-img" src="<%= activities2.mainImageUrl %>" alt="foto van activiteit">
                    <div class="list-container">
                        <h6 class="list-title"><%= activities2.title %></h6>
                        <p class="list-description" maxlength="50"><%= activities2.shortDescription %></p>
                        <hr class="list-line">
                    </div>
                </li>
            </ul>
            <% }); %>
        </div>
    </div>
</section>
```
### CSS
De css was niet zo spannend hier toon ik wel hoe ik mobile first de widget heb gemaakt.
```css
.widget {
    background-color: var(--rose);
    width: 100%;
    height: auto;
    border-radius: 6px;
    padding: 1.25rem;
}

.widget-temp {
    font-size: 5.625rem;
    font-weight: 500;
}

.widget-heading {
    margin-top: 10px;
    font-size: var(--heading-6);
    font-weight: 500;
    line-height: 1.6;
}

.widget-text {
    margin-top: 10px;
    font-weight: 400;
    max-width: 90%;
    line-height: 1.8;
}
```

## Node
Hier wordt het wat interessanter, ik moest de data uit de database manipuleren zodat ik het goed kon krijgen voor mijn site, want het werd niet helemaal goed aangeleverd (expres) Hierin laat ik dan ook zien dat ik ervoor zorg dat alle graden worden omgerekend naar Celsius en word het woord Celsius ook veranderd naar de huidige graden. 
```js
if (weather.temperature.metric === "FAHRENHEIT") {
        // Convert Fahrenheit to Celsius
        weather.temperature.temp = ((weather.temperature.temp - 32) * 5) / 9;
    }

    const updatedWeatherInfo = weather.weatherInfo.map((info) => {
        const titleWithTemp = info.title
            .replace("{{ CELCIUS }}", "~ " + weather.temperature.temp)
            .replace("°C", " °");
        return { ...info, title: titleWithTemp };
    });

    weather.weatherInfo = updatedWeatherInfo;
``` 

### JavaScript
Dit hoorde niet bij de opdracht maar dit vond ik zelf pleasurable, ik heb ervoor gezorgd dat je op mobiel een theme-color hebt van de achtergrond. Ik heb verschillende achtergrond kleuren als je scrollt op de site en de theme-color gaat daar in mee zodat het een mooi geheel is.
```js
function throttle(func, timeFrame) {
    var lastTime = 0;
    return function(...args) {
        var now = new Date().getTime();
        if (now - lastTime >= timeFrame) {
            func(...args);
            lastTime = now;
        }
    };
}

const ogColor = document.querySelector('meta[name="theme-color"]')?.getAttribute('content');

const handleScroll = throttle(() => {
    const targets = document.querySelectorAll('[data-scroll-theme]')
    const isTop = Array.from(targets).map((target) => {
        const rect = target.getBoundingClientRect();
        if (rect.y > 1) {
            return null;
        }
        return {
            target,
            rect
        }
    }).filter(Boolean).sort((a, b) => b.rect.y - a.rect.y)[0]
    if (isTop) {

        const color = window.getComputedStyle(isTop.target).getPropertyValue('background-color')
        console.log(color)
        if (color) {
            document.querySelector('meta[name="theme-color"]')?.setAttribute('content', color);
        }
    } else if (ogColor) {
        document.querySelector('meta[name="theme-color"]')?.setAttribute('content', ogColor);
    }
}, 100)
```
## Integreren ⚙️
Ik heb eigenlijk precies hetzelfde gewerkt als in week 1 maar ik heb de website ook live gezet.
[live link](https://dept-r-weather-planner.onrender.com/)

### Testen 👨‍🔬
In de testfase controleer je of jouw aanpassingen werken zoals bedoeld en pas je zo nodig jouw ontwerp of de code aan om te beantwoorden aan jouw bevindingen.

User Testing
Ik heb een gebruikers test gedaan voor mijn website om erachter te komen of het duidelijk genoeg is om door de pagina heen te gaan en de juiste functies te vinden.

Testplan
Taken:

Scrollen door de site
Wat denk je wat de bedoeling is van deze site.
Wat voor weer is het.
Wat zijn dingen die je kan doen.
Wat zijn dingen die je niet kan doen.

Testresultaten
Ik heb de gebruikerstest gedaan met: Jaymar

### Jay feedback 

### Wat kan je doe op deze site
Je kan het weer bekijken en je krijgt recomendstions over activiteiten

### Hoeveel graden is het nu
ik zag boven aan gelijk dat het 47 graden is 

### Welke activiteiten kan je met dit weer doen
momenteel is het nog niet gestoffeerd en zie ik dat je alles kan doen met elke weersomstandigheden

### Zelf testen
Ik heb alle ejs bestanden gehaald door de w3c validator om te kijken of mijn html goed was gelukkig klopte alles en kon ik verder. Ik heb verschillende stukjes code in area-2 wel opnieuw moeten maken omdat ik iedere x met een betere oplossing kwam omdat het toch niet 100% perfect was. Daarnaast heb ik bij ieder gedeelte de test fases van week 1 aangehouden.