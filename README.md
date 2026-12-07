# Ranking Prop Firm

[English](#english) | [Italiano](#italiano)

## English

An Angular frontend prototype for exploring proprietary trading firms. It brings together page layouts for firm rankings, comparisons, reviews, discount codes, news and a promotional wheel.

### Project highlights

- Angular routing and reusable header, footer, search and newsletter components.
- Home and ranking tables built from local sample firm data.
- Comparison and review page layouts, plus a canvas-based spinning wheel.
- Angular server-side rendering configuration with an Express server and client hydration.
- TypeScript interfaces, SCSS styling, Bootstrap and Angular Material components.

### Current state

This repository is a frontend prototype. The firm data is hard-coded and illustrative: prices, ratings, links and other figures should not be treated as current financial information. The home filter logic is commented out, the ranking and search filter methods are empty, and several page interactions are placeholders. No connected data service or complete comparison and review workflow was identified in the code reviewed.

### Run locally

The repository's GitHub Actions configuration uses Node.js 20. Install dependencies and start the development server:

~~~sh
npm ci
npm start
~~~

Open `http://localhost:4200/`. To create a build, run `npm run build`. The project also defines `npm test` for the Angular/Karma test runner. These commands were not executed as part of this documentation review.

After a successful build, the configured server-side rendering script is:

~~~sh
npm run serve:ssr:ranking-propfirm
~~~

The discount route is currently spelled `/dicount-codes` in the router. A GitHub Actions workflow is configured to install dependencies and build the project; its current status was not verified in this review.

## Italiano

Prototipo frontend in Angular per esplorare le società di proprietary trading. Riunisce pagine dedicate a classifiche, confronti, recensioni, codici sconto, notizie e una ruota promozionale.

### Aspetti principali

- Routing Angular e componenti riutilizzabili per intestazione, piè di pagina, ricerca e newsletter.
- Tabelle nella home e nella classifica basate su dati di esempio locali.
- Layout per confronto e recensioni e una ruota animata con canvas.
- Configurazione per il rendering lato server Angular con Express e idratazione sul client.
- Interfacce TypeScript, stili SCSS e componenti Bootstrap e Angular Material.

### Stato attuale

Il repository è un prototipo frontend. I dati delle società sono inseriti nel codice e hanno scopo illustrativo: prezzi, valutazioni, link e altre informazioni non devono essere considerati dati finanziari aggiornati. La logica dei filtri nella home è commentata, i metodi di filtro per classifica e ricerca sono vuoti e diverse interazioni sono segnaposto. Nel codice esaminato non è stato individuato un servizio dati collegato né un flusso completo di confronto e recensioni.

### Avvio locale

La configurazione GitHub Actions del repository utilizza Node.js 20. Installa le dipendenze e avvia il server di sviluppo:

~~~sh
npm ci
npm start
~~~

Apri `http://localhost:4200/`. Per generare la build, esegui `npm run build`. Il progetto include anche `npm test` per il test runner Angular/Karma. Questi comandi non sono stati eseguiti durante la revisione della documentazione.

Dopo una build completata, lo script configurato per il rendering lato server è:

~~~sh
npm run serve:ssr:ranking-propfirm
~~~

La rotta degli sconti è attualmente scritta `/dicount-codes` nel router. È presente un workflow GitHub Actions configurato per installare le dipendenze e creare la build; il suo stato attuale non è stato verificato in questa revisione.
