Fenna de Wilde is een Creative Frontend Developer en Werkt momenteel bij Bakken & Baek, een Noorse tech-driven design studio. Deze Digitial agency is gefocust op branding strategie en e-commerce. 

In de digitale wereld krijgen esthetiek en vloeiende animaties vaak alle aandacht. Toch is er een cruciaal aspect vaak over het hoofd gezien, maar wel volle aandacht van toegankelijkheid verdient. 

De stack waar Fenna De Wilde mee werkt

<img width="900" alt="Screenshot 2024-01-24 at 21 14 22" src="https://github.com/mcphendriks/we-love-web-app/assets/106346778/28af29bb-e200-4e5e-b825-0c7e2b1b12af">



## Accessibly == Toegankelijkheid

Dingen die Fenna altijd probeert toe te passen:

- Focus state voor toetsen board gebruikers
- Aria Attributes
- Toegankelijke carousel
- Focus guards en ecs key configuration voor modals en overlays
- Goede kleuren contrasten, lettergroottes en  lijngroottes
- Alt-text voor afbeelding
- Correcte semantiek
- Aria labels voor links

 Niet alle gebruikers bedienen een interface met een muis of touch input: sommigen maken gebruik van keyboard navigatie, waaronder mensen met motorische beperkingen en ook degenen die afhankelijk zijn van screenreaders. Focus states geven visuele feedback over het geselecteerde element en verbeteren de keyboard navigatie. 

<img width="500" alt="Screenshot 2024-01-24 at 21 15 06" src="https://github.com/mcphendriks/we-love-web-app/assets/106346778/d341e4a2-fc02-4c0c-a13c-7cb9edca22a6">

<img width="500" alt="Screenshot 2024-01-24 at 21 14 56" src="https://github.com/mcphendriks/we-love-web-app/assets/1063


Je kunt een focus state toevoegen door **:focus-visible** te gebruiken, een recentere pseudo-class die specifiek gericht is op elementen die focus ontvangen via het toetsenbord of een ander invoermiddel dat opzettelijke focus suggereert.

Soms geef je misschien de voorkeur aan een **custom focus** state voor een element in plaats van de standaard styling. Hiervoor hebben we de .custom-focus class geïntroduceerd. Wanneer toegepast op een element, wordt het uitgesloten van de standaard focus style, waarna je de custom focus style kunt implementeren. 

<img width="400" alt="Screenshot 2024-01-24 at 21 18 28" src="https://github.com/mcphendriks/we-love-web-app/assets/106346778/799b6fc7-d876-4aa3-b113-4ce7cfbb9c09">

<img width="400" alt="Screenshot 2024-01-24 at 21 18 22" src="https://github.com/mcphendriks/we-love-web-app/assets/106346778/f7ebb711-9b8a-4a44-90ba-80bfc117c94f">


Het `:focus` pseudo-element wordt toegepast op een element wanneer het focus heeft, ongeacht hoe de focus werd geactiveerd. Dit kan zijn door te klikken met de muis, te navigeren met het toetsenbord, of door een andere vorm van input.

Het `:focus-visible` pseudo-element is een recentere toevoeging die alleen van toepassing is wanneer een element focus krijgt via het toetsenbord of een ander invoermiddel dat opzettelijke focus suggereert. Hierdoor kunnen ontwikkelaars de focus-stijlen beperken tot situaties waarin ze het nuttigst zijn, zoals bij toetsenbordnavigatie, en ze vermijden in situaties waarin ze mogelijk als storend worden ervaren, zoals bij muis- of aanraakinteracties.

Het `:focus` pseudo-element wordt vaak gebruikt voor algemene focus-stijlen, terwijl `:focus-visible` meer wordt gebruikt om toegankelijkheidsgerichte stijlen te leveren voor gebruikers die navigeren met het toetsenbord of vergelijkbare invoermethoden.

 Als elke developer het goed in zn hoofd heeft zitten dat elk focusbaar element kont een :focus-visible state moet hebben, dan is het beter om geen globale styling te gebruiken, maar het per element te definiëren. Ook is het het uidelijkst als je in ieder geval altijd een outline te gebruiken. 

<img width="525" alt="Screenshot 2024-01-24 at 21 19 05" src="https://github.com/mcphendriks/we-love-web-app/assets/106346778/e1a3f562-2619-4ed0-b680-6ae34dea0b54">


 ARIA (Accessible Rich Internet Applications) attributes en roles geven aanvullende informatie aan hulptechnologieën over het gedrag en de structuur elementen. Er zijn heel veel verschillende rollen en attributen, maar laten we eens inzoomen op een handvol die we gebruiken op de Phantom website. 

ARIA-label Het aria-label attribuut geeft een label of beschrijvende tekst voor elementen die geen zichtbaar label hebben. Het is vooral handig voor ui-elementen zoals buttons met icons of gevallen waarin de zichtbare tekst alleen niet genoeg context biedt. 

<img width="400" alt="Screenshot 2024-01-24 at 21 19 56" src="https://github.com/mcphendriks/we-love-web-app/assets/106346778/b446c872-1b1e-486d-8d2b-5c5161759b8d">

