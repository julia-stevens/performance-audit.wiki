## Inhoud
* [Inleiding](#inleiding)
* [Lighthouse](#lighthouse-test)
* [PageSpeed Insights](#pagespeed-insights)
* [WebPageTest](#webpagetest)
* [Bronnen](#bronnen)

## Inleiding
Voor deze leertaak test ik de website van mijn middelbare school, namelijk: [Het Streek Lyceum](https://www.hetstreek.nl/lyceum/)

<img width="800" alt="image" src="https://github.com/user-attachments/assets/4aad3873-bdfa-4948-994c-9720989763fe" />

## Lighthouse test
### Mobile
#### Resultaat
<img width="800" alt="image" src="https://github.com/user-attachments/assets/c73321c2-34ce-4302-9cf7-b2feaf0a1a3d" />

#### Diagnostics
**Problemen**

Onderstaande tabel laat de 'grootste' problemen van de performance zien. 

| Problemen | Betekenis |
| ---- | ---- |
| Largest Contentful Paint element | Belangrijkste zichtbare element laadt traag |
| Eliminate render-blocking resources | CSS/JS blokkeert het laden van de pagina |
| Avoid an excessive DOM size | Te veel HTML-elementen vertragen de pagina |
| Reduce JavaScript | Te veel JS vertraagt de laadtijd |
| Minimize main-thread work | main-thread is te druk, vertraagt interacties |
| Reduce unused CSS | Ongebruikte CSS zorgt voor onnodige laadtijd |
| Preconnect to required origins | Verbindt eerder met externe bronnen |
| Reduce unused JavaScript | JS-code wordt geladen maar niet gebruikt |
| Page prevented back/forward cache restoration | Pagina kan niet vanuit cache worden hersteld |
| Preload Largest Contentful Paint image | LCP-afbeelding wordt niet vroeg genoeg geladen |
| Image elements do not have explicit width and height | Afbeeldingen missen `width`/`height` attributen |

**Goede uitkomsten (passed audits)**

Onderstaande tabel laat de passed audits zien.

| Passed audits | Betekenis |
| ---- | ---- |
| Minify CSS | CSS is geminimaliseerd voor snellere laadtijd |
| Efficiently encode images | Afbeeldingen zijn geoptimaliseerd voor webgebruik |
| Enable text compression | Tekstbestanden (zoals HTML, CSS, JS) worden gecomprimeerd |
| Preconnect to required origins | Vroegtijdige verbindingen met externe bronnen zijn ingesteld |
| Initial server response time was short Root document took 30 ms | Server reageerde snel met de hoofdpagina |
| Avoid multiple page redirects | Geen onnodige omleidingen bij het laden van de pagina |
| Use HTTP/2 | Moderne, snellere netwerkverbinding wordt gebruikt |
| Use video formats for animated content | Animaties gebruiken efficiënte videoformaten in plaats van GIFs |
| Remove duplicate modules in JavaScript bundles | Geen dubbele JS-modules aanwezig in de bundel |
| User Timing marks and measures | Er zijn prestatie-metingen toegevoegd met User Timing API |
| Largest Contentful Paint image was not lazily loaded | Belangrijkste afbeelding wordt direct geladen |
| Avoids document.write() | `document.write()` wordt niet gebruikt (wat traag kan zijn) |
| Has a <meta name="viewport"> tag with width or initial-scale | Pagina is mobielvriendelijk door juiste viewport-instellingen |

### Desktop
#### Resultaat
<img width="800" alt="image" src="https://github.com/user-attachments/assets/ee6127cc-9550-46a1-b41f-901d6ff4af61" />

### Verschillen tussen mobile en desktop Lighthouse test
* Langzame LCP - grootste element wordt laat ingeladen op mobiel
* Veel render-blocking resources - op mobiel gebeurt dit meer dan op desktop
* Langzame initial server response - server reageert trager op mobiel
* JS scripts draaien langzamer op mobiel 
* Veel grote afbeeldingen die langer laden op mobiel 
* Externe scripts zorgen voor vertraging op mobiel 

#### Waarom desktop beter scoort: 
* Snellere LCP - belangrijke content sneller zichtbaar
* Desktop verwerkt scripts en styles efficiënter
* Betere CPU - sneller JS en layout verwerken
* Snellere server response
* Afbeeldingen laden sneller in 

## PageSpeed Insights
### Resultaten 
#### [Mobile](https://pagespeed.web.dev/analysis/https-www-hetstreek-nl-lyceum/us9aupahum?form_factor=mobile)
<img width="800" alt="image" src="https://github.com/user-attachments/assets/b5835dd6-1747-427a-abae-d96c8b5174f3" />

#### [Desktop](https://pagespeed.web.dev/analysis/https-www-hetstreek-nl-lyceum/us9aupahum?form_factor=desktop)
<img width="800" alt="image" src="https://github.com/user-attachments/assets/b99ec453-a470-4d1e-9357-b26b652ff044" />

### Verschillen tussen PageSpeed Insights en Lighthouse test
#### Mobile
* Score op Lighthouse: 58
* Score PageSpeed Insights: 35

Het verschil in performance is vrij groot, dit zijn mogelijke oorzaken: 
* PageSpeed Insights werkt met zwaardere throttling
* Lighthouse draait vaak lokaal en resultaten zijn dus beter dan de resultaten van echte gebruikers (PageSpeed Insights)

#### Desktop 
* Score op Lighthouse: 86
* Score PageSpeed Insights: 35

Het verschil in performance is aanzienlijk, dit zijn mogelijke oorzaken: 
* PageSpeed Insights werkt met zwaardere throttling
* Lighthouse draait vaak lokaal en resultaten zijn dus beter dan de resultaten van echte gebruikers (PageSpeed Insights)

### CrUX 
#### Mobile en desktop
<img width="600" alt="image" src="https://github.com/user-attachments/assets/10d42338-1a0d-4a4e-9213-e41395a2a180" />

##### Bevindingen CrUX resultaten 
[**LCP**](https://web.dev/articles/lcp)

_Marks point in page load timeline when page's main content has likely loaded. Helps user reassure that page is useful_

* Op mobile wordt de LCP sneller geladen dan desktop
* Dit kan komen doordat op mobile een snellere initial rendering is

[**INP**](https://web.dev/articles/inp#what-is-inp)

_Assesses page's overall responsiveness to user interactions by observing latency of click, tap and keyboard interactions_

- Zowel mobiel als desktop scoren goed, met mobiel iets beter
- Dit betekent dat de site snel aanvoelt tijdens interacties 

[**CLS**](https://web.dev/articles/cls#what-is-cls)

_Measures the largest burst of layout shift scores for every unexpected layout shift that occurs during the entire lifecycle of a page_

- De layout van de pagina is stabiel voor zowel mobiel als desktop.
- Er zijn nauwelijks onverwachte verschuivingen van content tijdens het laden.

## Webpage test
### Waterfall chart
[Bekijk resultaten](https://www.webpagetest.org/result/250415_AiDc6S_B75/1/details/#waterfall_view_step1)

![waterfall](https://github.com/user-attachments/assets/68b36e79-9932-4f87-92cc-8941e531e8e7)

### Bevindingen 
De website laadt traag door blokkerende JavaScript-bestanden, grote en trage SVG's, en externe bronnen zoals YouTube en Google Fonts. Daarnaast veroorzaken meerdere 404's vertraging, en is het totale aantal HTTP-verzoeken hoog, wat de performance negatief beïnvloedt.

### Verklaringen performance problemen 
**Trage requests & blokkerende scripts**
- CSS laden redelijk snel, maar JS blokkeren verder laden en renderen 

**Fout meldingen**
- /kind-leerder.jpg en /opleidingsschool falen en veroorzaken vertraging

**Zware en lange requests**
- Een aantal requests duren erg lang (regel 75, 76, 108). Om dit te verbeteren kunnen svg's bijvoorbeeld pas ingeladen worden wanneer ze nodig zijn. 

**Externe scripts en fonts**
- YouTube, FontAwesome en Google API's vertragen het laden 

**Grote DOM**
- Er zijn meer dan 190 HTTP requests en dit is vrij veel. 

**Lange JS Execution**
- Veel lange oranje blokken onderaan, duidt op een hoge CPU-belasting. 

## Bronnen
- [PageSpeed Insights – Over de tool en hoe scores worden berekend](https://developers.google.com/speed/docs/insights/v5/about)
- [Lighthouse – Officiële documentatie](https://developer.chrome.com/docs/lighthouse/overview/)
- [Lighthouse Performance Scoring (Web.dev uitleg)](https://web.dev/performance-scoring/)
- [Chrome User Experience Report (CrUX)](https://developer.chrome.com/docs/crux/)
- [Simulatie en throttling in Lighthouse (GitHub)](https://github.com/GoogleChrome/lighthouse/blob/main/docs/throttling.md)
