# Weekly Nerd 2
Deze tweede weekly nerd bestond uit twee cases: één van Build in Amsterdam en de ander van Triple. Hieronder staan mijn aantekeningen:

## Case 3: Fenna de Wilde van Build in Amsterdam
Fenna is creative developer bij Build in Amsterdam. In het begin van de talk ging het kort over diversiteit in development scene. Volgens Fenna zorgt diversiteit aan collega’s voor een betere dynamiek in de groep. Het belangrijk dat bedrijven al vanaf het begin zo divers mogelijk zijn omdat dit het bedrijf toegankelijker maakt en het ervoor zorgt dat zoveel mogelijk mensen zich thuisvoelen. 

Bij Build in Amsterdam wordt gewerkt aan het ontwikkelen van “digital flagship stores”. Dit doen ze door strategie, branding en e-commerce met elkaar te combineren. Bij Build in Amsterdam geloven ze dat conversie wordt gedreven door emotie. 
Fenna toonde een project dat ze gemaakt heeft voor het outdoormerk Mammut. Ze hebben een digitale ervaring gemaakt dat in het teken staat van een expeditie van Dani Arnold in Baikal. Het doel van het eindproduct is om de gebruiker onderdeel te maken van de expeditie en tegelijkertijd te informeren over de producten. Ze zijn daarbij begonnen met het maken van wireframes om te kijken hoe de content kan worden verdeeld over de pagina. Het eindresultaat is een interactieve website met veel scroll animaties. Fenna heeft slechts 6 weken de tijd gehad om dit project te realiseren. 

Voor het project is gebruik gemaakt van Next.js, Contentful en Vercel. Next.js zorgt ervoor dat de website statisch wordt gegenereerd tijdens het build-proces. Tijdens de build wordt de data vanuit het content management system (CMS) Contentful opgehaald en vervolgens worden er automatisch HTML pagina’s gegenereerd. Voor de deployment is gebruik gemaakt van Vercel. Dit integreert met GitHub en kan de site automatisch deployen als de site is aangepast. Tevens wordt er bij iedere push een preview url gegenereerd waarmee het mogelijk is om wijzigingen met anderen te delen. 

In de site zijn veel animaties gebruikt. Het is belangrijk dat deze animaties soepel overkomen bij de gebruikers. Bij Build in Amsterdam hebben ze daarom 4 key principes opgesteld als het gaat om animaties:

1. Gebruik transform of opacity. 
Als je de styling van een element met JavaScript aanpast gebeurt dat in de browser rendering volgens een bepaalde volgorde. De eerste stap is “style”, hierbij wordt uitgerekend welke CSS regels op welke elementen van toepassing zijn. Vervolgens, in de stap “layout”, wordt berekend hoeveel ruimte het element inneemt en waar het zich op het scherm bevindt. De derde stap is “paint”, hierbij worden de pixels ingevuld. De laatste stap is “composite”. Hierbij wordt de volgorde van de lagen bepaald en worden de lagen vervolgens getekend. Verder kan het verstandig zijn om de GPU actief te maken door gebruik te maken van translateZ(0).


2. Vermijd lay-out trashing
Herhaaldelijk JS schrijven en leest van de DOM. Bijvoorbeeld wanneer je een loop schrijft waarbij je steeds de width van een element opvraagt en deze dan veranderd. Het is beter om dit te splitsen in losse functies. 


3. Animeer in een rafLoop
Scroll based animaties kun je niet met keyframes of transitions doen. Maar wel met een window.requestAnimationFrame(callback) functie. Dit vertelt de browser dat je een animatie wilt starten en daarmee is slechts een enkele reflow en repaint cyclus nodig voor gelijktijdige animaties. Tevens stopt dit ook in inactieve tabbladen. 


4. Stop alles buiten de view
Je kunt zien of iets buiten de view is met de Intersection observer API. Het observeert de intersectie tussen een target element en een DOM element of de viewport.  

<br> 

## Case 4: Chanel Mepschen en Shyanta Vleugel van Triple
Chanel en Shyanta zijn beiden front-end developers bij Triple. Triple heeft drie kern operaties: development, technology operations en concept & creation. Bij Triple wordt voornamelijk gewerkt met React in combinatie met Typescript. Als content management systemen wordt veel gewerkt met Contentful en Umbraco. 

De talk van Chanel en Shyanta ging in op de vraag “Hoe los je een complexe situatie op die je nog niet eerder bent tegengekomen?”. Om de vraag te beantwoorden werden er zeven verschillende methodes uitgelicht:

1. Lees de officiële documentatie <br>
In de officiële documentatie staat vaak veel uitgelegd over hoe je aan de slag kunt met de (nieuwe) technologie die je ontdekt. Het gevaar met als je direct je probleem gaat opzoeken is dat je code tegen zult komen waarvan je niet weet wat het doet. Vaak hebben libraries ook een onderdeel met voorbeelden over hoe de code kan worden geïmplementeerd. 

2. Code aan/uit zetten <br>
Dit is een methode die je voornamelijk wilt toepassen wanneer een website niet meer werkt en je niet weet hoe je het moet oplossen. Je kunt sectie voor sectie in je code dingen uitschakelen door er comments van te maken. Wanneer iets ineens niet meer werkt dan kun je binnen die sectie op zoek gaan naar de bug. 

3. Devtools. <br>
Gebruik maken van console.log en console.error. Ook mogelijk om in de console te zoeken naar bepaalde woorden die in de log voorkomen.

4. Artikelen lezen <br>
Je leest artikelen niet alleen om de verdieping in een bepaald onderwerp te zoeken, maar ook om algemene problemen op te lossen. Zo kom je soms artikelen tegen waarin iemand een oplossing voor een bepaald probleem heeft bedacht, dat hetzelfde is als het probleem dat jij hebt. 

5. Stackoverflow <br>
Je kunt dit gebruiken voor het vinden van oplossingen voor problemen/uitdagingen waarvan je weet dat er veel anderen zijn geweest die tegen ditzelfde probleem zijn aangelopen. 

6. Collega vragen <br>
Is handig wanneer de bovenstaande stappen niet goed genoeg hebben gewerkt. Kan ook handig zijn wanneer je een collega hebt die veel verstand heeft van het onderwerp of er al eens eerder mee heeft gewerkt. Soms is het ook goed om een collega te vragen die niet met hetzelfde project bezig is, omdat diegene er dan met een frisse blik naar kan kijken.

7. Dagje niet naar kijken <br>
Nieuwe informatie kan overweldigend zijn en het kan daarom soms fijn zijn om het even opzij te leggen. 