<img width="400" alt="Screenshot 2024-01-24 at 21 19 49" src="https://github.com/mcphendriks/we-love-web-app/assets/106346778/b3c184d3-4306-47bc-963b-2d8dad6941d7">

<img width="400" alt="Screenshot 2024-01-24 at 21 19 56" src="https://github.com/mcphendriks/we-love-web-app/assets/106346778/b2155319-c75b-4c5a-8f70-6cde8819b23b">


 De aria-controls attribuut wordt gebruikt om een bedieningselement te koppelen aan het element dat het controleert. Hierdoor kunnen screenreaders de verbinding begrijpen en meer context bieden aan gebruikers. Pas dit attribuut toe op het element dat dient als de bediening (zoals een button, link, of tab) en verwijs naar de ID van het element dat het beheert (bijv een dropdown, of tab panel). 

<img width="600" alt="Screenshot 2024-01-24 at 21 22 08" src="https://github.com/mcphendriks/we-love-web-app/assets/106346778/8496f237-608d-49d8-9b4c-e0d3828946c3">

<img width="600" alt="Screenshot 2024-01-24 at 21 22 44" src="https://github.com/mcphendriks/we-love-web-app/assets/106346778/c8635735-f76e-4db3-8e13-1e3da43b7900">


JavaScript maakt dynamische wijzigingen mogelijk zonder de hele pagina te herladen. Voor mensen die kunnen zien, zijn deze updates direct zichtbaar. Maar voor blinden die een schermlezer gebruiken, worden nieuwe berichten niet automatisch voorgelezen. 

Het Aria-live attribuut vertelt screen readers om dynamische verandering (onmiddelijk) aan te kondigen en kent 3 waardes.

<img width="600" alt="Screenshot 2024-01-24 at 21 23 25" src="https://github.com/mcphendriks/we-love-web-app/assets/106346778/8a7b674e-c4c5-4842-b80a-e2134167e87e">


Het `aria-live` attribuut wordt vaak samen met het `aria-atomic` attribuut gebruikt. Het `aria-atomic` attribuut heeft twee mogelijke waarden:

- `false` (standaard): In dit geval kondigen schermlezers alleen de veranderde node (het deel van de pagina dat is veranderd) aan.
- `true`: Schermlezers introduceren het gehele veranderde gebied als één geheel. Dit betekent dat als een deel van een groter gebied verandert, de schermlezer het hele gebied opnieuw zal aankondigen, niet alleen het deel dat is veranderd.

Dus, door deze twee attributen te gebruiken, kunnen ontwikkelaars bepalen hoe schermlezers reageren op dynamische veranderingen op een webpagina, om de toegankelijkheid voor gebruikers die schermlezers gebruiken te verbeteren.

