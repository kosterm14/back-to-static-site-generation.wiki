`11-12-2023`

Vandaag hebben we de verschillen van SSG, SSR en ISR onderzocht. We schrijven de voor -en nadelen op en komen daarna tot een conclusie. Deze leggen we ook uit.

## SSG

**Voordelen**
* Heeft een snelle server/render tijd.(images)
* Heeft goede SEO.
* Goed geschikt voor statische content.

**Nadelen**
* Heeft een lange build time.
* Is niet goed geschikt voor dynamische content.
* Laadt wijzigingen niet snel.

## ISR

**Voordelen**
* Heeft goede SEO.
* Heeft redelijk snelle server/render tijd.(images)

**Nadelen**
* Heeft een lange build time.
* Is niet goed geschikt voor dynamische content.
* Laadt wijzigingen snel.

## SSR

**Voordelen**
* Heeft korte build time.
* Het heeft betere performance op slechtere devices.
* Verbeterd toegankelijkheid.
* Laadt sneller, omdat het pre-rendered is.
* Geschikt voor dynamische content.
* Is goed voor SEO.
* Laat snel wijzigingen zien.

**Nadelen**
* Het renderen op de server kost meer resources.
* Interacties kunnen langzamer zijn.
* Heeft lange page server/render tijd.(images)

## Conclusie
We hebben met ons team overlegd over wat voor ons nou het beste zou zijn. We werken veel met data vanuit Hygraph, dus we willen iets wat snel kan werken met dynamische content. We twijfelen sowieso tussen SSG en SSR. Ze zijn beide prima. 

**Waarom we twijfelen:**
* SSG: Heeft hoge build time en heeft een lage page/render time, maar het is minder geschikt voor dynamische content.
* SSR: Heeft een lage build time en heeft een hoge page/render time, maar is beter voor de dynamische content.
* ISR: Deze is ongeveer hetzelfde als SSG, maar heeft een iets langere server/render tijd. Verder is het wel beter voor recente wijzigingen, maar dit gaat niet veel gebeuren op Visual thinking. (Dus deze sluiten we uit)

**Conclusie:**
We gaan voor SSG, want hij laadt dan snel en dynamische content doet het gewoon, maar is gewoon ietsje minder. 

De FDND website werkt erg snel, werkt in Hygraph en gebruikt ook SSG. Dus hieruit concluderen wij ook deels dat het gewoon goed zal werken voor ons.


## Schets

<img width="600" alt="Scherm­afbeelding 2023-12-04 om 15 27 36" src="https://github.com/kosterm14/back-to-static-site-generation/assets/112861261/8e8d4c34-cc41-4d7b-90b6-2704a7571554">

## Argumentatie proces
`15-01-2024`

Vandaag hebben we met het team samen gezeten om hier aan te werken. We hebben de vier stappen van de opdracht uigevoerd, deels op papier en deels hiere in de wiki. Zie hier;

<img src='https://github.com/kosterm14/back-to-static-site-generation/assets/112856683/34fcc28f-9b5e-4660-964a-7511efe4d2fa' width=60%>

<img src='https://github.com/kosterm14/back-to-static-site-generation/assets/112856683/d3d7ea1d-0a90-4581-be7b-cc2ea76067f6' width=60%>

### Argumentatie structuur

**SSG is de beste optie voor de deployment van de Visual thinking website**

Wij vinden SSG de beste optie voor de deployment van de Visual thinking website, want;

De website heeft veel images en videos die erg belangrijk zijn. Hierom werkt SSG goed, want dat heeft een snelle page serve/render tijd. 

SSG heeft een goede SEO, dus dit kan fijn zijn voor Charley, voor als ze een groter bereik wil krijgen.

SSG is goed geschikt voor statische content, want het generate content al vooraf. 

Tegen;

SSG laadt wijzigingen niet snel. Echter is dit niet erg voor de Visual thinking website, want Charley zegt zelf ook dat ze bijna nooit data in Hygraph zal veranderen.

SSG heeft een lange build time. 
