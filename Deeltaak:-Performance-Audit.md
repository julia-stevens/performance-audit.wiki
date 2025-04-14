# Deeltaak: Performance Audit

## Inhoud
* [Inleiding](#inleiding)
* [Lighthouse](#lighthouse-test)
* [PageSpeed Insights](#pagespeed-insights)
* [WebPageTest](#webpagetest)

## Inleiding
Voor deze leertaak test ik de website van mijn middelbare school, namelijk: [Het Streek Lyceum](https://www.hetstreek.nl/lyceum/)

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
### CrUX resultaten 
#### [Mobile](https://pagespeed.web.dev/analysis/https-www-hetstreek-nl-lyceum/us9aupahum?form_factor=mobile)
<img width="800" alt="image" src="https://github.com/user-attachments/assets/b5835dd6-1747-427a-abae-d96c8b5174f3" />

#### [Desktop](https://pagespeed.web.dev/analysis/https-www-hetstreek-nl-lyceum/us9aupahum?form_factor=desktop)
<img width="1440" alt="image" src="https://github.com/user-attachments/assets/b99ec453-a470-4d1e-9357-b26b652ff044" />

### Verschillen tussen PageSpeed Insights en Lighthouse test
#### Mobile
* Score op Lighthouse: 58
* Score PageSpeed Insights: 35

Het verschil in performance is vrij groot. 

#### Desktop 
* Score op Lighthouse: 86
* Score PageSpeed Insights: 35

Het verschil in performance is aanzienlijk.  
 
