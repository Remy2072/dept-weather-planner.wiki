## Analyseren 🧐
In week 3 moesten we elkaar code refactoren Mohammed keek naar mijn bestanden liep er zorgvuldig doorheen. Uiteindelijk heeft hij een pull request gemaakt die ik heb bekeken en vervolgens heb doorgevoerd.

### Principes & Conventies
Ik heb verschillende principes & conventies gebruikt tijdens dit project n di gebruik ik ook bij ieder component om het op te bouwen zo is het een mooi project wat denkt aan alle soorten users.

- Mobile first
- Progressive enhancement
- Indenting 4 spaces / 2 tabs
- Px to REM 

## Bouwen 🛠️
Alle componenten waren al gebouwd aan het einde van week 2, ik heb er wel voor gezorgd dat de datum van utc naar de dag met de datum is veranderd.

### EJS
Zoals je ziet haal ik hier data op uit de api en die laad ik in in mijn ejs bestand. forecast.dayOfWeek heb ik zelf aangemaakt omdat we de datum in utc kregen en we moesten het converten naar de huidige data.
```ejs
    <div class="content-wrapper">
        <ul class="ul-container">
            <li><h2 class="heading-forecast">Upcoming 5 days</h2></li>
            <% forecast2.forEach(forecast => { %>
            <div class="forecast-info-border">
                <li class="forecast-info">
                    <p class="forecast-datum"><%= forecast.dayOfWeek %></p>
                    <ul class="forecast-ul">
                        <li class="temp"><%= forecast.minTemp %>° / <%= forecast.maxTemp %>°</li>
                        <li class="water"><%= forecast.precipitation %>mm</li>
                        <li class="wind"><%= forecast.windDirection %></li>
                    </ul>
                </li>
            </div>
            <% }); %>
        </ul>
    </div>
```

### Node
In deze array maak ik de nieuwe dagen en maanden aan, daar onder maak ik variable waarmee ik die array's aan roep.
```js
if (Array.isArray(forecast.forecast)) {
        const days = [
            "Sunday",
            "Monday",
            "Tuesday",
            "Wednesday",
            "Thursday",
            "Friday",
            "Saturday",
        ];
        const months = [
            "Jan",
            "Feb",
            "Mar",
            "Apr",
            "May",
            "June",
            "July",
            "Aug",
            "Sept",
            "Oct",
            "Nov",
            "Dec",
        ];

        forecast.forecast.forEach((forecast) => {
            // Get the date of forecast
            const d = new Date(forecast.date);
            // Get the day of forecast
            const day = days[d.getUTCDay()];
            // Get the date of forecast
            const date2 = d.getDate(forecast.date);
            // Get the month of forecast
            const month = months[d.getMonth()];
            forecast.dayOfWeek = day + " " + date2 + "th " + month;
        });
    }
```

## Observer &  transitions.
Van de docent kreeg ik de opdracht om gebruik te maken van een observer en een view transition. Ik heb de opdarachten samengevoegd en een interactie gemaakt.
```
document.body.classList.remove('no-js');

const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
        if (entry.isIntersecting) {
            entry.target.classList.add("show");
        }
    });
});
```

## Testen 👨‍🔬
Ik heb een lighthouse test gemaakt, de score was redelijk maar kon beter het was een totaal van 87. Daarnaast heb ik ook een lighthouse test gedaan op performence, die score was wel hoog een totaal van 93. Verder heb ik ook na de sprint review een user test gedaan met een senior developer van dept. Hij vond dat de site er goed uit zag maar een kleine bug kon ik beter oplossen door de submit forms een minimale pixels grootte te geven 16px daardoor kon het sumbit form niet inzoomen op iphone als je er op klikt.

## Sprint review met DEPT 
Afgelopen donderdag was ik samen met mijn team naar het kantoor gegaan van dept, daar hebben wij onze projecten gepresenteerd en kregeven we feedback op de site en op de code. Ze vonden dat ik het heel goed had gemaakt het leek 1 op 1 van het design. Verder vonden ze de code heel netjes.