- false (standaard): Screenreaders introduceren alleen de gewijzigde node(
- true: Screenreaders introduceren het gehele gewijzigde gebied als één geheel
    
  
<img width="600" alt="Screenshot 2024-01-24 at 21 23 46" src="https://github.com/mcphendriks/we-love-web-app/assets/106346778/acb5b15c-d522-4739-a934-595cc28d0aa0">

    
### Toegankelijke Carousels:
    
Aangezien carousels vrijwel altijd aanwezig zijn op websites, is het des te belangrijker om te begrijpen hoe we ze toegankelijk kunnen maken. Ik ben al een tijdje op zoek naar de meest toegankelijke manier om een carrousel te maken. Bij Phantom is het me tot nu toe nog niet helemaal gelukt, maar na grondig onderzoek heb ik het nu uitgevogeld. 
    
    De carousel container moet een role="region" hebben of het semantische element section. roledescription="carousel" hebben en een aria-labelledby of aria-label. Daarnaast moet het een aria De uitvoer van de schermlezer is nu: Beveiligings carrousel 
    
<img width="670" alt="Screenshot 2024-01-24 at 21 24 13" src="https://github.com/mcphendriks/we-love-web-app/assets/106346778/8ffb5b5e-6966-4b4e-a90e-ee24bb21b138">

    
    De carousel slide moet een role=group" hebben. Daarnaast moet het een aria-roledescription-"slide hebben en een aria-labelledby. Je kunt ook het aria-label gebruiken om <div r 1 kop: <h3 </div> aan te geven op welke slide je bent, zoals "1 van 3". De uitvoer van de schermlezer is nu: 
    
    - 1. Show your NFT collection -slide
    - 1 of 3 - Slide

<img width="671" alt="Screenshot 2024-01-24 at 21 24 36" src="https://github.com/mcphendriks/we-love-web-app/assets/106346778/9cfb5804-c56d-4ac0-9e81-80d7b9ac1cbf">


 Wanneer een slide niet zichtbaar is op het scherm, moet deze verborgen worden voor alle gebruikers door aria hidden="true" aan de wrapper van slide toe te voegen en tabindex="-1" aan alle children die focusable zijn. 

<img width="600" alt="Screenshot 2024-01-24 at 21 24 52" src="https://github.com/mcphendriks/we-love-web-app/assets/106346778/6c6438b2-2f8b-436a-abe7-54460614c045">


Vermijd het gebruik van li elements voor slides. Als je slides verbergt, zal het aangekondigde aantal li-items niet overeenkomen met het werkelijke aantal slides. Bovendien informeren screenreaders gebruikers vaak niet over hun huidige li item of wanneer ze er een binnengaan/verlaten, waardoor deze opmaak minder nuttig is voor slides. 

 De carousel controls moet een role=group" hebben. Daarnaast moet het ook een aria-label hebben die aangeeft waarvoor de controls bedoeld zijn. <div sbi <bi De toegankelijke naam van elke control button moet overeenkomen met de naam van de slide die het laat zien. </div De control button die de huidige slide laat zien, heeft de aria-disabled="true".

<img width="600" alt="Screenshot 2024-01-24 at 21 25 09" src="https://github.com/mcphendriks/we-love-web-app/assets/106346778/25db95d5-5826-4e1c-bb28-52fae80a3bdc">


De hele Carousel samen 

<img width="600" alt="Screenshot 2024-01-24 at 21 25 49" src="https://github.com/mcphendriks/we-love-web-app/assets/106346778/7c35571d-7baa-4208-b412-0ad617f94ac5">

Het HTML element <dialog></dialog> heeft dit al ingebouwd en is de makkelijkste optie hiervoor.

https://codesandbox.io/p/sandbox/dialog-kc5jkf?file=%2Fsrc%2FApp.js

Als je niet het HTML dialog element gebruikt, kan je een npm package gebruiken om hetzelfde effect the creëren. Het custom maken kost namelijk veel tijd.

 Packages die wij hebben gebruikt:

 O react-aria-components (Modal/Dialog component) 

O reactie-focus-lock 

<img width="549" alt="Screenshot 2024-01-24 at 21 26 40" src="https://github.com/mcphendriks/we-love-web-app/assets/106346778/917ad348-26f5-40d5-ba28-ed3d08f7357c">

<img width="661" alt="Screenshot 2024-01-24 at 21 27 50" src="https://github.com/mcphendriks/we-love-web-app/assets/106346778/8d837ce8-f5e4-487a-b772-f1c1b3cdc89d">


## Kleurcontrast

Om mensen met verschillende visuele beperkingen te ondersteunen, heeft de WAI (Web Accessibility Initiative) een kleurcontrast formule gemaakt om ervoor te zorgen dat er voldoende contrast is tussen de tekst en de achtergrond

De kleurcontrast formule beoordeelt de lichtheid tussen kleuren, variërend van 1 tot 21, vaak weergegeven als [kleurwaardel:1. Puur zwart tegen puur wit heeft bijvoorbeeld een contrast van 21:1. 

Tekst, inclusief afbeeldingen van tekst, moeten volgens WCAG (Web Content Accessibility Guidelines) een contrastverhouding van 4,5:1 hebben. 

Grote tekst (18pt/ 24px of 14pt/18.5px vetgedrukt) en belangrijke icons moeten een contrastverhouding van 3:1 hebben. Logo's en decoratieve elementen zijn hiervan vrijgesteld

Daarnaast kun je ook een Lighthouse audit uitvoeren, zodat je direct alle elementen kunt identificeren die een te laag contrast hebben

Naast kleurcontrast moeten we ook de juiste lettergrootte gebruiken om vermoeiende ogen te voorkomen. Dit is vooral qunstig voor mensen met beperkt zicht. Voor optimale leesbaarheid wordt vaak aanbevolen om te streven naar een lettergrootte van minimaal 16 pixels. Als het ontwerp aanzienlijk afwijkt van deze standaard, is het altijd de moeite waard om dit met de designer te bespreken.

Voor optimale leesbaarheid is een regellengte van 50 tot 75 tekens, inclusief spaties, ideaal. Dit voorkomt dat lezers verdwalen en maakt het comfortabel om van regel naar regel te gaan. Op verschillende schermgroottes is het belangrijk de tekst aan te passen. Op grotere schermen beperk je meestal de breedte van de regels. Hiervoor kan je de CSS unit ch gebruiken. Deze unit is gedefinieerd als de breedte van het karakter 0 van het font 

<img width="644" alt="Screenshot 2024-01-24 at 21 28 10" src="https://github.com/mcphendriks/we-love-web-app/assets/106346778/de4e1003-3a63-478f-bd28-ad625f0c9979">


Alt-text is van essentieel belang voor mensen die geen afbeeldingen kunnen zien. Houd de beschrijvina van de afbeelding beknopt en nauwkeurig. Vermijd het gebruik van Afbeelding van aan het begin van de alt-tekst. Wanneer je geen controle hebt over de inhoud, is het handig om CMS gebruikers te verplichten alt-text toe te voegen door het alt-veld verplicht te maken in het CMS. Samen met een eenvoudige beschrijving, help je content creators te begrijpen waarom alt-text noodzakelijk is en stimuleer je het correcte gebruik ervan

<img width="670" alt="Screenshot 2024-01-24 at 21 28 30" src="https://github.com/mcphendriks/we-love-web-app/assets/106346778/250b0dda-d585-4cde-be06-5d124493ec20">
