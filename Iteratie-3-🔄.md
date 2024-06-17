## Analyseren 🧐
In week 3 moesten we elkaar code refactoren Mohammed keek naar mijn bestanden liep er zorgvuldig doorheen. Uiteindelijk heeft hij een pull request gemaakt die ik heb bekeken en vervolgens heb doorgevoerd.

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

## Testen 👨‍🔬
Alles wat ik heb getest heb ik lokaal getest ik heb geen errors gekregen.