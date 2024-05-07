# Introductie

### Context
Deze leertaak hoort bij sprint 10 "User Experience". Dit is een leertaak die je individueel of in een team uitvoert voor een opdrachtgever.

### Doel van deze opdracht
Je leert hoe je een interactieve website kan ontwerpen en maken die je met client-side scripting kan verrijken. Hierbij omarmen wij het concept Progressive Enhancement en houden we de focus op User Experience en Performance van de website.
***

# Opdracht Analyse
### Sprintplanning
* Lees de instructies van deze leertaak zorgvuldig door
* Bekijk de verschillende fases van de DLC en wat je per fase gaat doen
* Bekijk de [planning van sprint 10](https://programma.fdnd.nl/data-driven-web/user-experience) en wat je per week gaat doen
* Bespreek met het projectteam wat je aan werk verwacht en maak aantekeningen. (wat komt je bekend voor, wat heb je al vaker gedaan of wat lijkt je lastig)
* Bedenk en schets met je projectteam hoe je User Generated Content client-side kan posten met een fetch.
***

# Oud Ontwerp
Schetsen tijdens de sprint planning (sprint 9):

<img src="https://github.com/KaanKalmi/interactive-functionality/assets/144000125/884d09a7-e068-463d-99f5-41d354aba281" width=450px>

### Design gebaseerd op:

<img src="https://github.com/KaanKalmi/interactive-functionality/assets/144000125/fce90e5f-cead-4074-820f-bde3d34e4566" width=450px>

<img src="https://github.com/KaanKalmi/S10-enhanced-website/assets/144000125/5ed1f0c6-edfa-46bb-87ef-233086fd656d" width=450px>

# Nieuw Ontwerp
### Voorbeeld Dashboard

<img src="https://github.com/KaanKalmi/S10-enhanced-website/assets/144000125/4cc65cf1-ce83-4b09-809d-ff37896e51a6">

### Wat leuke ideeën:
- Thema switch erin toevoegen
- Een cursor following effect eraan toevoegen
***

# Wat ik heb gebouwd
[Hier](https://github.com/KaanKalmi/S10-enhanced-website/commits/main/) staat alles in wat ik heb gedaan per commit.

### Image Responsiveness
<img src="https://github.com/KaanKalmi/S10-enhanced-website/assets/144000125/bc6a923c-5c17-4416-9c14-f184cf52a967" width=75 height=75 display=inline>

```html
<picture>
   <source srcset="https://fdnd-agency.directus.app/assets/<%= sdg.icon %>?format=avif&eight=450&width=450" type="image/avif">
   <source srcset="https://fdnd-agency.directus.app/assets/<%= sdg.icon %>?format=webp&eight=450&width=450" type="image/webp">
   <img src="https://fdnd-agency.directus.app/assets/<%= sdg.icon %>" alt="<%= sdg.title %>" class="sdg">
</picture>
```

### Theme Selection Feature
<img src="https://github.com/KaanKalmi/S10-enhanced-website/assets/144000125/bc6a923c-5c17-4416-9c14-f184cf52a967" width=75 height=75 display=inline>
HTML voor de theme selector:

```html
<div class="theme-switcher">
   <!-- data-theme is een custom data attribute en zorgt ervoor dat je data kan opslaan in een HTML element-->
   <!-- aria-pressed is een ARIA (Accessible Rich Internet Applications) attribute dat aangeeft of de button ingedrukt is of niet-->
   <button data-theme="dark" aria-pressed="true">Dark</button> 
   <button data-theme="forest" aria-pressed="false">Forest</button>
   <button data-theme="light" aria-pressed="false">Light</button>
   <button data-theme="cherry" aria-pressed="false">Cherry</button>
</div>
```
<img src="https://github.com/KaanKalmi/S10-enhanced-website/assets/144000125/7a53ad17-277f-4895-a4bc-09061e941009" width=75 height=75 display=inline>
CSS voor de theme selector:

```css
:root, /* Psuedo class dat de root van het document ( in this case: <html> ) selecteert*/
[data-selected-theme="dark"] { /* Dit is een attribute selector die elk element selecteert met de value 'dark' voor het data-selected-theme*/
    --text:#e9e8ec;
    --bg:#0d0b12;
    --prim:#ae9ed5;
    --sec:#412684;
    --accent:#794ee1;
}

[data-selected-theme="forest"] { /* Dit is een attribute selector die elk element selecteert met de value 'forest' voor het data-selected-theme*/
    --text:#f0f0f0;
    --bg:#0c130f;
    --prim:#9adab7;
    --sec:#1c9453;
    --accent:#2cf588;
}

[data-selected-theme="light"] { /* Dit is een attribute selector die elk element selecteert met de value 'light' voor het data-selected-theme*/
    --text: #0d0a0a;
    --bg: #FEFEFE;
    --prim: #B2AC88;
    --sec: #c1c5b1;
    --accent: #a0b095;
}

[data-selected-theme="cherry"] { /* Dit is een attribute selector die elk element selecteert met de value 'cherry' voor het data-selected-theme*/
    --text:#0a151a;
    --bg:#fff7f7;
    --prim:#D2042D;
    --sec:#fc77f0;
    --accent:#fc4672;
}
```

<img src="https://github.com/KaanKalmi/S10-enhanced-website/assets/144000125/b1d11003-b2fc-44e8-925a-81a1bb994932" width=75 height=75 display=inline>
Javascript voor de theme selector feature:

```JS
// Definieer een selector voor de knop die momenteel wordt ingedrukt
const pressedButtonSelector = '[data-theme][aria-pressed="true"]';

// Definieer het standaardthema
const defaultTheme = 'dark';

// Functie om een ​​bepaald thema toe te passen
const applyTheme = (theme) => {
  // Zoek de knop die bij het opgegeven thema hoort
  const target = document.querySelector(`[data-theme="${theme}"]`);
  
  // Stel het geselecteerde thema in op het root-HTML-element
  document.documentElement.setAttribute("data-selected-theme", theme);
  
  // Laat de momenteel ingedrukte knop los
  document.querySelector(pressedButtonSelector).setAttribute('aria-pressed', 'false');
  
  // Druk op de knop die bij het opgegeven thema hoort
  target.setAttribute('aria-pressed', 'true');
};

// Functie voor het afhandelen van de themaselectiegebeurtenis
const handleThemeSelection = (event) => {
  // Haal het doel van het evenement op (de knop waarop is geklikt)
  const target = event.target;
  
  // Controleer of de knop momenteel is ingedrukt
  const isPressed = target.getAttribute('aria-pressed');
  
  // Haal het thema op dat aan de knop is gekoppeld
  const theme = target.getAttribute('data-theme');        
  
  // Als de knop momenteel niet wordt ingedrukt, pas dan het bijbehorende thema toe en sla het op in de lokale opslag
  if(isPressed !== "true") {
    applyTheme(theme);
    localStorage.setItem('selected-theme', theme);
  }
}

// Functie om het initiële thema in te stellen wanneer de pagina wordt geladen
const setInitialTheme = () => {
  // Haal het opgeslagen thema op uit de lokale opslag
  const savedTheme = localStorage.getItem('selected-theme');
  
  // Als er een opgeslagen thema is en dit niet het standaardthema is, pas het dan toe
  if(savedTheme && savedTheme !== defaultTheme) {
    applyTheme(savedTheme);
  }
};

// Roep de functie aan om het initiële thema in te stellen
setInitialTheme();

// Verkrijg het themawisselaarelement
const themeSwitcher = document.querySelector('.theme-switcher');

// Verkrijg alle knoppen in de themawisselaar
const buttons = themeSwitcher.querySelectorAll('button');

// Voeg aan elke knop een klikgebeurtenislistener toe om de themaselectie af te handelen
buttons.forEach((button) => {
   button.addEventListener('click', handleThemeSelection);
});
```


### Cursor following effect:

<img src="https://github.com/KaanKalmi/S10-enhanced-website/assets/144000125/bc6a923c-5c17-4416-9c14-f184cf52a967" width=75 height=75 display=inline>
HTML voor de Cursor effect:

```html
<div id="blob"></div>
<div id="blob-blur"></div>
```

<img src="https://github.com/KaanKalmi/S10-enhanced-website/assets/144000125/7a53ad17-277f-4895-a4bc-09061e941009" width=75 height=75 display=inline>
CSS voor de Cursor effect:

```css
#blob {
	position: absolute;
	top: 50%;
	left: 50%;
	translate: -50% -50%;
    z-index: -1;
	filter: blur(calc(175px/2.15));
	border-radius: 50%;
	background: var(--blob-color);
	width: 175px;
	height: 175px;
}

#blob-blur {
	position: absolute;
	z-index: -1;
    backdrop-filter: blur(22px);
	width: 100%;
	height: 100%;
}
```

<img src="https://github.com/KaanKalmi/S10-enhanced-website/assets/144000125/b1d11003-b2fc-44e8-925a-81a1bb994932" width=75 height=75 display=inline>
Javascript voor de Cursor effect:

```JS
document.body.onmousemove = function(event) { // wanneer muis beweegt doe:
    var blob = document.getElementById('blob'); // zoek element met id 'blob'
    blob.style.left = event.clientX + 'px'; // verander de x positie van 'blob' naar de x positie van de muis
    blob.style.top = event.clientY + 'px'; // verander de y positie van 'blob' naar de y positie van de muis
}
```
***

# Tests
### Stappenplan
1. Test de performance van jouw project, maak issues aan en documenteer je bevindingen in de wiki.
1. Test jouw project op meerdere devices en browsers, maak issues aan en documenteer je bevindingen in de wiki.
1. Test de toegankelijkheid van jouw project, maak issues aan en documenteer je bevindingen in de wiki.
1. Test de bruikbaarheid van jouw project, maak issues aan en documenteer je bevindingen in de wiki.

### Image responsiveness test
JPG formaat:

<img src="https://github.com/KaanKalmi/S10-enhanced-website/assets/144000125/1eff792d-5599-4f74-b620-9dc84ba6d808" width=750>

AVIF formaat + resized:

<img src="https://github.com/KaanKalmi/S10-enhanced-website/assets/144000125/bc0c0c02-8e88-431a-b811-a26372e345a1" width=750>

***

### Accessibility

<img src="https://github.com/KaanKalmi/S10-enhanced-website/assets/144000125/72370f80-5417-4ddd-91d6-c3b08cdd6bdc" width=750>

Ik moet nog de thema dopdown menu veranderen hij zit namelijk nu in een list een div en in de div een list item wat niet echt accessible is voor screenreaders. Ook moet ik de thema keuze server-side opslaan ipv client-side.

# Project Integratie

***

# Definitions Of Done
Deze opdracht is done als:

Je hebt een website ontworpen en gemaakt met Node, Express en EJS en een REST API

- [x] Je website is online gepubliceerd
- [x] Je hebt je proces bijgehouden in de Wiki
- [ ] Je toont aan dat je in de **analysefase** verschillende methoden en technieken hebt ingezet om te inventariseren wat er moet gebeuren
- [ ] Je toont aan dat je in de **ontwerpfase** verschillende methoden en technieken hebt ingezet die ervoor zorgen dat je precies weet wat je moet bouwen
- [x] Je toont aan dat je in de **bouwfase** verschillende server-side en client-side methoden en technieken hebt ingezet om het ontwerp te realiseren
- [ ] Je toont aan dat je in de **testfase** verschillende methoden en technieken hebt ingezet om te testen of jouw website voldoet aan standaarden en gebruiksvriendelijk is
- [x] Je hebt client-side Javascript gebruikt om de interface te verrijken