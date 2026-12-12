# Algoritmlabbet

Algoritmlabbet is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://algoritmlabbet.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/algoritmlabbet

> Följ kod steg för steg, styr en robot och ett trafikljus, hitta buggar och jämför sorteringsalgoritmer. Programmering för åk 7–9.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Följ kod steg för steg, styr en robot och ett trafikljus, hitta buggar och jämför sorteringsalgoritmer. Programmering för åk 7–9.

![Algoritmlabbet](https://www.skolappar.org/images/cb44eb6d53d1c43547466a4e4a5eba52.png)

**Spela:** https://algoritmlabbet.skolappar.org · **På Skolappar:** [skolappar.org/app/algoritmlabbet](https://www.skolappar.org/app/algoritmlabbet) · öppen källkod (MIT)

## Om appen

Algoritmlabbet tränar programmering med en enkel pseudokod på svenska: sekvens, val (om/annars), loopar, variabler och funktioner. Eleven gissar först vad ett program gör och stegar sedan igenom det rad för rad, med variablerna och utskriften synliga. Eleven bygger också program för en robot och styr ett trafikljus med sensorer (knapp, bilräknare, klocka). En tidslinje visar resultatet och varnar för farliga lägen. Dessutom hittar och rättar eleven buggar i program som skriver fel, sorterar själv med bubbelsortering och ser den tävla mot merge sort i antal jämförelser. Allt fungerar med fingret på mobil och iPad, utan konto.

Lgr22: MA.7-9.2.5, MA.7-9.2.2, TK.7-9.2.2. Gratis, utan konto och utan reklam.

## Läroplanen

Algoritmlabbet följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 7–9 – Algebra:** Variablers användning i algebraiska uttryck, formler, ekvationer och funktioner. (MA.7-9.2.2)
- **Matematik, åk 7–9 – Algebra:** Programmering i visuell och textbaserad programmeringsmiljö. Hur algoritmer skapas, testas och förbättras vid programmering. (MA.7-9.2.5)
- **Teknik, åk 7–9 – Tekniska lösningar:** Tekniska lösningar för styrning och reglering med hjälp av elektronik och olika typer av sensorer. Hur tekniska lösningar som utnyttjar elektronik kan programmeras. Begrepp som används i samband med detta. (TK.7-9.2.2)

## Om Skolappar

Algoritmlabbet är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Algoritmlabbet körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Stationerna

1. **Följ koden** – förutsäg vad ett program gör (sekvens, variabler, om/annars, loopar, funktioner) och
   stega sedan igenom det rad för rad med variablerna och utskriften synliga.
2. **Robotbanan** – bygg ett program med block (gå fram, sväng vänster/höger, upprepa) som tar roboten till
   flaggan. Kör, se var den krockar, rätta. Banorna slumpas och blir längre.
3. **Trafikljuset** – fyll i luckan i ett styrprogram för ett trafikljus med sensorer (knapp, bilräknare,
   klocka) och kör det. Tidslinjen visar resultatet och varnar för farliga lägen.
4. **Hitta buggen** – programmet skriver fel. Tryck på raden med felet och välj rättningen.
5. **Sortera** – var bubbelsorteringen för hand och räkna jämförelserna, och se sedan bubbelsortering och
   merge sort tävla på 10, 30 och 100 tal.
6. **Slutquiz** – åtta blandade frågor med förklaring.

## Filerna

- `lang.js` – en liten tolk för appens svenska pseudokod: kör programmet och sparar varje steg (rad, variabler, utskrift, tid).
- `app.js` – innehållet och stationerna. `core.js` – startmallens motor (stjärnor, ljud, quiz, resultat).
- `index.html`, `style.css`, `icon.svg`, `manifest.webmanifest`.

Kodsnutten `kotten.js` rapporterar `round_start`, `level`, `hint`, `round_done` och `sound_off`. Inget annat
lämnar enheten; stjärnorna sparas i `localStorage`.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
