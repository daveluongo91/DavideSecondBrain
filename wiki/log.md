# Log

## [2026-11-13] pianificazione | Campagna collaborazioni 2027

- Creato il [piano outreach 2027](projects/campagna-collaborazioni-2027.md) con proposte ambassador, finestre per i viaggi e priorità basate sul registro.

## [2026-11-13] aggiornamento | Registro outreach brand

- Aggiornata la pagina [Partnership](areas/partnerships.md) con gli esiti comunicati da Davide, il dubbio su GRAYL e Savotta e i limiti della verifica Thunderbird.

## [2026-11-09] backend / security | Recupero password SiteManager via email

- Aggiunto alla pagina di accesso un flusso separato `Recupera password`: invio OTP, verifica del codice, scelta e conferma della nuova password. Il recapito non compare nella pagina né nelle risposte API usate da SiteManager.
- Dopo il ripristino vengono invalidate tutte le sessioni amministrative precedenti. Password e codici restano memorizzati solo come hash; il codice OTP ha validità di dieci minuti e viene consumato dopo l'uso.
- Pubblicata sul VPS la release atomica `5e5842d`. Health check `/api/health` HTTP 200, servizio attivo, interfaccia e JavaScript pubblici aggiornati.
- Eseguita una richiesta OTP reale: API HTTP 200, SMTP Aruba ha accettato il messaggio e la casella di recupero lo ha ricevuto. Il recapito e il codice non sono stati riportati nella documentazione.
- Bonificati dal log della release attiva i codici OTP storici che in precedenza erano comparsi nell'oggetto delle email. Test SiteManager: 6 superati; commit sito `5e5842d` pubblicato su GitHub.

## [2026-11-09] release / website | Aggiornamento pubblico selettivo

- Pubblicate su Aruba le home IT/EN con il calendario nazionale 2027, la pagina Azzorre aggiornata e il test SIGMA 35mm F1.4 DG II Art in italiano e inglese, compresi schede Gear, immagini web e sitemap.
- L'articolo SIGMA 85mm F1.2 Art e la relativa scheda sono rimasti esclusivamente locali e non risultano raggiungibili online.
- Rimossi dal server la landing Conero, le copie IT/EN e le dipendenze dedicate. Le vecchie URL `Conero_2026` e `workshops_2026/conero-2026.html` rispondono 404.
- Cancellata la cache Aruba HiSpeed e verificati i contenuti pubblici nel browser. Commit del sito `a13edea` pubblicato su GitHub.

## [2026-11-09] backend | Correzione consegna OTP SiteManager

- L'interfaccia mostra soltanto il messaggio verde `OTP inviato` dopo una consegna riuscita e non espone più l'indirizzo destinatario.
- Il backend cancella la challenge e restituisce errore quando l'invio SMTP fallisce, evitando il precedente falso esito positivo. L'oggetto email non contiene più il codice OTP, così il codice non finisce nei log.
- Aggiunta la dipendenza ReportLab richiesta dai report PDF e corretta la negoziazione SMTP Aruba con `EHLO` e autenticazione PLAIN su TLS.
- I test mirati passano 7 su 7. La credenziale SMTP configurata sul VPS viene rifiutata da Aruba con errore 535: l'invio reale resta bloccato finché non viene impostata la password corrente della casella. L'ultimo hardening è su GitHub nel commit `a13edea`; il VPS resta sulla release precedente funzionante finché non viene ripristinato l'accesso SSH.

## [2026-11-09] deployment | SiteManager 0152a34 operativo in produzione

- Rieseguita la suite completa con directory temporanea isolata: 81 test superati; sintassi JavaScript e diff validi.
- Pubblicata prima la release pulita `1a12709`, che ritira Conero senza includere le modifiche locali ancora in revisione. Il database SQLite è stato salvato con un backup consistente e protetto; il cambio atomico dispone di rollback automatico.
- Durante il collaudo è emerso che il pulsante di uscita puliva il browser ma non invalidava la sessione sul server. Corretto il flusso con chiamata protetta da CSRF a `/api/admin/auth/logout`, commit del sito `0152a34`.
- Attivata la release `0152a34`. Il collaudo autenticato finale ha superato 14 controlli su 14: login, operatività, workshop, insights, pagine, ADV, salute del sistema, riconciliazione pagamenti, rimborsi, coda email, utenti, logout e invalidazione della sessione.
- Verificati pagina di login in browser, HTTP 301 verso HTTPS, risposta HTTPS 200, HSTS, assenza di Conero e servizi SiteManager, Nginx, Fail2ban e aggiornamenti automatici attivi. Il commit è stato pubblicato su GitHub.

## [2026-11-09] hosting / security | HTTPS operativo su SiteManager

- Emesso e installato il certificato Let’s Encrypt per `sitemanager.davideluongo.it`, con scadenza 7 febbraio 2027; conservata una copia della configurazione Nginx precedente.
- Attivati e verificati redirect HTTP→HTTPS, porta 443, health check di produzione e apertura della pagina di login nel browser.
- Timer di rinnovo Certbot abilitato e simulazione del rinnovo conclusa con successo. Nginx, SiteManager, Fail2ban e aggiornamenti automatici restano attivi.

## [2026-11-09] hosting | Verifica replica VPS SiteManager

- Confermata la risoluzione DNS di `sitemanager.davideluongo.it` verso `195.231.64.27` e la raggiungibilità pubblica dell’health check HTTP, che risponde `200` in ambiente `production` con versione `3.0.0`.
- Il controllo SSH in sola lettura conferma `sitemanager`, Nginx, Fail2ban e aggiornamenti automatici attivi e abilitati; anche l’API FastAPI locale sul VPS risponde correttamente.
- La replica è operativa e la configurazione può riprendere dal punto raggiunto. HTTPS resta incompleto: la porta `443` rifiuta la connessione, quindi certificato TLS e redirect HTTP→HTTPS sono il prossimo gate prima di usare login o dati sensibili.

## [2026-11-06] website | Correzione dicitura Ambassador

- Corretto il refuso `AAmbassador` in `Ambassador` nelle schede Gear IT/EN e nei titoli, H1, metadata social e dati strutturati degli articoli SIGMA 35mm e 85mm.
- Verificato che il refuso non compaia più nel sito locale e che i blocchi JSON-LD restino validi. Nessuna pubblicazione eseguita.

## [2026-11-06] gear / website | Test SIGMA 35mm F1.4 DG II Art completo IT/EN

- Sostituiti i tre placeholder dell’articolo con i sample reali `A7R00155-Edit`, `DSC00037-Edit` e `Cigno_35mm_Casa`; gli originali sono rimasti intatti e le copie web sono state ridimensionate a 2048 px sul lato lungo, senza didascalie.
- Creata la versione inglese completa del test e collegato il selettore lingua. Aggiunta anche la scheda del 35mm alla pagina Gear inglese.
- Ottimizzati title, description, canonical, hreflang IT/EN, Open Graph, Twitter Card, dati strutturati BlogPosting, testi alternativi e sitemap.
- Verificati in locale dimensioni delle immagini, XML, JSON-LD, gerarchia H1, percorsi e resa delle pagine IT/EN nel browser. Nessuna pubblicazione e nessun commit del sito eseguiti.

## [2026-11-06] website | Calendario workshop nazionali 2027 in home

- Sostituito localmente il banner generico dei workshop 2027 nelle home IT/EN con Cinque Terre (13–14 marzo), Val d’Orcia (7–9 maggio) e Rocca Calascio (31 luglio–1 agosto), ricavati da `CALENDARIO_EXCEL_2027.xlsx`.
- Per ogni meta è riportata la formula “in collaborazione con Mauro Boccali”; il nome collega al profilo Instagram `mauro.boccali.ph`.
- La CTA finale apre il modulo informazioni con un oggetto dedicato. Verificati in browser contenuti, link e apertura del modulo. Nessuna pubblicazione e nessun commit del sito eseguiti.

## [2026-11-06] website | Ritiro completo del workshop Conero

- Rimossi dal sito locale e dal repository la landing `Conero_2026`, le copie IT/EN e standalone, gli asset dedicati, le card home, le voci sitemap e dati pubblici, il routing, le API specifiche e i riferimenti in SiteManager, analytics, seed e test.
- Conservati i record storici di iscrizioni e pagamenti e il report presenze privato: non sono dipendenze pubbliche e restano necessari per tracciabilità amministrativa.
- Verificati JSON, XML e JavaScript; le tre vecchie URL locali rispondono 404, le home IT/EN restano raggiungibili e la suite completa passa 81 test.
- Commit del sito `1a12709` pubblicato su GitHub. Nessuna modifica eseguita sul sito online Aruba.

## [2026-10-23] feature / sitemanager | Report Settimanale PDF Visite & Statistiche via Email

- **Generatore Report PDF Vettoriale**:
  - Creato servizio `backend/app/services/pdf_report_service.py` basato su ReportLab, con design Dark/Cyan coerente con la dashboard di SiteManager.
  - Include metriche settimanali: Visitatori Unici, Visualizzazioni Totali, Top Source, % Mobile, tabella sorgenti di traffico (Google, Instagram, YouTube, Diretto), Top Pages e sezione monitoraggio ADV terze parti (click e chiusure con conteggi reali).
- **Automazione & Scheduler**:
  - Integrato job schedulato in APScheduler (`cutoff_service.py`) per l'invio automatico via Aruba SMTP ogni **Lunedì alle ore 08:00** (fuso orario Europe/Rome).
  - Destinatario predefinito configurato su email admin/recovery con allegato PDF.
- **Interfaccia Utente SiteManager**:
  - Aggiunti i pulsanti `"📄 Scarica PDF"` e `"✉️ Invia Email"` nella scheda Insights di SiteManager per scaricare il documento al volo o testare l'invio con 1 clic.
  - Implementati endpoint protetti: `GET /api/sitemanager/reports/weekly-insights/download` e `POST /api/sitemanager/reports/weekly-insights/send-now`.
- **Test Suite**:
  - Creato test `tests/test_weekly_report.py` superato con successo.


- Aggiunta alla home locale una scheda popup per il video Maven Talon Lights con link affiliato dichiarato e Kickstarter attivo fino al 13 novembre 2026.
- SiteManager ora dispone della sezione `ADV terze parti`: creazione campagne, data di fine, attivazione manuale e conteggio di visualizzazioni, click e chiusure dirette.
- La data di fine è inclusiva: la campagna si disattiva alle 00:00 del giorno successivo secondo l'ora italiana. Se il backend non risponde, la versione HTTP non riattiva campagne tramite fallback.
- Rimossi i file del vecchio pannello `admin/`; le vecchie rotte restano come redirect compatibile verso `/SiteManager/`.
- Validati URL HTTPS, eventi di tracciamento, JavaScript e regressioni backend: 68 test superati. Modifica mantenuta solo in locale, senza pubblicazione su Aruba.
- Il player Instagram del popup richiede ora l'avvio automatico silenzioso e viene caricato subito; resta soggetto alle regole di autoplay applicate dal browser e dal player Instagram.

## [2026-10-22] fix / website | CTA viaggi e collaudo completo moduli email

- Resi generici i pulsanti esterni di Azzorre e Islanda; la scelta Davide/Eleonora resta nel form. Lapponia era già coerente e Minorca non è stata modificata.
- Eseguiti invii reali marcati come test tecnico su tutti gli endpoint email pubblici. Tutti hanno risposto HTTP 200 tranne l'alias Canfaito/Conero, bloccato da un BOM UTF-8 nel file PHP condiviso.
- Rimosso il BOM nella copia locale. La verifica pubblica del fix resta subordinata alla pubblicazione esplicita dei tre file corretti.
- Commit locale sito: `6de8d59b9bcac9ef533b479b3ec713e7d9524016`.

## [2026-10-03] sitemanager & cms | Page Manager & Generatore di Entità Standardizzate (Blog, Workshop, Viaggi)

- **Page Manager & Generatore di Entità**:
  - Creato servizio [`backend/app/services/page_manager_service.py`](../backend/app/services/page_manager_service.py) per il catalogo unificato di tutte le pagine ed entità del sito.
  - Implementato Master Template HTML standardizzato per articoli blog (`blog/{slug}.html`) e workshop, garantendo coerenza visiva, accessibilità, responsive design e SEO.
  - Endpoint REST protetti per SiteManager:
    - `GET /api/sitemanager/pages`: Catalogo con conteggi per categoria (*Blog*, *Workshop*, *Viaggi*, *Statiche*).
    - `GET /api/sitemanager/pages/{entity_type}/{page_id}`: Lettura campi e sezioni strutturate.
    - `PUT /api/sitemanager/pages/{entity_type}/{page_id}`: Modifica campi con rigenerazione immediata del file HTML e sincronizzazione JSON.
    - `POST /api/sitemanager/pages/{entity_type}`: Creazione e generazione automatica di nuove pagine standardizzate con 1 clic.
    - `DELETE /api/sitemanager/pages/{entity_type}/{page_id}`: Eliminazione sicura di articoli con cancellazione dell'HTML associato.
- **Interfaccia Grafica SiteManager**:
  - Aggiunta terza scheda di navigazione **📄 Gestione Pagine & Contenuti** con filtri per categoria (*Tutte*, *📰 Articoli*, *🏔️ Workshop*, *✈️ Viaggi*, *🌐 Istituzionali*).
  - Modal per la modifica dei campi e modal guidato per la creazione di nuovi articoli del blog standard.
- **Test Suite**:
  - Creato `tests/test_page_manager.py` con **66/66 test superati al 100%**.

## [2026-10-03] backend & sitemanager | Modulo Insights & Statistiche Traffico (Google, Instagram, YouTube)

- **Motore di Analytics & Privacy GDPR**:
  - Implementato modello `AnalyticsVisit` (`analytics_visits` su SQLite) e servizio di tracciamento anonimizzato di prima parte senza cookie invasivi.
  - Calcolo affidabile dei visitatori unici tramite hash giornaliero con salt protetto.
  - Classificatore automatico delle sorgenti di traffico:
    - 🔍 **Google** (Ricerca Organica & Ads)
    - 📸 **Instagram** (Link in bio, Storie, Post, `l.instagram.com`)
    - 🎥 **YouTube** (Descrizioni video, Canale, `youtu.be`)
    - 👥 **Facebook**
    - ⚡ **Diretto** (Digitato / Segnalibri)
    - 🌐 **Referral** (Siti esterni)
    - 🏷️ **Parametri di Campagna UTM** (`utm_source`, `utm_medium`, `utm_campaign`).
- **Client Tracker Leggero**:
  - Creato [`assets/tracker.js`](../assets/tracker.js) / [`tracker.js`](../tracker.js) con `navigator.sendBeacon` nativo non-bloccante (<1KB) e aggancio trasparente in `main.js`.
- **Nuova Sezione Dashboard SiteManager**:
  - Aggiunta navigazione principale a schede: *🏷️ Workshop & Fogli Excel* e *📊 Insights & Statistiche Traffico*.
  - 4 Card KPI: Visitatori Unici, Visualizzazioni Totali, Sorgente Principale, % Traffico Mobile.
  - Barre percentuali colorate per canale di provenienza.
  - Classifica e distribuzione delle Pagine Più Visitate (Top Pages).
  - Suddivisione Dispositivi (Smartphone, Desktop, Tablet) e filtro temporale (*Oggi, 7 giorni, 30 giorni, Tutto*).
- **Test Suite**:
  - Creato `tests/test_analytics.py` ed eseguiti **65/65 test superati al 100%**.

## [2026-09-29] backend & admin | Bonifica backend, Riscrizione SiteManager ed Excel dedicati per Workshop

- **Bonifica e Architettura Backend**:
  - Eliminato il vecchio pannello legacy in favore della nuova interfaccia **`SiteManager`** (accessibile tramite `/SiteManager`, `/SiteManager/`, `/SiteManager.html`).
  - Configurato redirect legacy 308 dalle vecchie rotte `/admin` e `/admin.html` a `/SiteManager/`.
  - Aggiornato `robots.txt` per escludere l'indicizzazione dei percorsi SiteManager.
- **Autenticazione & Sicurezza**:
  - Super-admin username rigorosamente **case-sensitive**: `info@davideluongo.itAdmin`.
  - Sistema di accesso sicuro tramite password e flusso **codice OTP a 6 cifre** con scadenza a 10 minuti inviato via email a `fangoman91@gmail.com`.
  - Funzione di reset/impostazione password integrata tramite OTP.
- **Gestione Partecipanti & File Excel (.xlsx) per Workshop Nazionali**:
  - Generazione e sincronizzazione automatica dei file Excel dedicati esclusivamente ai 4 Workshop Nazionali (*Friuli 2026*, *Dardagna 2026*, *Conero 2026*, *Foreste Casentinesi 2026*). I viaggi fotografici esteri (*Lapponia*, *Minorca*) non generano fogli interni.
  - Struttura Excel completa con stile Navy Dark, formattazione valuta, larghezza colonne automatica e formule protette per totali e incassi.
  - Colonna dedicata per l'**Opzione Venerdì** (Toggle Sì/No dove previsto, NO per gli altri).
  - Toggle in tempo reale dell'opzione Venerdì direttamente dalla tabella partecipanti con riallineamento immediato del file Excel.
  - Download diretto a 1-click del file `.xlsx` aggiornato per ciascun workshop.
  - Sincronizzazione automatica del file Excel ad ogni nuovo acquisto registrato via PayPal.
- **Frontend SiteManager**:
  - Creata interfaccia SPA moderna e reattiva in tema Glassmorphism Dark (`SiteManager/index.html`, `SiteManager/sitemanager.css`, `SiteManager/sitemanager.js`).
- **Verifica & Test Suite**:
  - Eseguiti 62/62 test pytest superati con successo (`62 passed, 0 failed`).

## [2026-09-28] fix / website | Landing workshop allineate a Friuli e Dardagna

- Rimossa la barra superiore dalle landing Conero e Foreste Casentinesi, sia IT sia EN: la pagina ora parte direttamente dalla hero come le versioni produttive di Friuli e Dardagna.
- Eliminata la sezione aggiuntiva “Scatti sul campo” da entrambe le landing e dalle copie di compatibilità.
- Le quattro card workshop della home IT/EN sono interamente cliccabili e aprono la destinazione in una nuova scheda, senza cambiare il comportamento dei pulsanti interni.
- Pubblicazione verificata con HTTP 200 e cache Aruba HiSpeed svuotata. Commit sito locale `aa77fd3`; release GitHub `2658ab5`.

## [2026-09-28] release / website | Conero e Foreste Casentinesi online

- Pubblicate le landing canoniche Conero e Foreste Casentinesi, le versioni inglesi, le card home, gli asset reali e la sitemap; svuotata la cache Aruba HiSpeed.
- Corretto il routing API locale, aggiunte configurazioni private protette e verificati disponibilità posti e loader PayPal live. Nessun pagamento reale creato o addebitato.
- Inviate due email reali di collaudo a `info@davideluongo.it`: entrambe accettate con HTTP 200 e `status: ok`.
- Commit sito locale `531e78b`; release GitHub `0a98c8d`.

## [2026-09-28] website | Foto Reali Conero 2026, Foreste Casentinesi 2026 & URL Conero_2026

- **Riviera del Conero 2026**:
  - Riconfigurata la pagina eliminando Canfaito e concentrando il programma sui 3 spot costieri: Scoglio della Vela (Portonovo), I Faraglioni delle Due Sorelle (con avviso esplicito di 45 min di cammino a piedi), La Seggiola del Papa (Passetto).
  - Rinominate cartelle e URL in `/Conero_2026/` e `workshops_2026/conero-2026.html` (IT ed EN) con alias e retrocompatibilità per il vecchio mount `/Canfaito_Conero_2026/`.
  - Elaborate e inserite le 3 fotografie reali fornite da Davide nei formati WebP e JPEG ad alta qualità, preservando fedelmente gli aspect ratio nativi (La Vela in verticale 2:3, Due Sorelle e Seggiola del Papa in orizzontale 3:2).
  - Aggiunta sezione galleria visuale "Scatti sul Campo" con visualizzazione al 100% senza ritagli.
- **Foreste Casentinesi 2026**:
  - Elaborate e inserite le 5 fotografie reali fornite da Davide (Sentiero nella nebbia, Cascata nel bosco, Tronco monumentale con muschio, Cascata Acquacheta, Faggeta mistica).
  - Creata la galleria fotografica a 5 scatti con supporto nativo per foto orizzontali 3:2 e verticali 2:3.
  - Aggiornate le schede dell'itinerario e la hero background.
- **Home Page & Dati**:
  - Aggiornati i caroselli in `index.html` e `en/index.html` con immagini reali e collegamenti diretti attivi.
  - Aggiornato `data/content.json` per tutti i workshop autunnali 2026.
- **Test & Qualità**:
  - Eseguiti 58/58 test pytest superati con successo (`58 passed, 0 failed`).

## [2026-09-25] website | Recensioni Google e controllo mensile

- Corretto nelle home italiana e inglese il collegamento alle recensioni Google: `https://share.google/BAb4AYWCa66b4ixCN`.
- Centralizzate sei recensioni in `data/reviews.json`, con caricamento dinamico e fallback HTML in caso di errore.
- Attivato il controllo mensile del profilo pubblico, con selezione verificabile e senza contenuti inventati.
- Pubblicati i cinque file interessati su Aruba con backup, svuotata HiSpeed Cache e verificati sito italiano, sito inglese e JSON pubblico.
- GitHub `SitoDave-Release`: commit `69dcd00`. Dettagli in [Recensioni Google del sito e aggiornamento mensile](projects/website-google-reviews-automation-2026-09-25.md).

## [2026-09-08] content | Salvataggio carosello CLS approvato

- Davide ha approvato l’anteprima. Transazione Canva confermata: progetto `DAHUle_YWr8` salvato, sette pagine. Piano e caption consegnati; nessuna pubblicazione o riprogrammazione Instagram eseguita.
- Aggiornato lo stato in [Content e personal brand](areas/content-and-personal-brand.md).


## [2026-09-08] content | Piano Instagram e carosello CLS

- Recuperati calendario programmato, script dei Reel e immagini del carosello. Proposte date distanziate dai richiami Friuli e Dardagna e preparate caption nel tono di Davide.
- Adattato un progetto Canva di sette pagine con foto grandi; bozza in attesa di approvazione e salvataggio. Nessun contenuto pubblicato o riprogrammato.
- Verificati CLS e tag ufficiale Astronomik. Stato e prossime azioni in [Content e personal brand](areas/content-and-personal-brand.md).


## [2026-09-03] website | Preparazione sincronizzazione GitHub

- Caricati e verificati su GitHub: SitoDave-Release main `2d35b5875ec6b936eba6451885c303bac52feac3`; DavideSecondBrain main `875d89a59b3187a51c67cd7e339738b6c3461663`. Documentazione in [Ricostruzione sito web](projects/website-rebuild.md). La copia pubblica del Second Brain parte dal remoto per non esporre lo storico locale con dettagli sui dischi e attività estranee. Fonti storiche Lapponia, credenziali e file privati esclusi. Nessuna modifica alla pubblicazione programmata. Il branch locale conserva lo storico non pubblicato: non forzare il push per riallinearlo al remoto.

## [2026-09-03] layout | Apertura Lapponia come Friuli

- Rimossa la barra superiore della pagina Lapponia IT/EN su richiesta di Davide: apertura direttamente sulla foto come Friuli. Cambio lingua spostato nel footer; contenuti, form e pianificazione invariati.

## [2026-09-03] fix | Percorsi della card Lapponia

- Corretti link, immagine e script della card IT/EN: percorsi relativi e destinazione index.html esplicita per apertura anche da file locale. Adeguati i percorsi delle pagine del viaggio e corretto hreflang italiano nella versione inglese. Verificata l'esistenza delle destinazioni su disco. Programmazione del rilascio invariata.

Registro cronologico append-only delle modifiche principali.

## [2026-08-27] feature / onetoone | Aggiornamento terzo slider Before/After (Islanda A7R00076)

- **SitoDave (`L:\Sito_Dave`)**:
  - Convertito il file RAW originale Sony ARW (`A7R00076.ARW`) in `assets/confronto_03_raw.jpg`.
  - Ottimizzato lo scatto elaborato definitivo (`A7R00076-Enhanced-NR.jpg`) in `assets/confronto_03_elaborata.jpg`.
  - Aggiornato il terzo slider interattivo della pagina `one-to-one/one-to-one.html` completando la sequenza dei 3 confronti Before/After.


## [2026-08-27] feature / onetoone | Aggiornamento secondo slider Before/After (Islanda A7R00018)

- **SitoDave (`L:\Sito_Dave`)**:
  - Convertito il file RAW originale Sony ARW (`A7R00018.ARW`) in `assets/confronto_02_raw.jpg`.
  - Ottimizzato lo scatto elaborato definitivo (`A7R00018-Edit.jpg`) in `assets/confronto_02_elaborata.jpg`.
  - Aggiornato il secondo slider interattivo della pagina `one-to-one/one-to-one.html` con il paesaggio islandese.


## [2026-08-27] feature / onetoone | Aggiornamento primo slider Before/After (Tenerife Sky 35mm)

- **SitoDave (`L:\Sito_Dave`)**:
  - Convertito il file RAW originale Sony ARW (`DSC00203.ARW`) in `assets/confronto_01_raw.jpg`.
  - Ottimizzato il file TIF elaborato definitivo (`35mm.tif`) in `assets/confronto_01_elaborata.jpg`.
  - Aggiornato il primo slider interattivo della pagina `one-to-one/one-to-one.html` per mostrare la lavorazione del cielo stellato e della Via Lattea a 35mm di Tenerife.


## [2026-08-27] ui / onetoone | Disposizione frase vantaggi su riga singola

- **SitoDave (`L:\Sito_Dave`)**:
  - Impostato `max-width: none` per il sottotitolo *"In gruppo è sicuramente bellissimo, ma nel One-to-One sono tutto per te."* in `one-to-one/one-to-one.html` garantendo la disposizione su una sola riga continua.


## [2026-08-27] ui / onetoone | Rimozione titoli e didascalie dalle card di confronto Before/After

- **SitoDave (`L:\Sito_Dave`)**:
  - Rimossi i blocchi di testo (titoli `<h4>` e descrizioni `<p>`) da ciascuna delle 3 card di confronto interattivo RAW/Elaborata in `one-to-one/one-to-one.html`, lasciando spazio pulito e full-bleed agli slider interattivi.


## [2026-08-27] ui / gallerie | Integrazione bandiere grafiche SVG per Islanda, Tenerife e Madeira

- **SitoDave (`L:\Sito_Dave`)**:
  - Creati asset vettoriali SVG ad alta definizione in `assets/flags/`:
    - `islanda.svg` (Bandiera Islanda)
    - `spagna.svg` (Bandiera Spagna per Tenerife)
    - `portogallo.svg` (Bandiera Portogallo per Madeira)
  - Sostituite le emoji unicode con vere bandiere grafiche SVG nei badge delle card in homepage, nelle intestazioni delle modali e nella barra informativa del lightbox per garantire la visualizzazione a colori su tutti i browser e sistemi operativi (incluso Windows).


## [2026-08-27] ui / lightbox | Ottimizzazione visibilità pulsante di chiusura (X)

- **SitoDave (`L:\Sito_Dave`)**:
  - Ridiscusso e potenziato il pulsante di chiusura del Lightbox a schermo intero (`.lightbox-close-btn`):
    - Pulsante circolare in vetro scuro opaco con bordo bianco nitido (`rgba(15, 23, 42, 0.88)` e `border: 1px solid rgba(255, 255, 255, 0.35)`).
    - Icona "✕" bianca spessa in rilievo con effetto glow.
    - Hover reattivo con sfondo rosso (`#ef4444`), rotazione a 90° ed espansione per un feedback immediato e inequivocabile.


## [2026-08-27] ui / gallerie | Aggiornamento copertina galleria Islanda con scatto Brúarfoss

- **SitoDave (`L:\Sito_Dave`)**:
  - Sostituita l'immagine di copertina della galleria **Islanda** (`assets/galleries/cover_islanda.jpg`) con lo scatto iconico verticale delle acque turchesi glaciali di *Brúarfoss* tra rocce laviche e neve.


## [2026-08-27] ui / gallerie | Aggiornamento copertina galleria Madeira con scatto foresta di Fanal

- **SitoDave (`L:\Sito_Dave`)**:
  - Sostituita l'immagine di copertina della galleria **Madeira** (`assets/galleries/cover_madeira.jpg`) con lo scatto iconico verticale dell'albero millenario e tronco muschioso avvolto dalla nebbia nella foresta di *Fanal*.


## [2026-08-27] ui / gallerie | Aggiornamento copertina galleria Tenerife con scatto Roques de García

- **SitoDave (`L:\Sito_Dave`)**:
  - Sostituita l'immagine di copertina della galleria **Tenerife** (`assets/galleries/cover_tenerife.jpg`) con lo scatto iconico verticale del torrione vulcanico di *Roques de García* / Teide National Park con il sentiero dorato.


## [2026-08-27] feature / gallerie | Integrazione portfolio fotografico completo (Islanda, Tenerife, Madeira)

- **SitoDave (`L:\Sito_Dave`)**:
  - Integrate tutte le fotografie selezionate per le 3 gallerie:
    - **Islanda** (24 foto da `L:\1_Social\SITO DATA\Islanda\selected`): salvate in `assets/galleries/islanda/` con nuova copertina `cover_islanda.jpg`.
    - **Tenerife** (28 foto da `L:\1_Social\SITO DATA\Tenerife\selected`): salvate in `assets/galleries/tenerife/` con nuova copertina `cover_tenerife.jpg`.
    - **Madeira** (14 foto da `L:\1_Social\SITO DATA\Madeira\selected`): salvate in `assets/galleries/madeira/` con nuova copertina `cover_madeira.jpg`.
  - Applicato rigoroso ordinamento di prestigio con fregi **1x**:
    1. `1X Awarded` (badge oro/ambra)
    2. `1X Published` (badge azzurro/ciano)
    3. `1X Accepted` (badge viola/magenta)
    4. Seguite da tutte le altre fotografie d'impatto e Top 10.
  - **Eliminati tutti i counter numerici** da card, badge, modali e lightbox.
  - Sviluppato **Lightbox Immersivo a Schermo Intero**:
    - Apertura in sovraimpressione al click sul thumbnail.
    - Pulsante "×" in alto a destra per tornare alla vista precedente.
    - Frecce di navigazione laterali fluttuanti (Sinistra / Destra) + supporto tastiera (Freccia Sinistra, Freccia Destra, Escape).


## [2026-08-27] ui / gallerie | Rimozione galleria Montagna e ottimizzazione griglia

- **SitoDave (`L:\Sito_Dave`)**:
  - Rimossa la galleria **Montagna** da:
    - `index.html` (sezione Gallerie Fotografiche `#gallerie`).
    - `data/galleries.json` e `DEFAULT_GALLERIES_DATA` in `main.js`.
  - Ottimizzata la griglia `.galleries-grid` in `style.css` con layout a 3 colonne per le gallerie principali (**Islanda**, **Tenerife**, **Madeira**).


## [2026-08-27] planning / Instagram | Caroselli engagement e community

- Creato il progetto Canva 4:5 `DAHTe3PPkgA`, titolo `Caroselli Engagement — Davide Luongo`, composto da 39 slide modificabili.
- Ripreso il sistema visivo del carosello “Se domani spegnessero i social” usando le tre slide fornite da Davide come riferimento diretto.
- Inseriti dieci mini-caroselli basati su domande aperte e il format “Confessioni di un fotografo” con tre esempi.
- Le aree fotografiche restano vuote come placeholder. Nessun contenuto è stato pubblicato su Instagram.
- Correzione dello stato: il primo import non rispettava abbastanza il riferimento. Il progetto nativo successivo è `DAHTe5hl-LU`; soltanto cover e sviluppo del primo carosello risultano convertiti, modificabili e salvati. La raccolta completa non è pronta.

## [2026-08-26] ui / team | Collegamento profilo Instagram di Elia Marcon

- **SitoDave (`L:\Sito_Dave`)**:
  - Collegato il profilo Instagram di **Elia Marcon** (`https://www.instagram.com/elia.marcon/`) nella sezione Team in `index.html`:
    - Reso cliccabile l'avatar fotografico con anello luminoso e tooltip `Segui Elia su Instagram ↗`.
    - Aggiunto il pulsante dedicato `Segui @elia.marcon ↗`.


## [2026-08-26] ui / team | Collegamento profilo Instagram di Manuel Linari

- **SitoDave (`L:\Sito_Dave`)**:
  - Collegato il profilo Instagram di **Manuel Linari** (`https://www.instagram.com/manuel_linari/`) nella sezione Team in `index.html`:
    - Reso cliccabile l'avatar fotografico con anello luminoso e tooltip `Segui Manuel su Instagram ↗`.
    - Aggiunto il pulsante dedicato `Segui @manuel_linari ↗`.


## [2026-08-26] branding / ui | Generazione e integrazione favicon ufficiale del logo

- **SitoDave (`L:\Sito_Dave`)**:
  - Generato il pacchetto completo delle favicon ad alta nitidezza ritagliate dal pittogramma ufficiale (`assets/pittogramma.png`):
    - `favicon.ico` (multi-risoluzione 16x16, 32x32, 48x48, 64x64) nella root e in `assets/`.
    - `assets/favicon-32x32.png` e `assets/favicon-16x16.png` per i moderni browser desktop.
    - `assets/apple-touch-icon.png` (180x180) per smartphone iOS/Android e scorciatoie home screen.
  - Inseriti i relativi meta tag `<link rel="icon">` e `<link rel="apple-touch-icon">` in tutte le 35 pagine HTML del sito (Home, Blog, Workshop, Gear, Hospitality, One-to-One, Landing Pages e Admin).


## [2026-08-26] ui / team | Integrazione avatar Eleonora Fioravante da Instagram

- **SitoDave (`L:\Sito_Dave`)**:
  - Scaricato, ottimizzato e integrato l'avatar circolare ufficiale di **Eleonora Fioravante** (@travel.fiore) (`assets/team_eleonora_fioravante.jpg`) nella sezione Team di `index.html`.
  - Ora tutti i 6 componenti del team (Loris, Manuel, Elia, Luca, Eleonora, Mauro) dispongono di avatar fotografici professionali circolari con anello luminoso sfumato.


## [2026-08-26] ui / team | Correzione definitiva abbinamento avatar fotografici del team

- **SitoDave (`L:\Sito_Dave`)**:
  - Riassegnate correttamente tutte le foto del team in `index.html`:
    1. **Mauro Boccali** (`assets/team_mauro_boccali.jpg`): ritratto sul campo con fotocamera, treppiede e zaino nel prato verde.
    2. **Manuel Linari** (`assets/team_manuel_linari.jpg`): scatto outdoor seduto sul tronco nella foresta.
    3. **Elia Marcon** (`assets/team_elia_marcon.jpg`): ritratto su poltrona in pelle con fotocamera e teleobiettivo bianco.
    4. **Luca Sensoli** (`assets/team_luca_sensoli.jpg`): ritratto in quota sulle Dolomiti con le vette alpine.
    5. **Loris Ferrini** (`assets/team_loris_ferrini.jpg`): scatto astronomico con telescopio ed equipaggiamento notturno.


## [2026-08-26] ui / team | Aggiornamento avatar di Luca Sensoli con ritratto montano

- **SitoDave (`L:\Sito_Dave`)**:
  - Sostituita la foto avatar di **Luca Sensoli** (`assets/team_luca_sensoli.jpg`) con il nuovo ritratto in quota tra le vette alpine/dolomitiche, centrato e ritagliato a cerchio.


## [2026-08-26] ui / team | Integrazione avatar fotografici circolari per il team

- **SitoDave (`L:\Sito_Dave`)**:
  - Ottimizzati, ritagliati e integrati i 4 avatar fotografici circolari nella sezione *Vi Presento il Team* (`#team`) in `index.html`:
    1. **Loris Ferrini** (`assets/team_loris_ferrini.jpg`): scatto notturno con telescopio ed equipaggiamento astronomico sotto le stelle.
    2. **Manuel Linari** (`assets/team_manuel_linari.jpg`): ritratto sul campo con reflex Canon e treppiede.
    3. **Elia Marcon** (`assets/team_elia_marcon.jpg`): ritratto outdoor nella foresta su tronco muschioso.
    4. **Luca Sensoli** (`assets/team_luca_sensoli.jpg`): ritratto su poltrona in pelle con fotocamera e teleobiettivo.
  - Aggiunta in `style.css` la classe `.team-avatar-photo` con resa perfettamente circolare, preservando gli anelli luminosi sfumati (`team-avatar-ring`) e i collegamenti esterni.


## [2026-08-26] feature / hospitality | Player video Instagram Reel incorporati nelle card Case Study

- **SitoDave (`L:\Sito_Dave`)**:
  - Sostituite le immagini statiche nelle card delle collaborazioni in `travel-hospitality.html` con i player video embedded ufficiali di Instagram per **Hotel Keflavík** (`DTTC2x6iCTv`) e **Hotel Monopol** (`DNyEEpsWmie`).
  - I video sono ora riproducibili direttamente all'interno della pagina in formato verticale 9:16 con controlli nativi.


## [2026-08-26] feature / hospitality | Creazione landing page dedicata Travel & Hospitality

- **SitoDave (`L:\Sito_Dave`)**:
  - Creata la nuova landing page B2B `travel-hospitality.html` dedicata a hotel, resort e brand di viaggio:
    - Hero section immersiva con visual aurora e van, metriche chiave e posizionamento come *Travel & Hospitality Videomaker*.
    - Griglia dei 4 servizi chiave per le strutture: *Reel 4K (9:16)*, *Libreria Fotografica d'Ambiente & Lifestyle*, *Integrazione della Destinazione*, *Licenza Commerciale & Collaborazione Social*.
    - Showcase interattivo dei Case Studies con link diretti ai Reel Instagram di **Hotel Keflavík (Islanda)** e **Hotel Monopol (Tenerife)**.
    - Spiegazione del metodo di lavoro in 4 step (*Briefing*, *Shooting*, *Post-produzione*, *Consegna & Boost*).
    - Modale e form di contatto dedicato alle strutture ricettive.
  - Aggiornata la card **Travel & Hospitality** nell'homepage (`index.html`) per rendere l'immagine, il titolo e il pulsante cliccabili direttamente verso `travel-hospitality.html`.


## [2026-08-26] ui / homepage | Aggiornamento immagine di copertina Travel & Hospitality

- **SitoDave (`L:\Sito_Dave`)**:
  - Sostituita l'immagine di copertina della card **Travel & Hospitality** con il nuovo scatto d'impatto con aurora boreale e van/camper (`assets/travel_hospitality_aurora.jpg`), ottimizzato per il web.


## [2026-08-26] ui / homepage | Aggiornamento Travel & Hospitality con anteprime Reel Instagram

- **SitoDave (`L:\Sito_Dave`)**:
  - Aggiornata la card **Travel & Hospitality** nella sezione *Progetti Paralleli* (`#other-projects`) in `index.html`:
    - Riformulato il testo editoriale e il posizionamento come *Travel & Hospitality Videomaker* (creazione di reel cinematici e storytelling emozionale del soggiorno integrato al territorio).
    - Integrato un blocco di anteprima interattivo con collegamenti diretti ai due reel ufficiali Instagram verificati:
      1. **Hotel Keflavík (Islanda)** (`https://www.instagram.com/reel/DTTC2x6iCTv/`)
      2. **Hotel Monopol (Tenerife)** (`https://www.instagram.com/reel/DNyEEpsWmie/`)
    - Aggiornato il pulsante di contatto in `Proponi una Collaborazione →` collegato alla modale con oggetto preimpostato `Collaborazione Travel & Hospitality`.


## [2026-08-26] ui / homepage | Impostata la card Wedding nei Progetti Paralleli in stato Coming Soon

- **SitoDave (`L:\Sito_Dave`)**:
  - Aggiornata la card **Wedding** nella sezione *Progetti Paralleli* (`#other-projects`) in `index.html`:
    - Applicato il placeholder visivo `neon-pink-card-placeholder` con testo animato flicker `COMING SOON` (coerente con la sezione *Viaggi 2027*).
    - Aggiornato il badge di stato da `Disponibile` a `Coming Soon` (`badge-status upcoming`).
    - Aggiornata la CTA in `Richiedi Info Wedding →` collegata alla finestra modale per le richieste di informazioni.


## [2026-08-25] export / PDF | Raccolta professionale articoli SIGMA

- Esportati dal nuovo sito locale, senza modificare le pagine sorgente, i quattro articoli dedicati a **SIGMA 14mm F1.4**, **24-70mm F2.8 DG DN II Art**, **28-105mm F2.8 DG DN Art** e **28-45mm F1.8 DG DN Art**.
- Creati quattro PDF singoli e una raccolta unica di 27 pagine in `output/pdf/` nel progetto Codex `Sito`.
- Conservati testi, titoli, immagini, tabelle e gerarchia editoriale; applicata una resa A4 con margini da stampa e controllata visivamente su apertura, pagine interne e chiusura.
- Nota editoriale: nei tre articoli riscritti restano didascalie con diciture placeholder già presenti nelle pagine locali. Non sono state corrette durante l'esportazione per rispettare la richiesta di non modificare i contenuti del sito.

## [2026-08-25] editorial / blog | Riscrittura completa dei tre articoli Sigma (24-70mm II, 28-105mm, 28-45mm)

- **SitoDave (`L:\Sito_Dave`)**:
  - Riscritto completamente il contenuto editoriale dei tre articoli dedicati alle ottiche Sigma, adottando la struttura, la profondità, il ritmo narrativo e la gerarchia visiva dell'articolo di riferimento **Sigma 14mm F1.4 DG DN Art**:
    1. **Sigma 24-70mm F2.8 DG DN II Art** (`blog/test-sigma-24-70mm-art.html`):
       - Sviluppata la contraddizione fondante: *"Vedo il mondo a 14mm, ma il 24-70 è il primo che metto nello zaino"*.
       - Analizzata la personalità ottica a 24mm (distorsione utile ed effetto immersivo), la tenuta sui 60MP+, il margine di crop a 70mm, l'autofocus HLA e la netta riduzione di peso/volume.
    2. **Sigma 28-105mm F2.8 DG DN Art** (`blog/test-sigma-28-105mm-art.html`):
       - Strutturato l'articolo su due piani distinti: *Santo Graal nel Wedding* (105mm a F2.8 costante senza cambi ottica) vs *Limiti nel Landscape* (i 4mm mancanti tra 24 e 28mm e la gestione del kit da trekking).
       - Approfondito il concetto fondamentale di *"valutare l'obiettivo dentro il kit reale e non isolato"*.
    3. **Sigma 28-45mm F1.8 DG DN Art** (`blog/test-sigma-28-45mm-art.html`):
       - Sviluppato il concetto di *"tre ottiche fisse F1.8 in un unico zoom"*.
       - Spiegata la meccanica dello *zoom interno* con baricentro invariato (ideale su astroinseguitore e gimbal).
       - Raccontata l'esperienza nel wedding (movimento consapevole) e la straordinaria resa del coma a F1.8 lungo tutto il range in astrofotografia (*"entrato a gamba tesa nell'astro kit per restarci"*).
  - Inseriti placeholder espliciti e descrittivi per tutte le immagini intermedie, crop e confronti, con relative tabelle tecniche e griglie PRO/CONTRO.


## [2026-08-25] feature / one-eyeland | Integrazione dei 2 premi ufficiali One Eyeland (Italy Rank #1 e Silver Award)

- **SitoDave (`L:\Sito_Dave`)**:
  - Analizzate le immagini ufficiali One Eyeland (`World's Top 10 Fine Art Photo Contest 2025`):
    1. **Italy Rank #1 (1° Classificato Italia)** • Fotografia *Roque Cinchado under the Galactic Core (Tenerife)* con badge dorato Top 10 e logo One Eyeland.
    2. **Silver Award (Medaglia d'Argento)** • Fotografia *Roque Cinchado under the Galactic Core (Tenerife)* con badge d'argento Top 10 e logo One Eyeland.
  - Ottimizzati e salvati gli asset in `assets/awards/one_eyeland_rank1_italy_2025.jpg` e `assets/awards/one_eyeland_silver_2025.jpg`.
  - Integrato il link diretto ufficiale di verifica: `https://oneeyeland.com/world-top10-fine-art-photographers-2025`.
  - Aggiornato `data/awards.json`, sincronizzato `main.js` ed impostato il badge contatore homepage su **One Eyeland (2)**.


## [2026-08-25] feature / bpa | Integrazione completa dei 5 premi Best Photography Awards

- **SitoDave (`L:\Sito_Dave`)**:
  - Eseguita scansione accurata dell'archivio postale Thunderbird (`daveluongo.ph@gmail.com`) e verificati i 5 riconoscimenti ufficiali assegnati da Best Photography Awards:
    1. **Silver Medal (2° Posto)** • Categoria Nature (Entry #3909, Edizione 2025-26)
    2. **Bronze Medal (3° Posto)** • Categoria Night Photography (Entry #3908, Edizione 2025-26)
    3. **Blue Medal (Honorable Mention)** • Categoria Nature (Entry #3908, Edizione 2025-26)
    4. **Blue Medal (Honorable Mention)** • Categoria Nature (Entry #4075, Edizione 2025-26)
    5. **Blue Medal (Honorable Mention)** • Categoria Nature (Entry #2477, Edizione 2024-25, *Pan di marmotta*)
  - Integrati i link di verifica ufficiali diretti per ciascuno dei 5 premi, le medaglie associate e le fotografie premiate in alta definizione.
  - Aggiornato il contatore nella barra homepage a **BPA (5)**.


## [2026-08-25] decision / sito | Ottimizzazione rimandata alla chiusura delle modifiche

- Davide continua in autonomia le modifiche al nuovo sito.
- Nessun intervento di ottimizzazione va applicato finché struttura, contenuti e asset non saranno dichiarati conclusi.
- A sito finito verrà preparato uno script unico di ottimizzazione con backup, verifiche prima/dopo e possibilità di rollback.

## [2026-08-25] fix / awards | Incorporamento dati completi premi e gallerie in main.js per protocollo locale

- **SitoDave (`L:\Sito_Dave`)**:
  - Incorporati direttamente in `main.js` (`DEFAULT_AWARDS_DATA` e `DEFAULT_GALLERIES_DATA`) tutti i certificati, le medaglie, le 6 opere 1x e le 4 gallerie fotografiche.
  - Risolto il problema di visualizzazione quando il sito viene aperto in locale su protocollo `file://` (dove le policy di sicurezza dei browser bloccano le `fetch` locali dei file JSON).
  - Aggiornati i badge numerici dei concorsi in `index.html`: **BPA (3)**, **One Eyeland (1)**, **1x.com (7)**.


## [2026-08-25] feature / awards | Integrazione Certificati, Medaglie e Banner Ufficiali dei Concorsi

- **SitoDave (`L:\Sito_Dave`)**:
  - Estratti e integrati in `assets/awards/` tutti i materiali e i certificati ufficiali:
    - **Best Photography Awards**: medaglie ufficiali (Silver Medal, Bronze Medal, Blue Medal) e fotografie premiate (Astrofotografia Nivolet e Paesaggio).
    - **1x.com**: certificato ufficiale Awarded Photographer (`awarded_photographer_certificate-796527.jpg`) e 6 banner ufficiali delle opere premiate e pubblicate dai curatori.
    - **One Eyeland**: vittoria Fine Art 2025 Country Winner Italia (Rank 1 con 10 punti).
  - Aggiornato `data/awards.json` con metadati reali, percorsi delle immagini e link diretti ai portali di verifica.
  - Aggiornato `main.js` per mostrare le medaglie nelle card e i certificati/banner in alta definizione nel popup di verifica con pulsante di verifica diretta.


## [2026-08-25] audit / sito | Verifica nuovo sito e articoli SIGMA

- Confrontato `L:\Sito_Dave` sul ramo `main`, commit `0759587`, con lo stato registrato nel Second Brain.
- Integrato l'audit di concept dopo la precisazione di Davide: efficacia del posizionamento, chiarezza della promessa, gerarchia tra offerta principale e progetti paralleli, ruolo di gallerie, premi, team e articoli SIGMA.
- Esito concettuale: identità fotografica e prove sono forti, ma la homepage non rende ancora centrale il Metodo SIS; troppi contenuti ricevono lo stesso peso e la biografia arriva troppo tardi.
- Distinti i flussi operativi dai segnaposto intenzionali: Dardagna pubblicata con flusso autonomo; Canfaito e Foreste locali con fotografie da sostituire; viaggi 2027, workshop 2027 e fotochiacchierate ancora informativi.
- Verificate le nuove sezioni Premi e Gallerie; i banner dei certificati premio risultano ancora placeholder.
- Rilevati link partner vuoti nei footer e più copie delle landing da mantenere sincronizzate.
- Auditati i cinque articoli SIGMA locali: struttura completa, ma tono troppo promozionale, introduzioni duplicate e affermazioni tecniche assolute da verificare.
- Creata la nota [`wiki/reports/site-audit-2026-08-25.md`](reports/site-audit-2026-08-25.md) con problemi, priorità e piano di revisione.
- Nessuna modifica applicata al repository del sito.

## [2026-08-25] archive / awards | Materiali One Eyeland aggiunti manualmente

- Confermata la presenza in `L:\1_Social\One Eyeland` di `watermark-socialcrop.jpg` e `watermark-socialcrop (1).jpg`, aggiunti manualmente da Davide.
- I file sono stati lasciati invariati; i nomi non permettono da soli di associare con certezza ciascuna immagine al relativo premio.

## [2026-08-25] fix / awards | Recuperata menzione d'onore BPA 2024

- Identificata nella galleria ufficiale Best Photography Awards 2024 la menzione d'onore di Davide Luongo in Amateur Nature per `Pan di marmotta` (`entry=2477`, `form_id=2240`).
- Scaricata l'immagine ufficiale in `L:\1_Social\Best Photography Awards\2024 - Honorable Mention - Pan di marmotta - Davide Luongo.jpg` e aggiornato il manifesto con URL di verifica e SHA-256.
- La mail del 27 agosto 2024 è una conferma d'iscrizione, non la comunicazione del premio; il risultato è stato quindi verificato sulla galleria BPA.

## [2026-08-25] fix / footer | Aggiornamento canali Social (Instagram @davepics_91, rimozione Facebook, aggiunta YouTube @davepics_91)

- **SitoDave (`L:\Sito_Dave`)**:
  - Aggiornato il link Instagram nel footer di `index.html` e `one-to-one/one-to-one.html` verso `https://www.instagram.com/davepics_91/` (`@davepics_91`).
  - Rimosso il link obsoleto a Facebook.
  - Aggiunto il link ufficiale a YouTube verso `https://www.youtube.com/@davepics_91` (`@davepics_91`).


## [2026-08-25] archive / awards | Raccolta materiali premi fotografici dalle email

- Cercate nella casella Gmail disponibile le comunicazioni relative a Best Photography Awards, One Eyeland e 1x, distinguendo i risultati personali dalle newsletter e dalle call for entry.
- Salvati in `L:\1_Social\Best Photography Awards` i materiali BPA 2024-25 e 2025-26: medaglie blu, bronzo e argento e tre fotografie associate.
- Salvati in `L:\1_Social\1x` sei file social delle fotografie premiate e il certificato ufficiale `awarded_photographer_certificate-796527.jpg`.
- Verificata nell'email One Eyeland la vittoria Fine Art 2025 come Country Winner per l'Italia, rank 1 con 10 punti. Certificati e badge non sono stati scaricati perché la pagina dedicata richiede un login One Eyeland separato.
- Creato `L:\1_Social\awards_download_manifest_2026-08-25.csv` con stato, destinazione e SHA-256; un duplicato BPA è stato rilevato e non copiato.

## [2026-08-25] feature / galleries | Nuova area Gallerie Fotografiche (Islanda, Tenerife, Madeira, Montagna)

- **SitoDave (`L:\Sito_Dave`)**:
  - Creata la nuova sezione **Gallerie Fotografiche** (`#gallerie`) in `index.html` con 4 card verticali d'impatto ad alto contrasto e tipografia dedicata: **Islanda**, **Tenerife**, **Madeira** e **Montagna**.
  - Aggiunto il link `Gallerie` nella navbar per una navigazione rapida.
  - Creata la base dati in `data/galleries.json` con 10 immagini/placeholder strutturate per ciascuna delle 4 gallerie (titolo, didascalia, thumb, e numerazione `1 / 10`).
  - Implementato in `main.js` il sistema di modali/lightbox:
    - Popup della galleria con griglia responsive a 10 foto.
    - Lightbox ingrandito per la visualizzazione a pieno schermo con navigazione foto precedente/successiva (`←` / `→`), supporto a tastiera (tasto ESC, frecce) e swipe.
  - Aggiunti stili dedicati in `style.css` e verificata la test suite (29/29 superati).


## [2026-08-25] clean / homepage | Rimozione card di anteprima articoli dal blog

- **SitoDave (`L:\Sito_Dave`)**:
  - Rimosse le 3 card di anteprima articoli da `index.html`.
  - Trasformata la sezione *Blog & Pubblicazioni* in un banner pulito ed elegante con titolo, descrizione e pulsante di collegamento rapido **"Vedi Tutti gli Articoli →"** che porta direttamente all'archivio completo `blog/blog.html`.
  - Pulito `main.js` rimuovendo il codice ridondante di iniezione delle card in homepage.


## [2026-08-25] fix / blog | Eliminazione scritta "Vai al Blog completo" e fallback schede reali

- **SitoDave (`L:\Sito_Dave`)**:
  - Rimossa la stringa di fallback "Vai al Blog completo" in `main.js`.
  - Integrato un fallback resiliente con gli articoli in evidenza reali (`DEFAULT_HOMEPAGE_ARTICLES`), garantendo che la griglia del blog mostri sempre le card complete e formattate (anche in caso di consultazione locale su protocollo `file://` o fetch offline).


## [2026-08-25] feature / awards | Sezione Premi & Riconoscimenti con Contatori Dinamici e Modal di Verifica

- **SitoDave (`L:\Sito_Dave`)**:
  - Creata la nuova area **Premi & Riconoscimenti** subito sotto il carosello delle recensioni in `index.html`.
  - Aggiunti i badge interattivi per i concorsi richiesti: **Best Photography Awards** (BPA), **One Eyeland** e **1x.com**, con pillola contatore incrementale alimentata dinamicamente dal numero di premi vinti.
  - Creata la base dati strutturata in `data/awards.json` contenente per ciascun concorso l'elenco premi, l'anno, il titolo della menzione/vittoria e l'opera fotografica associata.
  - Implementato in `main.js` il sistema di modali/popup:
    - Popup di concorso con l'elenco dei riconoscimenti e pulsante *"Verifica Riconoscimento ↗"*.
    - Popup di verifica/anteprima certificato (attualmente con placeholder dedicato e pronto per accogliere i banner ufficiali definitivi).
  - Aggiunti stili dedicati in `style.css` e verificata la test suite (29/29 superati).


## [2026-08-25] style / team | Layout Team (4 membri prima riga + 2 membri centrati seconda riga)

- **SitoDave (`L:\Sito_Dave`)**:
  - Aggiornato il layout CSS di `.team-grid` e `.team-card` in `style.css`: configurato un layout a 4 colonne per la prima riga (`flex: 0 0 calc(25% - 1.5rem)`) con `justify-content: center`, in modo che i 2 membri sottostanti risultino posizionati al centro della sezione, sotto le card centrali.
  - Mantenuta piena responsività: 2 colonne per riga su tablet e 1 colonna su smartphone.


## [2026-08-25] fix / ui | Ripristino Caroselli 3D Rotanti per Workshop e Viaggi

- **SitoDave (`L:\Sito_Dave`)**:
  - Ripristinato e integrato nel motore globale `main.js` il sistema di caroselli 3D rotanti con gestione classi (`is-active`, `is-previous`, `is-next`, `is-hidden`) per tutte le sezioni `[data-carousel]`.
  - Aggiunti controlli di navigazione completi (frecce circolari interattive `data-carousel-prev` / `data-carousel-next` e contatore di stato `.carousel-status-pill`) nelle testate di Workshop 2026 e Viaggi 2027 in `index.html`.
  - Aggiunto supporto completo a rotazione con clic su card laterale, hover/pointerenter, frecce da tastiera e swipe touch su mobile.
  - Aggiornati stili in `style.css` e test suite (29/29 superati).


## [2026-08-25] fix / navigation | Collegamento pulsante hero One-to-One

- **SitoDave (`L:\Sito_Dave`)**:
  - Aggiornato il pulsante secondario della Hero in `index.html` ("Corsi One-to-One", posizionato accanto a "Scegli la tua prossima avventura"): sostituito il vecchio anchor `#corsi` con il link diretto alla pagina dedicata `one-to-one/one-to-one.html`.
  - Verificata la navigazione coerente tra navbar, hero e footer. Test suite (29 test) superata al 100%.


## [2026-08-24] adaptation / Instagram | Asterra Z+ in 60 secondi

- Condensato lo script YouTube Asterra Z+ in una versione parlata per Reel da circa 60 secondi.
- Conservato il punto centrale degli 850 grammi come riduzione del peso fisico e del carico mentale; chiusura lasciata sul futuro test sul campo.
- Esportate una versione italiana e una traduzione inglese naturale in due PDF locali su pagina singola. I file non sono stati copiati nel repository.

## [2026-08-24] production / YouTube | Script Asterra Z+

- Recuperato e impaginato lo script completo del primo contatto con Asterra Z+, mantenendo le indicazioni di ripresa.
- Prodotti due PDF locali: versione italiana e traduzione inglese naturale per il parlato.
- Registrato come passaggio successivo il test sul campo a 100, 200 e 400 mm. I PDF non sono stati copiati nel repository.

## [2026-08-24] archive / formazione | Serie UGC Starter Kit

- Individuate nella casella professionale Aruba le sette email inviate da Noemi Colaianni tra l'8 e il 20 giugno 2026 e verificate come lette.
- La serie tratta avvio nel lavoro UGC, differenza tra creator e influencer, criteri usati dai brand, errori iniziali, tariffe dichiarate, scelta della formazione e invito finale al percorso commerciale.
- Nessun allegato tradizionale. Scaricata fuori dal repository la guida PDF collegata; gli altri link portano a Instagram, YouTube, WhatsApp o pagine di testimonianze.
- Nessun contenuto integrale delle email, dato privato o file scaricato è stato aggiunto alla wiki.

## [2026-08-24] refinement / Instagram | Tono della bio

- Rivista la bio proposta per eliminare la possibile distanza creata da “ti aiuto” e dalla promessa assoluta “con me diventerà semplice”.
- Preferita la formulazione “La fotografia di paesaggio sembra complessa. Insieme la rendiamo più semplice”, coerente con il ruolo di guida e con il tono paritario definito nel Metodo SIS.
- Nessuna modifica applicata al profilo Instagram.

## [2026-08-24] planning / Instagram | Nuova bio orientata alla conversione

- Verificata direttamente la bio pubblica di `@davepics_91`: ruolo, ambassador e premi occupano lo spazio senza spiegare destinatario, risultato e offerta.
- Preparata una nuova bio in italiano centrata su metodo, sviluppo di una fotografia personale, workshop, percorsi individuali e CTA verso il Friuli.
- La proposta è registrata per revisione; nessuna modifica applicata al profilo Instagram.

## [2026-08-24] ingest / brand | Verifica completa fonti Metodo SIS su Drive

- Letta in sola lettura la cartella Drive condivisa da Davide: tre dispense SIS, sedici esercizi compilati e il documento finale “Davide Luongo - La Bussola”.
- Verificata direttamente la provenienza dei contenuti già sintetizzati il 5 agosto, senza copiare gli allegati originali nel repository.
- Integrati nella pagina identitaria la storia formativa con Franz, Gaspare Silverii ed Erik, l'esempio cliente di Flavio, il cliente ideale, i confini dell'offerta e l'architettura editoriale proposta dalla Bussola.
- Nessun file o dato della cartella Drive è stato modificato.

## [2026-08-21] diagnosis / backend | WordPress Aruba e FastAPI locale non collegati

- Verificato in sola lettura il nuovo `https://www.davideluongo.it/`: il dominio serve WordPress e `/wp-admin/` reindirizza correttamente alla schermata di login, senza pagina bianca, loop o errore PHP visibile.
- `https://www.davideluongo.it/api/health` restituisce la pagina 404 di WordPress: il backend FastAPI di `L:\Sito_Dave` non è pubblicato né instradato sul dominio Aruba.
- Verificato `L:\Sito_Dave` in locale senza modifiche: avvio con `python -m backend.run`, `/api/health` HTTP 200, `/admin/` HTTP 200 e suite completa con 29 test superati.
- Diagnosi: il codice FastAPI locale funziona; il problema è il disallineamento architetturale/deployment tra il nuovo WordPress su Aruba e il backend presente nel repository. Nessuna modifica applicata al sito o a WordPress.

## [2026-08-21] feature / backend / admin | Evoluzione Backend FastAPI, CRM Contatti, Template Esperienze e 2FA Admin

- **SitoDave (`L:\Sito_Dave`)**:
  - **Export Partecipanti Estemporaneo**: Implementato endpoint isolato `GET /api/admin/participants/export` per il download istantaneo in XLSX (fogli Partecipanti, Riepilogo, Costi) con filtri per stato, data e formula, sanificazione formule `=/+/-/@` e nessuna alterazione di stato o cutoff.
  - **Template Esperienze & Viaggi Internazionali**: Modelli unificati con template versionati `workshop-v1` e `international-trip-v1`, controlli pre-pubblicazione (Tour Operator, documenti, date, prezzi, assenza placeholder `[TODO]`), wizard e render deterministico HTML.
  - **CRM Contatti & Rubrica**: Modello dati relazionale completo (`Contact`, `ContactInteraction`, `Tag`), acquisizione automatica da form contatti, avvisi e ordini PayPal con deduplicazione (email/telefono) e calcolo stati (`new_lead` -> `customer` -> `loyal_customer`), gestione blacklist con motivo, import/export CSV con UTF-8 BOM, delimitatore configurabile e strategie di risoluzione conflitti.
  - **Autenticazione 2FA Email OTP & Recovery Codes**: Login a due fasi obbligatorio con codice a 6 cifre inviato via email (validità 10 min, cooldown 60s, max 5 tentativi), challenge token HMAC effimero e 8 codici di recupero monouso per emergenza, gestione revoca sessioni multiple.
  - **Pipeline Video & Background Jobs**: Endpoint `POST /upload-video` con transcodifica FFmpeg asincrona (1080p, 720p H.264 web-ready, faststart, audio AAC, poster WebP/JPEG), gestione formato verticale e tracciamento progresso in database `Job`.
  - **Backup SQLite Atomico**: Servizio di copia atomica a caldo con verifica di integrità `PRAGMA quick_check`, hash SHA-256 e download protetto da admin panel.
  - **Frontend Admin Panel**: Ridisegnate `admin/index.html` (login 2FA), `admin/dashboard.html`, `admin/admin.js` e `admin/admin.css` con tab e modali dedicate per Esperienze/Viaggi, CRM contatti, Media & Video, Sicurezza e Backup.
  - **Qualità & Test**: Suite estesa con 29 test automatizzati pytest (`tests/test_evolution.py` + baseline completa) superati con successo (29 passed).
- **Davide Second Brain**: Aggiornata documentazione di progetto e registro log; lint wiki verificato senza errori.


## [2026-08-21] feature / content | Riprogettazione Pagina One-to-One e Motore Pricing

- **SitoDave (`L:\Sito_Dave`)**:
  - Riprogettata la pagina `one-to-one/one-to-one.html` secondo le direttive visive e commerciali:
    - Footer unificato e coerente al 100% con `index.html` (P.IVA IT03043130737, link e colonne identiche).
    - Inseriti 3 confronti RAW / Elaborato orizzontali subito sotto la Hero (Via Lattea Nivolet, Cascate del Dardagna, Laghi di Fusine) con slider fluido mouse, touch e tastiera.
    - Sezione Vantaggi riscritta in prima persona: "In gruppo è sicuramente bellissimo, ma nel One-to-One sono tutto per te", card personalizzazione ("Costruire il tuo stile, non copiare il mio") e card registrazioni/Drive condiviso con file .xmp, .psd e appunti Gemini.
    - Due percorsi principali (Percorso da remoto e Percorso dal vivo) con pulsante "Richiedi un preventivo" e modale accessibile collegata a `api/send-info-email.php`.
    - Terza card "Acquista le tue ore": selettore 1..5 ore con calcolo dinamico del prezzo (80 €/h, sconti progressivi 0%, 10%, 20%, 30%, 40%), prezzi barrati, badge percentuale e checkout PayPal Sandbox integrato con validazione server-side.
    - Come funziona il percorso in 4 step e 9 FAQ con accordion accessibile.
  - Aggiornati i backend `backend/app/routes/paypal.py` e `api/create-paypal-order.php` con calcolo sicuro dei prezzi e test di regressione pytest passati (23/23).
- **Davide Second Brain**: Aggiornato registro modifiche e allineata la documentazione operativa.


## [2026-08-21] audit / planning | Evoluzione backend SitoDave

- Auditata la baseline FastAPI, SQLite e admin senza modificare il sito.
- Confermate funzioni già presenti: CMS a blocchi, revisioni, workshop, partecipanti, PayPal Sandbox, report XLSX, sicurezza sessioni e pipeline immagini fino a 2048 px.
- Definiti i prossimi ambiti: export partecipanti indipendente dal cutoff, template uniformi per workshop e viaggi, CRM con CSV e blacklist, video 1080p/720p e OTP email di dieci minuti.
- Durante l'audit sono comparsi sei asset RAW/elaborato non versionati nel repository del sito; sono stati lasciati intatti come modifiche esterne.
- Nessuna modifica applicata a `Sito_Dave`; il risultato operativo di questa fase è un prompt per Antigravity.

## [2026-08-21] planning | Nuova impostazione commerciale One-to-One

- Registrata la proposta di revisione della pagina: footer coerente con il sito, tre confronti RAW/elaborato, due percorsi principali (remoto e dal vivo) e una terza scheda per comprare ore.
- Definiti materiali delle lezioni online (registrazione, appunti Gemini, XMP e PSD), contatto telefonico entro il giorno successivo e posizionamento centrato sullo sviluppo dello stile personale dello studente.
- Il prezzo base richiesto è 80 euro l'ora. La regola dello sconto progressivo necessita di una formula e di un limite espliciti prima di implementare il pagamento PayPal.
- Nessuna modifica eseguita sul sito in questa fase: il risultato richiesto è un prompt operativo per Antigravity.

## [2026-08-21] audit | Analisi pagina One-to-One

- Analizzata in sola lettura `L:\Sito_Dave\one-to-one\one-to-one.html` insieme a `style.css` e `main.js`.
- La pagina ha una struttura completa (hero, vantaggi, tre percorsi, metodo, FAQ e CTA), ma non chiarisce prezzi, condizioni, credenziali del docente, prove sociali e differenze operative tra le formule.
- Rilevati problemi tecnici da correggere in un intervento successivo: conferma di invio mostrata anche in caso di errore API; FAQ inizialmente aperte e primo clic inefficace; selettore inglese quasi privo di traduzioni per questa pagina; modale senza gestione completa di tastiera, focus e attributi ARIA; menu principale nascosto sotto 768 px senza alternativa.
- Nessuna modifica eseguita sul sito. Il browser integrato non consente di aprire URL `file:///`, quindi il responsive è stato valutato dal codice e richiede ancora una verifica visiva renderizzata.

## [2026-08-21] feature / content | Aggiornamento Homepage SitoDave (Story, Blog dinamico, Behind the Shot, Team)

- **SitoDave commit `e7cb68b`**:
  - **Pagina One to One (`one-to-one/one-to-one.html`)**: Istituita la pagina dedicata ai percorsi formativi individuali e mentorship di Davide Luongo, con 3 moduli formativi (Astrofotografia sul Campo, Post-Produzione Digitale avanzata e Portfolio Review/Fine Art), sezione Metodo in 4 step, FAQ e modulo di richiesta info taggato per `info@davideluongo.it`.
  - **Navigazione & Footer**: Collegata la voce "One to One" nei menu di navigazione e nei footer di tutto il sito (`index.html`, `blog/blog.html`, `gear/gear.html`).
- Allineato e sincronizzato repository `DavideSecondBrain`.


- **SitoDave commit `4aa6eb5`** (`feat(paypal): integra prenotazioni e pagamenti PayPal Sandbox`):
  - Implementato modal di prenotazione multi-step con PayPal JS SDK: l'utente sceglie tra caparra €50 (saldo in loco) o saldo completo €350 con eventuale "Paga in 3 rate" gestito da PayPal.
  - Backend: endpoint `/api/create-paypal-order`, `/api/capture-paypal-order`, `/api/validate-coupon`, `/api/bookings`, `/api/save-coupons`, `/api/mark-balance-paid` tutti testati e funzionanti in Sandbox.
  - Coupon: `DAVEPRO10` (−10%, validato €315 su €350) e `EARLYBIRD50` (prezzo fisso €300) con preview live nel modal.
  - Admin panel aggiornato: tab Prenotazioni con stato pagamenti, PayPal IDs, pulsante "Segna Saldo Pagato"; editor coupon con campi separati `percentage`/`fixedPrice`, limite utilizzi e descrizione.
  - `.gitignore` aggiornato: esclude `private/`, `backend/.venv/`, `data/bookings.json`, credenziali.
- **Unificazione Second Brain**: il branch `chore/conservative-llm-provenance` (41 commit) è stato mergiato in `main` con fast-forward. Entrambi i repository GitHub (`SitoDave` e `DavideSecondBrain`) sono stati pushati e allineati.
- Nessuna credenziale, password, ID sandbox o informazione privata è stata inclusa nel commit o nella wiki.

## [2026-08-10] maintenance | Allineamento Second Brain con SitoDave e produzione Friuli
- Verificato `SitoDave/main` al commit `825ac18` e confrontato lo stato della wiki con il repository e la pagina pubblica `Friuli_2026`.
- Aggiornato il progetto sito da `completed` ad `active` per riflettere backend FastAPI, CMS, coupon, report, email e flussi PayPal ancora in consolidamento.
- Corretti quota, caparra, location e programma del Workshop Friuli; rimossa l'indicazione obsoleta di una sessione notturna ufficiale.
- Registrata la correzione del modulo informazioni: errore SMTP backend risolto con fallback sul mailer locale e test end-to-end HTTP 200.
- Aggiornati dashboard, prossime azioni e stato operativo del Second Brain.
- Nessuna credenziale, password, database o informazione privata è stata trasferita nella wiki pubblicabile.


## [2026-08-05] ingest / strategy | Instagram, Metodo SIS e Bussola
- Integrata in forma conservativa la conversazione “Analisi profilo Instagram” e il playbook PDF “Sistema Dave — Strategia di Brand e Marketing”.
- Sintetizzati i punti verificabili ripresi da dispense SIS, esercizi e PDF finale “Bussola”; gli allegati originali non sono stati copiati perché non disponibili nel repository.
- Create `wiki/knowledge/brand-identity-metodo-sis.md` e `wiki/knowledge/instagram-conversion-strategy.md`.
- Aggiornate le pagine di profilo, content/personal brand, strategia social e domande aperte senza rimuovere contenuti esistenti.
- Conservato Reach / Trust / Conversion e reso più identitario con semplicità, serenità, autonomia, esperienza e sviluppo della visione personale.
- Registrate come ipotesi da validare metriche prive di definizione completa, target e claim non ancora approvati.

## [2026-07-31] maintenance | Aggiornamento conservativo e provenienza LLM
- Verificata l'assenza di materiale inequivocabilmente relativo al lavoro aziendale da dipendente; nessun contenuto esistente è stato eliminato.
- Preservati integralmente documentazione fotografica, workflow e contenuti relativi al sito web.
- Aggiunto `wiki/provenance/llm-provenance.md` come registro centrale e non invasivo della provenienza ChatGPT, Antigravity, Kimi e Codex.
- Aggiunto `wiki/reports/conservative-update-2026-07-31.md` con riepilogo e verifiche.

## [2026-07-28] setup | Creazione repository
- Creata l'architettura `raw / wiki / schema`.
- Aggiunte pagine iniziali per profilo, aree, progetti, attrezzatura, conoscenza e workflow.
- Aggiunti script per indice, ricerca e lint.
- Integrata come fonte originale la specifica “LLM Wiki”.
- Esclusi dati sanitari, finanziari e aziendali riservati.

## [2026-07-28] content | Aggiornamento biografia e storia personale
- Aggiornata la sezione "La Mia Storia" sul nuovo sito web (`index.html`) con il testo biografico originale di Davide (Imperia, Boccadasse 2016 con Franz, trasferimento a Padova 2017, collaborazioni SIGMA/Kase/Vanguard, viaggi outdoor in Australia e Nuova Zelanda).
- Aggiornata la scheda profilo `wiki/profile/davide-luongo.md` nella wiki.

## [2026-07-29] ingest / update | Integrazione Sito Dave (Sito_Dave) nel Second Brain
- Aggiornato `wiki/projects/website-rebuild.md` a stato `completed` con l'architettura completa del nuovo sito statico (Hero, partner ticker, workshop grid, mentorship 1-to-1, Behind the Shot, bio e form modale).
- Aggiornato `wiki/projects/nivolet-2026.md` con i dettagli della landing page `nivolet-2026.html` (€290, Rifugio Savoia, ultimi 2 posti).
- Aggiornato `wiki/projects/minorca-2027.md` con lo stato anteprima 2027 e l'integrazione della lista d'attesa.
- Aggiornato `wiki/areas/workshops-and-photo-tours.md` incorporando la Formazione & Mentorship One-to-One e l'offerta workshop.
- Aggiornato `wiki/gear/lenses.md` con la scheda dell'ottica SIGMA 20mm F1.4 DG DN Art.
- Rigenerato l'indice (`wiki/index.md`) ed eseguito il lint senza errori.

## [2026-07-29] docs / backup | Registro Permessi, Skill e Ripristino Ambiente Antigravity
- Creato `wiki/workflows/antigravity-setup-and-permissions.md` contenente il registro completo dei permessi concessi (disco `D:\`, comandi PowerShell/Git/Python), percorsi eseguibili, comandi backend e script per il ripristino istantaneo su nuova macchina.
- Aggiornato `PRIVATE_SETUP.md` con il collegamento rapido alla documentazione di ripristino.

## [2026-07-29] feature | Architettura Backend & Admin CMS (`server.py`, `admin.html`)
- Sviluppato il server backend REST API (`server.py`) su porta 3000 con gestione persistence del database dati `data/content.json`.
- Implementato il motore di upload ed elaborazione immagini con preservazione del profilo colore **sRGB** e generazione automatica dei formati **WebP** e **JPEG** per il web.
- Creata la dashboard di amministrazione **Admin CMS** su `/admin` per l'editing in tempo reale dei testi del sito (Hero, Biografia, Workshop, Gear, Blog) e il caricamento con drag-and-drop delle foto.
- Sincronizzati e pushati i commit su GitHub (`SitoDave` e `DavideSecondBrain`).

## [2026-07-29] feature | Creazione sezione Blog & Pubblicazioni (blog.html)
- Creata la pagina `blog.html` con la suddivisione tra **✍️ Scrivo per Me** (blog personale di Davide) e **📰 Scrivo per gli Altri** (raccolta link ad articoli scritte su portali/brand terzi come SIGMA Italia, Vanguard World, RCE Foto, Kase Filters).
- Inserito il primo articolo test originale *"Pianificare la Via Lattea in Quota: Guida al Tracciamento Stellare al Nivolet"*.
- Integrata la sezione vetrina di anteprima del blog sulla Home Page (`index.html`) e aggiunti i filtri dinamici in `main.js`.
- Sincronizzati e pushati i commit su GitHub (`SitoDave` e `DavideSecondBrain`).

## [2026-07-29] feature | Ristrutturazione sezione Workshop (Nazionali & Viaggi cronologici)
- Semplificata la suddivisione dei workshop sul sito web (`index.html`) nei filtri: **Tutti gli Eventi**, **🇮🇹 Workshop Nazionali** e **✈️ Viaggi Fotografici**.
- Disposti 6 eventi in ordine cronologico rigoroso a partire dalla data odierna (Agosto 2026 -> Giugno 2027: Nivolet 2026, Cinque Terre 2026, Val d'Orcia 2026, Lisbona 2027, Minorca 2027, Madeira 2027).
- Aggiornata la scheda dell'area `wiki/areas/workshops-and-photo-tours.md`.
- Sincronizzati e pushati entrambi i repository GitHub (`SitoDave` e `DavideSecondBrain`).

## [2026-07-29] feature | Creazione pagina Gear.html & Palette aziendale LAB(20,0,-20)
- Applicata la nuova palette colori aziendale LAB(20, 0, -20) (`#17324D` midnight slate) su tutto il sito web e sul design system (`style.css`).
- Creata la nuova pagina `gear.html` con vetrina dei prodotti (SIGMA 14mm f/1.4 Art, SIGMA 24-70mm f/2.8 Art, SIGMA 100-400mm OS, Move Shoot Move Nomad Star Tracker, Vanguard Alta Pro 3VL 264CT, Vanguard LBP-50S, Vanguard VEO Active 53KG e 46KG).
- Integrati badge Ambassador, badge Link Affiliato, micro-articoli dedicati, specifiche tecniche e box interattivo per la copia del codice sconto (`MSM5DAVE`).
- Generate ed inserite immagini ad alta qualità per tutti i prodotti in `assets/gear_*.png`.

## [2026-08-04] fix | Rifinitura Copywriting Box "Cosa Imparerai" (Friuli)
- **Workshop Friuli (`SitoDave/workshops_2026/friuli-2026.html`)**: Corretta la dicitura nel box di evidenziazione finale in *"imparare un metodo che potrai applicare in qualsiasi tua uscita fotografica futura"* (rimossa la ridondanza "metodico").
- Sincronizzati e pushati i commit su GitHub (`SitoDave` e `DavideSecondBrain`).
























## [2026-08-04] feature | Aggiornamento Immagini Scontornate Vanguard VEO BIB T18 e VEO BIB T25
- **Aggiornamento Asset**: Sostituite le immagini in `assets/gear_vanguard_veo_bib_t18.png` e `assets/gear_vanguard_veo_bib_t25.png` con le foto ad alta risoluzione fornite dall'utente, processate con sfondo trasparente ed allineamento perfetto.
























## [2026-08-17] decision | Consolidamento SitoDave e separazione Friuli Prod
- Auditata e consolidata la baseline tecnica del sito su FastAPI.
- Creato il tag di ripristino `backup/pre-consolidamento-2026-08-17`.
- Ripristinato il JavaScript della home e aggiunti smoke test, protezioni dati, SEO tecnico e controlli PayPal sandbox.
- Separati i 13 file della landing Friuli dalla cartella `Sito_Dave/prelancio` alla cartella sorella locale `L:\Friuli_Prod`.
- Gli altri progetti citati sul sito restano placeholder intenzionali fino alla loro integrazione.
- Aggiornate: `wiki/projects/website-rebuild.md`, `wiki/dashboards/now.md`.

## [2026-08-19] decision | Linee guida per una scrittura naturale
- Aggiornato `AGENTS.md` con regole permanenti contro i pattern tipici della scrittura AI.
- Privilegiate specificità, parole semplici, voce personale, ritmo naturale e formattazione determinata dal contenuto.

## [2026-08-19] maintenance | Audit di coerenza e consolidamento su main
- Allineati stato e dashboard del Second Brain al ramo principale unico.
- Archiviato lo stato operativo del Nivolet senza dedurne lo svolgimento; aggiunta la retrospettiva tra le questioni aperte.
- Uniformate le date di lavoro di Minorca e segnalata la durata ancora incoerente come dato da confermare.
- Aggiornato il riferimento verificato di `SitoDave`, chiarito lo stato della landing Friuli e rimossi recapiti duplicati dalla wiki pubblicabile.
- Riclassificata la guida Antigravity come riferimento storico, distinguendo i vecchi percorsi dai repository correnti su `L:`.
- Completate le sezioni operative mancanti nei progetti attivi e chiarita la separazione tra PayPal sandbox e pagamenti reali.

## [2026-08-19] feature | Landing Canfaito & Conero e Foreste Casentinesi
- Create le cartelle autonome `L:\Canfaito_Conero_Prod` e `L:\Foreste_Casentinesi_Prod`, con copie versionate in `Sito_Dave/standalone_pages/`.
- Collegati i due workshop al backend condiviso: 8 posti, caparra e saldo, PayPal Pay Later, cutoff, avvisi disponibilità e marker email distinti.
- Lasciati segnaposto nominati per tutte le fotografie ancora da fornire; le pagine non sono indicate come pubblicate.
- Aggiunta la scheda `wiki/projects/autumn-workshops-2026.md` e aggiornate area workshop, dashboard e progetto sito.

## [2026-08-19] release | Pubblicazione Workshop Dardagna 2026
- Pubblicata la landing su `https://www.davideluongo.it/Dardagna_2026/` dalla cartella `L:\Dardagna_Prod`.
- Aggiunti endpoint PHP locali per 8 posti, caparra €50, saldo €350, PayPal Live, email con marker `[DARDAGNA 2026]` e avvisi alle soglie 2/1.
- Registrato un webhook PayPal Live dedicato alla pagina Dardagna.
- Verificati pagina, video, tre fotografie, disponibilità, SDK PayPal, protezione 403 dei file privati e validazioni API; inviata una mail test reale.
- Non è stato eseguito alcun addebito reale durante la pubblicazione.

## [2026-08-24] maintenance | Stato collaborazioni e controllo Thunderbird
- Incrociato il CSV disponibile con i messaggi indicizzati nella Posta in arrivo di Thunderbird.
- Registrati gli stati di ALPAKA, PGYTECH, SmallRig, SIRUI, iOptron e Vanguard; mantenute come dichiarazioni dell'utente le collaborazioni attive non ricostruibili dal solo indice.
- Annotata la differenza tra le 12 righe dell'allegato recuperato e le 21 dichiarate nella conversazione precedente.
- Preparati un master di 27 brand e un CSV residuo con le 10 proposte complete ancora da inviare.

## [2026-08-24] maintenance | Storico completo collaborazioni e affiliazioni
- Aggiunti a Thunderbird `fangoman91@gmail.com` e `daveluongo.ph@gmail.com`, mantenendo invariato l'account Aruba.
- Esteso il controllo a 3.444 messaggi ricevuti indicizzati nei tre account; Posta inviata e Tutti i messaggi non sono ancora indicizzati integralmente.
- Ricostruite 45 relazioni tra collaborazioni, affiliazioni, offerte, invii e rifiuti.
- Corretti gli stati: ORICO ripartita; SIRUI e PGYTECH da riattivare; Kase e Vallerret storiche.
- Separati link pubblici, codici personali o monouso e campagne scadute; registrati sette ordini e €94,05 di cashback sul coupon RCE al 17 agosto 2026.

## [2026-08-24] maintenance | Verifica affiliazione Move Shoot Move
- Registrato come link corrente `https://www.moveshootmove.com/it/collections/move-shoot-move-rotator?aff=13`; mantenuto `?aff=448` come riferimento storico.
- Confermati dalle email il 10% di commissione e il 5% di sconto per chi acquista dal link.
- Nessun riepilogo di ordini, vendite o commissioni compare nelle email indicizzate; il totale deve essere letto dal pannello Affiliatly.
- Annotata la soglia comunicata dal brand il 2 luglio 2026: almeno 10 ordini in un anno per la valutazione ambassador.
- Chiarito che `aff=17` non compare nelle fonti: 17 è il numero di righe affiliate del master. Il link `aff=13` deriva dalla dichiarazione diretta di Davide, mentre `aff=448` è quello confermato via email dal brand.

## [2026-08-24] maintenance | Verifica affiliazione BrightinStar
- Confermata l'approvazione dell'account GoAffPro del 14 marzo 2024 e l'esistenza attuale del programma sul sito ufficiale.
- Registrata una vendita verificata: ordine `US2883`, valore `60,17 USD`, commissione `6,02 USD`; nessuna prova del pagamento nelle email.
- Aggiornata la struttura corrente: 5% generale, 10% sul 28mm F2.8 e indicazione pubblica “fino al 10%”.

## [2026-08-24] maintenance | Rendimenti affiliate e provvigioni Vanguard
- Ricostruiti i rendiconti Vanguard: due ordini nel 2023, €26,55 di commissioni; un ordine nel 2024, €12,98; nessun ordine con codice nel 2025.
- Separata la commissione monetaria dal credito prodotto raddoppiato: €39,53 maturati e €79,06 di credito utilizzato per VEO SELECT 39RBM.
- Inseriti nel master i link personali trovati nel foglio Google per Maven (`aff=171`), H&Y (`aff=18`) e BrightinStar, oltre al codice Vanguard `DAVIPRO2026`.
- Aggiunta la scheda Rendimenti affiliate con 11 ordini verificati: Vanguard 3, BrightinStar 1 e RCE 7. Totali documentati: €133,58 e 6,02 USD, senza sommare due volte il credito prodotto Vanguard.
- Verificati i programmi pubblici Kolari Vision e Cinomadist; le iscrizioni non sono state inviate perché richiedono conferma finale e dati di account/pagamento.

## [2026-08-24] maintenance | Copia master collaborazioni in archivio social
- Copiati `Master_Storico_Collaborazioni_Completo.xlsx` e `thunderbird_brand_collaborations_da_contattare.csv` in `L:\1_Social`.
- Verificata l'identità delle copie tramite hash SHA-256.

## [2026-08-24] maintenance | Copia outreach Islanda in archivio social
- Copiati in `L:\1_Social` i workbook e i CSV dell'outreach Islanda 2026: strutture ricettive, autonoleggi e rilancio puffin per agosto 2027.
- Conservati gli originali nella cartella di lavoro Codex e verificata l'identità delle cinque copie tramite hash SHA-256.

## [2026-08-26] maintenance | Aggiornamento tracking outreach Islanda
- Controllata in sola lettura la Webmail Aruba: nessuna email inviata o modificata.
- Registrata l'accettazione di Afternoon Cottages, con finestra indicata da Davide tra il 4 e il 7 dicembre.
- Registrata la richiesta di media kit ed esempi da Hotel Örk e il rifiuto definitivo di Blue Hotel & Cabins.
- Chiuso Hotel Skógafoss dopo 7 giorni lavorativi senza risposta; riepilogo corrente: 1 `OK`, 15 `APERTO`, 4 `CHIUSO`, 5 `NON INVIATA`.
- Aggiornato e sincronizzato `L:\1_Social\Outreach_Islanda_2026.xlsx`; creata la scheda `wiki/projects/outreach-islanda-2026.md`.

## [2026-08-24] maintenance | Consegna CSV collaborazioni e verifica form WANDRD
- Consegnata una copia verificata del CSV residuo con 10 brand ancora da contattare; hash SHA-256 `462E4CD875AD2FE4E829DDB522F869F94F34F21E69A10CA9D4253005029EEAFC`.
- Confermato che WANDRD usa il form Creator Community collegato dalla pagina ufficiale Affiliates & Collaborators e riesamina le candidature ogni trimestre.
- Preparata una risposta personalizzata sul profilo outdoor e landscape di Davide, sulle attività da Sigma Ambassador e sull'uso reale dell'attrezzatura durante workshop e photo tour; nessun form inviato.
- Corretta la guida Mail Merge: la variabile destinatario del CSV è `{{Email}}`, senza spazi tra le parentesi e rispettando la E maiuscola dell'intestazione; il messaggio va generato dal comando Mail Merge, non dal normale pulsante Invia.

## [2026-08-24] maintenance | Aggiornamento master dopo il batch Mail Merge
- Analizzate le nuove email indicizzate di `info@davideluongo.it`: WANDRD richiede il form Collaborators, GOMATIC ha preso in carico la proposta, Tenba ha inviato una ricevuta automatica e Boundary Supply ha restituito un errore permanente 550 5.1.1.
- Aggiunte nove righe al master e tre stati distinti: `INVIO_DA_VERIFICARE`, `INVIO_FALLITO` e `RISPOSTA_AUTOMATICA`; i conteggi restano calcolati con formule.
- Aggiornata la copertura Thunderbird a 896 messaggi Aruba, 12.429 su `fangoman91@gmail.com` e 3.151 su `daveluongo.ph@gmail.com`.
- Sostituito `L:\1_Social\Master_Storico_Collaborazioni_Completo.xlsx` con la versione verificata; SHA-256 `A59AEC3E784A0290DA9DAD5D3594297473F434515B2026ADF9ACB3454C7AA6B8`.

## [2026-08-24] maintenance | Report completo Not Just Analytics
- Scaricato e verificato il PDF di 43 pagine per `@davepics_91`, relativo al periodo 24 luglio–24 agosto 2026.
- Aggiornata la baseline Instagram con 5.477 follower, 105.346 visualizzazioni, reach 28.310, 95 nuovi follower e unfollow rate riportato del 70,53%.
- La definizione dell'unfollow rate resta da verificare prima di usarlo come indicatore decisionale.

## [2026-08-24] maintenance | Aggiornamento e consegna media kit Canva
- Aggiornato il progetto Canva del media kit mantenendo il design esistente e usando il report Not Just Analytics del periodo 24 luglio–24 agosto 2026.
- Inseriti 5.477 follower, 67% di follower in Italia, reach totale arrotondata a 28K, 113 like medi ed engagement rate arrotondato al 2,3%.
- Riscritto il testo introduttivo in inglese, chiarite le etichette delle metriche e corretto il titolo `EDUCATIONAL REELS & POSTS`.
- Consegnato `Media_Kit_Davide_Luongo_2026.pdf` in `L:\1_Social`; copia verificata con SHA-256 `6D4876E5E2E296C371FF02C7365A5674BCBFA7BEAA681A5196BF21E5BC45A52A`.

## [2026-08-25] analysis | Lista di revisione unfollow Instagram
- Confrontati gli export Instagram del 25 agosto 2026: 2.748 following, 908 follower e 147 rapporti reciproci.
- Preparato un Excel con 2.601 account non-follow-back, link diretti, data del follow, stato modificabile e priorità di revisione.
- La priorità non determina l'unfollow: 419 profili con possibili segnali foto, travel, brand o relazioni recenti sono indicati per una verifica più cauta.
- Controllati anche profili bloccati, richieste in sospeso, richieste recenti, profili rimossi di recente e suggerimenti rimossi; nessun account bloccato era presente tra i candidati.

## [2026-08-26] analysis | Riferimenti hospitality per media kit
- Verificato il reel `DTTC2x6iCTv`, pubblicato da `@hotelkeflavik`: la caption accredita direttamente Davide Luongo come autore video.
- Verificato il reel `DNyEEpsWmie`, pubblicato da `@davepics_91`: presenta Hotel Monopol a Tenerife con testo in italiano, inglese e spagnolo.
- Per una versione hospitality del media kit, usare i due reel come lavori precedenti verificati e non come prova di performance: like e commenti pubblici non sostituiscono reach, visualizzazioni e insight completi.
- Mantenere separato il media kit fotografico generale e creare una copia dedicata a hotel e strutture ricettive.

## [2026-08-26] maintenance | Media kit hospitality Canva
- Creata e salvata una copia separata del media kit Canva, titolo `Davide Luongo - Hospitality Media Kit 2026`, design ID `DAHTXYBJzj0`.
- Conservato intatto il media kit fotografico originale `DAGe4uhSwEE`.
- Adattati presentazione e servizi a hotel e travel brand: fotografia della struttura, reel verticali, esperienza e destinazione, pacchetti foto e video.
- Inseriti Hotel Keflavik e Hotel Monopol come lavori precedenti, con collegamenti ai reel Instagram verificati.
- Le immagini restano provvisoriamente quelle del progetto originale finché non sono disponibili gli scatti hospitality ad alta risoluzione.

## [2026-08-26] analysis | Concept dati e video per media kit hospitality
- Riesaminata la versione Canva hospitality `DAHTXYBJzj0`: testi e servizi sono coerenti, ma le immagini di astrofotografia mantengono ambiguo il posizionamento.
- Davide non dispone di fotografie hospitality originali; sono disponibili soltanto i due lavori video per Hotel Keflavik e Hotel Monopol.
- Proposto un concept basato su dati NJL verificati, grafici semplici, copertine o fotogrammi dei reel e collegamenti diretti ai due lavori.
- Evitare grafici decorativi o confronti tra grandezze non omogenee; distinguere metriche del profilo dai risultati specifici dei lavori hotel, per i quali non sono disponibili insight completi.
- Nessuna modifica applicata al progetto Canva in questa fase: la revisione resta una proposta da approvare.

## [2026-08-26] maintenance | Concept video-first del media kit hospitality
- Salvato su Canva il redesign definitivo del progetto `DAHTXYBJzj0`, mantenendo separato il media kit fotografico originale `DAGe4uhSwEE`.
- Sostituite le immagini di astrofotografia con quattro pannelli basati sul report NJL 24 luglio–24 agosto 2026: visibilità del profilo, pubblico, rendimento dei post e storie.
- Inserite le copertine e le schede dei reel Hotel Keflavik e Hotel Monopol; i nomi restano collegati ai rispettivi reel.
- Posizionamento aggiornato a `Travel & Hospitality Videomaker`; servizi riscritti intorno a video per hotel, reel, esperienza e destinazione, consegne per la struttura.
- I dati NJL sono presentati come metriche generali del profilo. Nessuna performance è attribuita ai singoli hotel senza insight completi.

## [2026-08-26] outreach | Risposta media kit per Hotel Örk
- Preparata la risposta in inglese alla richiesta ricevuta da Hotel Örk, con media kit hospitality da allegare manualmente.
- Inseriti i link ai reel realizzati per Hotel Keflavik e Hotel Monopol.
- Chiarito che concept, tono e montaggio di ciascun video sono stati concordati interamente con la relativa struttura; la differenza di mood mostra quindi un adattamento al carattere e agli obiettivi dell'hotel.
- Ripreso l'interesse espresso dalla struttura per il taglio winter wellness e per il racconto dell'hotel insieme ai dintorni.
- Nessun messaggio inviato.

## [2026-08-26] maintenance | Riconciliazione completa tracking strutture Islanda
- Confrontato il workbook allegato da Davide con il file madre e conservate le regole colore per `OK`, `APERTO`, `CHIUSO` e `NON INVIATA`.
- La Webmail ha confermato quattro invii assenti dal tracking: Hotel Skógá il 18 agosto; Hotel Vík í Mýrdal, Black Beach Suites e Hotel Dyrhólaey il 17 agosto.
- Registrato l'invio del media kit hospitality e di due reel a Hotel Örk il 26 agosto alle 10:23; la trattativa resta aperta.
- Il riepilogo corretto è 24 email inviate, 5 risposte, 1 `OK`, 16 `APERTO`, 7 `CHIUSO` e 1 `NON INVIATA`.
- Buubble è l'unico contatto pendente e usa esclusivamente il form ufficiale; la bozza è stata inserita nella nuova scheda `Da inviare` del workbook madre.
- Sincronizzato `L:\1_Social\Outreach_Islanda_2026.xlsx` dopo verifica di formule, colori, layout e hash SHA-256.

## [2026-08-26] maintenance | Aggiornamento master collaborazioni da Thunderbird
- Controllati i nuovi messaggi indicizzati nei tre account Thunderbird, con priorità a `info@davideluongo.it`.
- Aggiornati Shimoda e Peak Design da invio da verificare a risposta ricevuta o follow-up; aggiunti GRAYL, Afternoon Cottages e Hotel Örk senza duplicati.
- Le newsletter SIRUI e la risposta automatica Sigma non hanno cambiato lo stato delle collaborazioni.
- Il master contiene ora 57 realtà. I conteggi restano calcolati con formule e la copertura Thunderbird è aggiornata al 26 agosto 2026.

## [2026-08-26] maintenance | Raccolta JPG Islanda per il sito
- Scansionate le unità collegate `C:`, `D:`, `G:`, `I:`, `J:`, `K:`, `L:` e `Y:` cercando file `.jpg` e `.jpeg` riconducibili all'Islanda tramite cartelle, nomi e località.
- Copiati 588 file in `L:\1\_Social\SITO DATA\Islanda`, per 11,01 GB: 270 da `I:`, 315 da `K:`, 2 da `L:` e 1 da `C:`.
- Saltati 3 duplicati identici verificati con hash SHA-256. Escluse le miniature delle videocamere, le copie di backup WordPress e le riduzioni automatiche con dimensioni nel nome.
- Gli originali non sono stati spostati né cancellati. Il manifesto completo delle provenienze è `L:\1\_Social\SITO DATA\Islanda\_manifest_copia_islanda.csv`; tutti i 588 percorsi di destinazione risultano presenti.

## [2026-08-27] maintenance | Raccolte JPG Madeira e Tenerife per il sito
- Scansionate le unità disponibili `C:`, `D:`, `G:`, `I:`, `J:`, `K:` e `L:` cercando file `.jpg` e `.jpeg` tramite destinazione e località riconoscibili. L'unità `Y:` non era collegata durante questa scansione.
- Copiati 87 file di Tenerife in `L:\1\_Social\SITO DATA\Tenerife`, per 0,965 GB: 82 da `I:`, 3 da `J:`, 1 da `C:` e 1 da `L:`. Saltati 12 duplicati identici tramite hash SHA-256.
- Per Madeira è stato trovato un solo JPG certo, `Madeira-26.jpg`, copiato da `L:` in `L:\1\_Social\SITO DATA\Madeira`. Le altre occorrenze erano riduzioni automatiche o backup WordPress dello stesso file e sono state escluse.
- Gli originali non sono stati spostati né cancellati. I manifesti sono `_manifest_copia_tenerife.csv` e `_manifest_copia_madeira.csv` nelle rispettive cartelle; tutti gli 88 percorsi registrati risultano presenti.

## [2026-08-27] maintenance | Integrazione raccolte fotografiche dal disco Elements
- Scansionato il nuovo disco `M:` (`Elements`) per Islanda, Tenerife e Madeira, limitando la selezione ai file `.jpg` e `.jpeg` riconducibili alle destinazioni tramite cartelle, nomi e località.
- Madeira: aggiunti 307 file da `M:\0326_Madeira` e `M:\Backup`. La raccolta contiene ora 308 JPG per 3,145 GB.
- Tenerife: aggiunto 1 file da `M:\Backup`. La raccolta contiene ora 88 JPG per 0,966 GB.
- Islanda: i 2 candidati trovati su `M:` erano duplicati identici di file già raccolti e non sono stati ricopiati. Il totale resta 588 JPG per 11,006 GB.
- Nessun errore e nessun originale spostato o cancellato. I manifesti delle tre cartelle sono stati aggiornati; tutti i 984 percorsi registrati risultano presenti.

## [2026-08-27] outreach | Media kit INWILD / J Sport
- Analizzato il media kit Canva originale `DAGe4uhSwEE` senza modificarlo: due pagine A4, fotografia dominante, serif bianco e blu scuro.
- Preparato un PDF separato di 11 pagine per la proposta INWILD / J Sport. Il concept è un kit outdoor compatto e modulare, compatibile con il bagaglio a mano e usato nei progetti 2026-2027.
- Inseriti Islanda dicembre 2026 da confermare, Lapponia gennaio 2027, Thailandia 2027, Minorca maggio 2027, Azzorre luglio 2027 e Islanda ottobre 2027.
- La raccolta pubblica Instagram `Vanguard Pro` è stata verificata, ma le storie non erano accessibili senza login. Il case study usa quindi soltanto fatti già documentati: attrezzatura Vanguard sul campo e possibilità di prova durante i workshop.
- Il PDF è pronto per la revisione. Nessuna email è stata inviata a J Sport.

## [2026-08-27] maintenance | Progetto Canva INWILD / J Sport
- Il flusso automatico di generazione Canva è rimasto fermo alla fase di scelta del riferimento, anche dopo il riavvio segnalato da Davide.
- Creata una copia separata del media kit hospitality `DAHTXYBJzj0` e trasformata direttamente nel progetto `Davide Luongo × INWILD / J Sport - One kit. Multiple environments.`, design ID `DAHTejEGIjs`.
- Conservati griglia, palette, font e proporzioni del riferimento. La prima pagina raccoglie profilo, metriche e concept carry-on; la seconda riunisce kit, calendario, workshop e prova sul campo Vanguard.
- Inserite tre fotografie recuperate dai due post Instagram indicati da Davide: zaino e treppiede Vanguard sul ghiaccio, Davide con lo zaino davanti alla cascata e paesaggio di Madeira.
- La cartella Google Drive fornita non era accessibile con l'account `daveluongo.ph@gmail.com`; non è stata inviata una richiesta di accesso.
- Le modifiche sono state approvate da Davide e salvate su Canva. Nessuna email è stata inviata a J Sport.

## [2026-08-27] maintenance | Controllo raccolte fotografiche sul disco Data
- Scansionato il disco `M:` (`Data`, seriale `CE8BEF62`) per file `.jpg` e `.jpeg` riconducibili a Islanda, Tenerife e Madeira.
- Islanda e Madeira non hanno prodotto candidati. Per Tenerife sono stati trovati 4 file, tutti identici a immagini già presenti e quindi non ricopiati.
- I totali restano 588 JPG Islanda, 88 JPG Tenerife e 308 JPG Madeira. Tutti i 984 percorsi registrati nei manifesti risultano presenti.
- Nessun errore e nessun originale spostato o cancellato.

## [2026-08-27] maintenance | Integrazione Islanda dal secondo disco Data
- Scansionato il disco `M:` (`Data`, seriale `0609FCF1`) per Islanda, Tenerife e Madeira, limitando la selezione ai file `.jpg` e `.jpeg`.
- Islanda: trovati 364 candidati, aggiunti 53 file nuovi e saltati 311 duplicati identici. I nuovi file provengono da cartelle `Islanda_2025` e `Islanda_2025_2`, soprattutto dalle esportazioni A7RIII, BF e FPL.
- Tenerife e Madeira non hanno prodotto candidati. I totali sono ora 641 JPG Islanda, 88 JPG Tenerife e 308 JPG Madeira.
- Nessun errore e nessun originale spostato o cancellato. Tutti i 1.037 percorsi registrati nei manifesti risultano presenti.

## [2026-08-27] maintenance | Controllo raccolte sul terzo disco Data
- Scansionato il disco `M:` (`Data`, seriale `8286ECD3`) per file `.jpg` e `.jpeg` riconducibili a Islanda, Tenerife e Madeira.
- Nessuna delle tre destinazioni ha prodotto candidati. I totali restano 641 JPG Islanda, 88 JPG Tenerife e 308 JPG Madeira.
- Nessun errore e nessun originale spostato o cancellato. Tutti i 1.037 percorsi registrati nei manifesti risultano presenti.

## [2026-08-27] maintenance | Controllo raccolte sul quarto disco Data
- Scansionato il disco `M:` (`Data`, seriale `FA24CA0F`) per file `.jpg` e `.jpeg` riconducibili a Islanda, Tenerife e Madeira.
- Il disco era quasi vuoto e nessuna delle tre destinazioni ha prodotto candidati. I totali restano 641 JPG Islanda, 88 JPG Tenerife e 308 JPG Madeira.
- Nessun errore e nessun originale spostato o cancellato. Tutti i 1.037 percorsi registrati nei manifesti risultano presenti.

## [2026-08-27] maintenance | Integrazione Madeira dal disco SanDisk
- Scansionato il disco `M:` (`SanDisk`, seriale `BACE7454`) per Islanda, Tenerife e Madeira, limitando la selezione ai file `.jpg` e `.jpeg`.
- Madeira: trovati 74 candidati nella cartella `M:\Madeira_2025`, aggiunti 73 file nuovi e saltato 1 duplicato identico. Le fonti comprendono esportazioni, versioni web, GoPro e Sony.
- Islanda e Tenerife non hanno prodotto candidati. I totali sono ora 641 JPG Islanda, 88 JPG Tenerife e 381 JPG Madeira.
- Nessun errore e nessun originale spostato o cancellato. Tutti i 1.110 percorsi registrati nei manifesti risultano presenti.

## [2026-08-27] maintenance | Integrazione Tenerife dal disco senza etichetta
- Scansionato il disco `M:` senza etichetta, seriale `16BABE6A`, per Islanda, Tenerife e Madeira, limitando la selezione ai file `.jpg` e `.jpeg`.
- Tenerife: aggiunti 26 file dalla cartella `M:\24072027_Teide\Foto`, provenienti dalle sottocartelle A6700 e A7RIIIA. La raccolta contiene ora 114 JPG per 1,500 GB.
- Islanda e Madeira non hanno prodotto candidati. I totali restano 641 JPG Islanda e 381 JPG Madeira.
- Nessun errore e nessun originale spostato o cancellato. Tutti i 1.136 percorsi registrati nei manifesti risultano presenti.

## [2026-08-27] maintenance | Integrazione Tenerife 2026 dal secondo disco senza etichetta
- Scansionato il disco `M:` senza etichetta, seriale `0E088000`, per Islanda, Tenerife e Madeira, limitando la selezione ai file `.jpg` e `.jpeg`.
- Tenerife: aggiunti 20 file dalla cartella `M:\Tenerife_2026`, provenienti dalle esportazioni, da Osmo Nano, Sony A7RIII e dalla sottocartella `Sky`. La raccolta contiene ora 134 JPG per 1,879 GB.
- Islanda e Madeira non hanno prodotto candidati. I totali restano 641 JPG Islanda e 381 JPG Madeira.
- Nessun errore e nessun originale spostato o cancellato. Tutti i 1.156 percorsi registrati nei manifesti risultano presenti.

## [2026-08-27] maintenance | Recupero JPEG 1x da Thunderbird
- Controllata la Posta in arrivo locale Thunderbird dell'account `daveluongo.ph@gmail.com`, associata alla cartella IMAP `imap.gmail-1.com`.
- Individuati 47 messaggi provenienti da domini `1x.com` con 38 allegati JPEG complessivi. Sette file erano già presenti nell'archivio; aggiunti 31 JPEG nuovi tra immagini `published` e `accepted`.
- La cartella `L:\1_Social\1x` contiene ora 38 JPEG per 11,68 MB. Tutti hanno intestazione JPEG valida e hash SHA-256 coerente con `L:\1_Social\awards_download_manifest_2026-08-25.csv`.
- Thunderbird e i messaggi originali non sono stati modificati. Il plugin Gmail non è stato installato perché Davide ha chiesto di usare Thunderbird.

## [2026-08-27] maintenance | Selezione gallerie Islanda, Tenerife e Madeira
- Create le cartelle `selected` sotto `L:\1_Social\SITO DATA\Islanda`, `Tenerife` e `Madeira`. Il percorso corretto delle raccolte è `L:\1_Social\SITO DATA`, non la precedente variante `L:\1\_Social\SITO DATA` rimasta nei vecchi manifesti.
- Copiati 29 JPEG con fregio 1x, classificati visivamente per destinazione: 10 Islanda, 14 Tenerife e 5 Madeira. Il certificato generale 1x e i fregi relativi ad altri soggetti sono rimasti fuori.
- Selezionate inoltre 10 fotografie per ogni destinazione, escludendo i file `awarded`, `published` e `accepted`. La scelta ha considerato qualità tecnica, luce, composizione, varietà dei soggetti e duplicati visivi.
- Il manifesto `L:\1_Social\SITO DATA\_selected_all_collections_manifest.csv` contiene 59 copie con sorgente, destinazione e SHA-256; tutti gli hash risultano validi. Gli originali non sono stati spostati o cancellati.
- Tre file nella raccolta Tenerife (`A7R00156-Edit-2.jpg`, `A7R00420-Edit.jpg`, `A7R00463-Edit.jpg`) non sono leggibili come JPEG e non sono entrati nella selezione; non sono stati modificati.

## [2026-08-28] maintenance / website | Bonifica verificata di Sito_Dave_Opt

- Ricontrollata la copia `L:\Sito_Dave_Opt` senza modificare `L:\Sito_Dave`.
- Ripristinato il claim “Impara a leggere la luce anche dove sembra non esserci”, riordinata la homepage e aggiunto il menu mobile.
- Corretti canonical, hreflang, landmark, sitemap e alcune affermazioni tecniche assolute degli articoli SIGMA.
- I 29 test backend passano. La versione inglese resta incompleta ed è temporaneamente esclusa dall'indicizzazione.
- Commit locali della copia ottimizzata: `56f47e0`, `55524bf` ed `e45be53`; gli ultimi due correggono asset, poster e dati dinamici nelle pagine inglesi.

## [2026-08-28] maintenance / website | Pacchetto manuale per la traduzione inglese

- Davide ha autorizzato l’invio dei soli testi pubblici delle pagine `/en/` a Google Translate; esclusi codice, URL, email, script, dati strutturati e contenuti privati.
- L’accesso automatico è stato fermato dal limite del servizio prima di modificare le pagine.
- Preparato un file manuale con 720 testi unici divisi in 20 blocchi, ognuno collegato a un identificatore stabile per il reinserimento controllato.
- Le pagine inglesi restano in `noindex, follow` fino al reinserimento, alla revisione editoriale e ai controlli finali.

## [2026-08-28] maintenance / website | Conversione DOCX del pacchetto di traduzione

- Convertito il pacchetto manuale in `L:\TESTI_SITO_DA_TRADURRE.docx` senza modificare i testi.
- Verificati 720 identificatori unici e 20 blocchi; istruzioni e ordine risultano preservati.
- Il rendering visivo automatico non è stato eseguito perché LibreOffice non è disponibile nell’ambiente; completata la verifica strutturale del documento.

## [2026-08-28] maintenance / website | Integrazione completa della versione inglese

- Reinseriti nella copia `L:\Sito_Dave_Opt` tutti i 720 segmenti tradotti restituiti da Davide. L'identificatore `T0640`, assente nel DOCX ma con testo presente nella posizione corretta, è stato recuperato senza spostare gli altri abbinamenti.
- Rivisti metadati, dati strutturati, testi generati dagli script, etichette accessibili e microcopy. Le 15 pagine inglesi pubbliche sono ora indicizzabili; la pagina di ringraziamento resta in `noindex,nofollow`.
- La sitemap contiene 30 URL pubblici accoppiati IT/EN con alternate e `x-default`. Corretti anche i percorsi CSS, JavaScript e poster delle quattro pagine workshop inglesi, mantenendo tutti i placeholder delle immagini.
- Verificati toggle lingua, menu mobile, overflow, immagini, landmark e stringhe residue su homepage, blog, One-to-One e quattro workshop. I 29 test backend e i controlli sintattici JavaScript passano.
- Salvato il risultato nel commit locale `beb3999` di `L:\Sito_Dave_Opt`. `L:\Sito_Dave` è rimasto intatto.

## [2026-08-28] audit / website | Verifica PayPal, CookieYes e sicurezza

- Confrontate in sola lettura le quattro cartelle `*_Prod` con le copie presenti in `L:\Sito_Dave_Opt`: JavaScript applicativo e file PHP PayPal risultano identici per hash nelle landing autonome.
- Le pagine collegate dalla homepage sotto `workshops_2026/` non conservano però l'isolamento delle landing: Dardagna e Friuli usano la stessa cartella `workshops_2026/api`, configurata con `WORKSHOP_ID='friuli-2026'`. Il checkout Dardagna verrebbe quindi rifiutato come workshop non valido. Le cartelle autonome `Dardagna_2026` e `Friuli_2026` restano la fonte funzionante.
- CookieYes è attivo sul WordPress pubblico e la Website Key usata dalle landing è raggiungibile. Nella copia ottimizzata lo script è incluso nelle pagine workshop, comprese quelle inglesi, ma non nelle pagine generali del sito.
- La copia del vecchio WordPress contiene Better WP Security e regole `.htaccess` per file di sistema, directory listing, upload PHP e cartelle Git. Queste regole non sono presenti in una `.htaccess` di radice di `L:\Sito_Dave_Opt`; il backend FastAPI ha propri header e restrizioni, mentre `private/.htaccess` protegge i dati runtime.
- Sul sito pubblico HTTPS è forzato e i file sensibili provati risultano negati o non trovati. Mancano però sulle risposte HTML principali CSP, HSTS, X-Content-Type-Options, X-Frame-Options e Referrer-Policy.

## [2026-08-28] security / website | Hardening della copia ottimizzata

- Rafforzata `L:\Sito_Dave_Opt` senza pubblicare modifiche e senza toccare i file PayPal.
- Aggiunta una `.htaccess` di radice per Aruba/Apache: HTTPS, directory listing disattivato, file e cartelle sensibili negati, JSON privati esclusi e PHP eseguibile soltanto nelle API previste.
- Applicati CSP, HSTS, anti-framing, anti-sniffing, referrer policy, permissions policy e protezioni per popup e contenuti cross-domain, mantenendo le eccezioni necessarie a PayPal, CookieYes e Google Fonts.
- La stessa policy è stata applicata al middleware FastAPI. CookieYes ora copre tutte le 40 pagine HTML pubbliche controllate, senza essere caricato nell'amministrazione.
- Passano compilazione Python, sintassi JavaScript, audit SEO strutturale e controllo delle modifiche. La suite pytest non è stata ripetuta perché le dipendenze temporanee non sono risultate visibili al test runner; l'ultima baseline resta 29 test superati.
- Commit locale del sito: `6a05028`. Prima del go-live resta obbligatorio un collaudo staging Aruba di `.htaccess`, header, consenso CookieYes, PayPal, form e rollback.

## [2026-08-28] ux / website | Card cliccabili e apertura in nuova scheda

- In `L:\Sito_Dave_Opt` soltanto i link verso workshop e singoli articoli aprono una nuova scheda con protezione `noopener noreferrer`.
- Nel blog italiano e inglese l'intera card articolo è cliccabile, non soltanto la piccola etichetta finale. La card è raggiungibile da tastiera, risponde a Invio e barra spaziatrice e mostra un focus visibile.
- Le card laterali del carosello conservano il comportamento di rotazione; l'apertura avviene soltanto dalla card attiva. I link interni alla card continuano a funzionare senza doppia apertura.
- I viaggi 2027 ancora privi di landing mantengono il modulo informazioni: non viene aperta una scheda vuota o inventata.
- Verifica browser superata su 18 card italiane e 18 inglesi. Commit locale del sito: `547c3c2`.
- Corretto il perimetro dopo la precisazione di Davide: Blog, One-to-One, gallerie, Gear e Travel & Hospitality restano nella scheda corrente. Commit locale correttivo: `9c5bdb9`.

## [2026-08-28] ux / website | Footer uniforme sulle pagine pubbliche

- Replicato il footer della homepage su 32 pagine pubbliche di `L:\Sito_Dave_Opt`, nelle versioni italiana e inglese.
- Aggiunto un foglio stile condiviso per mantenere la stessa struttura anche su articoli, pagine servizio e workshop, compresi i breakpoint responsive.
- Usati percorsi dalla radice per evitare collegamenti errati nelle pagine annidate; conservati contatti, partner e collegamenti esterni sicuri.
- Escluse amministrazione e copie tecniche duplicate. Prenotazione, moduli e riferimenti PayPal dei workshop sono rimasti presenti; nessun file API o PayPal è stato modificato.
- Verifica strutturale superata: 32 footer, uno per pagina, e 32 riferimenti al foglio stile condiviso. Commit locale del sito: `1352790`.

## [2026-08-28] ux / website | Gear nel menu superiore

- Aggiunta la voce Gear alla navigazione principale delle 22 pagine che condividono il menu superiore, in italiano e inglese.
- La voce compare anche nel menu mobile perché usa la stessa lista di navigazione.
- Controllati tutti i percorsi relativi: ogni collegamento porta alla pagina Gear nella lingua corretta.
- Commit locale del sito: `35370f5`.

## [2026-08-28] partnership / website | Gruppo TFS nel footer

- Aggiunto Gruppo TFS, nome breve di Toscana Foto Service, ai partner tecnologici dei 32 footer pubblici italiani e inglesi.
- Il link porta a `https://www.universofotofirenze.it/` e si apre in una nuova scheda con `noopener noreferrer`.
- Verificata una sola occorrenza del nuovo partner in ogni footer. Commit locale del sito: `ecb8740`.

## [2026-08-28] backend / cms | Ripristino admin, OTP WhatsApp e asset

- Il backend di `L:\Sito_Dave_Opt` non partiva perché mancava l'ambiente Python. Creato l'ambiente locale isolato e verificate API e admin: `/api/health` e `/admin/` rispondono HTTP 200.
- Predisposto l'OTP con Meta WhatsApp Cloud API, template approvato, consegna fail-closed in produzione, cooldown, scadenza, limite tentativi e codici di recupero. Credenziali e numero restano da configurare in `.env` e non sono versionati.
- Confermato l'export XLSX partecipanti anticipato e indipendente dal cutoff; il pannello Esperienze ora usa le API unificate e mostra nei campi i dati esistenti di workshop e viaggi.
- Reintegrata nel pannello la creazione in bozza di pagine e articoli. Workshop e viaggi si creano dalla sezione Esperienze.
- Deduplicate tramite SHA-256 20 copie degli asset workshop, senza eliminare i file canonici né i placeholder: recuperati 27.267.854 byte.
- Test: 31 superati; smoke test FastAPI e riferimenti asset workshop superati. Commit locale sito: `66b12e5`.
- Limite architetturale: il normale WordPress/Apache Aruba non esegue FastAPI. Per rendere operativo il backend online serve un processo Python su VPS/Cloud, un servizio API separato oppure una riscrittura WordPress/PHP.

## [2026-08-28] backend / cms | Bonifica del pannello amministrativo

- Individuati due pannelli distinti: `admin.html` era una vecchia interfaccia dimostrativa, mentre `/admin/` è il pannello collegato alle API FastAPI.
- Rimossi il pannello dimostrativo e il relativo JavaScript. Il vecchio indirizzo ora porta all'unica schermata di accesso reale.
- Eliminato il toggle ITA/ENG dall'amministrazione e protetto anche l'accesso diretto alla dashboard: senza sessione il server risponde 401.
- Collegata la modifica delle pagine a un editor reale con caricamento, blocco, salvataggio e rilascio tramite API.
- Sistemati i comandi superiori affinché vadano a capo sui display stretti. Verificati 32 pulsanti identificati, tutti associati a un'azione.
- Rimosso un frammento JavaScript duplicato che bloccava il caricamento. Sintassi valida, 31 test superati e reindirizzamento verificato nel browser. Commit locale sito: `9361629`.

## [2026-08-28] backend / auth | Prima registrazione e recupero password

- Corretto il blocco operativo emerso dopo la bonifica: il database non conteneva ancora un amministratore, quindi non esistevano credenziali utilizzabili.
- `/admin/` rileva ora il primo avvio e permette a Davide di scegliere username, email e password. La registrazione si chiude definitivamente dopo il primo account.
- In locale la procedura è ammessa soltanto dalla macchina stessa; in produzione richiede una chiave di attivazione separata e non versionata.
- Aggiunto il recupero password tramite OTP WhatsApp o codice di recupero, con revoca delle vecchie sessioni e nuova serie di otto codici monouso.
- La password resta memorizzata solo come hash Argon2id. Verificati nel browser il modulo iniziale e con 33 test il blocco della seconda registrazione e la sostituzione della vecchia password. Commit locale sito: `b2e0fd9`.

## [2026-09-01] maintenance / website | Rimozione admin legacy ridondante

- Verificato il percorso richiesto: la copia attiva è `L:\Sito_Dave_Opt`; `L:\Sito\_Dave\_Opt` non esiste.
- Eliminato il file fisico `admin.html`, ormai privo di funzione propria. Il vecchio URL `/admin.html` continua a portare a `/admin/` tramite il backend FastAPI.
- Adeguato anche il server di migrazione affinché reindirizzi senza dipendere dal file eliminato; aggiornato l'inventario da 35 a 34 pagine HTML.
- Non rimossi `admin/admin.js`, che alimenta il pannello reale, né `server.py`, conservato come riferimento di migrazione. Suite completa: 33 test superati. Commit locale sito: `0cc0b2c`.

## [2026-09-01] archive / photography | Ricerca fotografie per obiettivo

- Cercati sui dischi `I:` (seriale `4C5E-1425`) e `K:` (seriale `06C5-8308`) i RAW attribuibili ai Sigma 24-70, 28-105 e 28-45 tramite il campo EXIF `LensModel`.
- Esaminati 67.287 RAW nei percorsi recenti o pertinenti. Per evitare associazioni errate dovute alla numerazione ripetuta delle fotocamere, un JPEG è stato accettato soltanto quando si trovava nella stessa cartella del RAW e ne condivideva il nome base.
- Copiati in `L:\1_Social\SITO DATA\Obiettivi\24-70` 21 JPEG verificati. Per 28-105 e 28-45 non sono stati trovati JPEG esportati associabili con lo stesso livello di certezza; il manifest conserva rispettivamente 762 e 2.137 RAW candidati senza JPEG.
- Ogni copia è stata confrontata con il sorgente tramite SHA-256: 21 sorgenti distinti, 21 destinazioni distinte, nessuna differenza e nessun originale modificato.
- Una prima associazione basata su un perimetro di cartella troppo ampio è stata scartata. I relativi 844 file e i due file di servizio sono stati spostati, senza cancellarli, in `L:\1_Social\SITO DATA\Obiettivi\_DaVerificare_associazione_precedente\2026-09-01`.
- Manifest finale: `L:\1_Social\SITO DATA\Obiettivi\_manifest_foto_per_obiettivo.csv`. Checkpoint completo: `L:\1_Social\SITO DATA\Obiettivi\_checkpoint_scansione_obiettivi.json`.

## [2026-09-02] media / website | Sample degli articoli Sigma

- Inserite le nove fotografie della selezione corrente di Davide nei tre articoli Sigma 24-70, 28-105 e 28-45, sia in italiano sia in inglese, nella sola copia locale ottimizzata del sito.
- Tre fotografie per articolo, senza didascalie visibili. Conservate le immagini dei prodotti e i testi degli articoli; rimossi i sample precedenti e le didascalie placeholder dalle sei pagine.
- Create versioni WebP da 800 e 1.600 pixel di larghezza con selezione responsive, dimensioni esplicite e caricamento differito. Originali fotografici intatti, nessun caricamento sul sito pubblico.
- Descrizioni alternative IT/EN basate sul contenuto visibile, senza dichiarare focali, diaframmi o localita non verificati. Gallery a una colonna su schermi stretti e fotografie intere senza ritagli.
- Verificato nel browser il caricamento dei 18 riferimenti alle foto nelle sei pagine, assenza di didascalie e overflow desktop; controllata anche la gallery mobile a 390 pixel.

## [2026-09-02] editorial / website | SIGMA 15mm Fisheye, nuovo taglio del test

- Riscritto il test italiano e inglese attorno al claim di Davide: “Il fisheye che ti fa venire voglia di usarlo”. Aggiornate anche le anteprime blog e i metadata delle due pagine.
- Il giudizio personale mette al centro dettaglio ai bordi e controllo del coma osservato sulle stelle. Peso e dimensioni sono il principale compromesso; il confronto con fisheye piu economici non attribuisce difetti a modelli non testati direttamente.
- La staffa viene descritta come soluzione pratica accettabile nel setup di Davide, non come sostituto universale di una slitta panoramica regolata per la parallasse.
- Specifiche e funzioni verificate sulla pagina ufficiale SIGMA. Conservati i tre asset del prodotto; sostituiti quattro sample estranei con placeholder neutri in attesa di immagini del 15mm, senza didascalie.
- Verificati struttura, dati BlogPosting, toggle IT/EN e assenza di overflow a 390 pixel nel browser. Modifiche soltanto locali, nessuna pubblicazione del sito.

## [2026-09-02] media / website | Foto del SIGMA 15mm Fisheye

- Inserite le tre immagini fornite da Davide nella cartella del 15mm nei due articoli italiano e inglese: panorama costiero nella sezione sul dettaglio, aurora con Via Lattea e presentazione premiata su 1x nella sezione notturna.
- Sostituiti tutti e quattro i placeholder senza duplicare immagini. Nessuna didascalia aggiunta; cornice, firma e riconoscimento 1x restano parte integrante del file fornito.
- Create sei copie WebP responsive senza ritagli e senza ingrandire gli originali, con testi alternativi IT/EN e dimensioni esplicite. File sorgenti invariati; nessuna pubblicazione online.

## [2026-09-02] translation / website | Revisione inglese del fisheye 15mm

- Rifinita la versione inglese del test 15mm e la relativa anteprima blog: sintassi piu naturale, tono diretto e terminologia fotografica coerente con il racconto italiano.
- Conservato il claim “The fisheye that makes you want to use it”. Allineate descrizioni SEO, Open Graph, Twitter e BlogPosting; rifiniti alt delle fotografie, logo e dicitura VAT.
- Controllata nel browser la versione renderizzata e verificato il toggle EN/IT/EN. Nessuna didascalia aggiunta, immagini e testo italiano invariati. Intervento limitato al fisheye e alla sua anteprima; nessuna pubblicazione online.

## [2026-09-02] media / website | Didascalie immagini negli articoli

- Controllati i sei articoli locali nelle versioni italiana e inglese. Le didascalie HTML residue erano nelle due pagine del SIGMA 14mm: rimosse dodici scritte sotto le immagini.
- Immagini, percorsi e testi alternativi preservati. Le scritte incorporate nei file fotografici, inclusa la presentazione 1x del 15mm, non sono state ritoccate.
- Intervento solo sulla copia locale ottimizzata, senza pubblicazione online.

## [2026-09-02] audit / website | Pre-pubblicazione e repository privata

- Eseguito audit su Sito_Dave_Opt: 40 HTML pubblici controllati, nessun riferimento a file locali mancanti; suite estesa da 33 a 51 test superati.
- Ripristinati routing inglese, risorse comuni e pagine mancanti nel server FastAPI. Bloccata l'esposizione di PHP e file privati nei mount statici, anche le varianti maiuscole della dashboard.
- Corretti lingua derivata dal documento, contatori con posti reali e rate limit che non si fida di header client. Esclusi i blocchi home in bozza dalle API pubbliche e bonificato il manifest Node obsoleto.
- Aruba pubblico verificato in sola lettura: home WordPress, Dardagna e Friuli presenti; API generale e landing autunnali assenti. Piano hosting, staging e configurazioni SMTP/WhatsApp/PayPal del backend non ancora disponibili per collaudo completo.
- Creata e verificata privata la repository [SitoDave-Release](https://github.com/daveluongo91/SitoDave-Release). Snapshot pulito preparato senza storico, prenotazioni, richieste, SMTP, database o vecchi report. Upload fermato dall'auto-review: remoto ancora vuoto in attesa di autorizzazione al codice backend/PHP.
- Esito: NON PRONTO AL GO-LIVE. Nessuna pubblicazione, modifica al WordPress o transazione reale. Rapporto e protocollo RESUME PRELAUNCH salvati nel progetto.

## [2026-09-02] git / website | Caricamento autorizzato del nuovo sito

- Su autorizzazione esplicita dell'utente, caricato lo snapshot ripulito in daveluongo91/SitoDave-Release, repository privata, branch main. Commit iniziale: `3f6c2a936f92989194abf9e16fbfc69676d5eb07`.
- Inclusi frontend, immagini, backend e API PHP. Esclusi database, prenotazioni e configurazioni riservate. Nessuna modifica al sito pubblico Aruba.
- Aggiornamento Second Brain registrato localmente; non autorizzato in questa richiesta il caricamento dei precedenti commit con metadati dei dischi.

## [2026-09-02] hosting / website | Piano Aruba identificato dall'utente

- L'utente indica Hosting Easy Linux. Verificata la documentazione ufficiale: PHP/MySQL supportati, Python in cgi-bin; supporto a processo ASGI persistente non confermato.
- Resta da scegliere fra backend separato compatibile e adattamento PHP/MySQL o WordPress. Nessun acquisto, cambio piano o intervento sul sito pubblico.

## [2026-09-02] query / website | Vecchio sito e rilascio programmato

- L'utente chiede la fattibilità di conservare WordPress sotto /_old/, mostrare la nuova index.html alla radice del dominio e automatizzare il passaggio. Non è un'autorizzazione a eseguire o pianificare la pubblicazione.
- Soluzione proposta: copia WordPress con database separato, URL aggiornati e accesso protetto; nuova home servita alla radice; mappa dei redirect verso i contenuti nuovi, preservando landing attive e callback dei pagamenti.
- Rilascio automatizzabile dopo collaudo, backup e approvazione esplicita di data/orario, con controlli e procedura di ripristino che tuteli eventuali nuove prenotazioni. Compatibilità del backend resta da risolvere.

## [2026-09-02] decision / website | Modifiche locali, backend rinviato

- L'utente sceglie di conservare la versione locale, modificarla e pubblicarla quando pronta. Affronterà il backend in una chat distinta; nessuna nuova chat creata automaticamente.
- Sospeso il lavoro di adattamento del backend. Prima del rilascio del frontend resta necessario controllare dipendenze API pubbliche, form e pagamenti, preservando le landing autonome funzionanti. Nessuna eliminazione, pubblicazione o attivazione programmata.

## [2026-09-02] schedule / website | Rilascio del 7 settembre

- L'utente autorizza il rilascio lunedì 7 settembre 2026 alle 12:30, Europe/Rome. Creata automazione attiva nella chat: pubblicazione-sitodave-7-settembre, esecuzione singola.
- Rilascio subordinato a collaudo, accessi, backup e ripristino verificati. In caso di blocchi preservare il sito attuale. Backend amministrativo escluso e conservato localmente.
- È pianificato l'avvio dell'attività locale, non garantita la disponibilità del nuovo sito alle 12:30. Occorrono computer acceso, app in esecuzione, disco disponibile e permessi adeguati; nessuna modifica attuale al sito pubblico.

## [2026-09-02] check / website | Presenza CookieYes e protezioni

- Verificati nella copia locale cookie-consent.js e il suo richiamo nelle home IT/EN; presente il caricamento del servizio CookieYes e il comando di riapertura preferenze.
- Presente .htaccess con HTTPS, divieto elenco directory, protezione file riservati e intestazioni di sicurezza. Presenza nei file non equivale a verifica su Apache/Aruba.
- Restano da collaudare sul dominio banner, rifiuto/accettazione e blocco preventivo degli script non necessari, oltre alla compatibilità delle regole con PayPal e con l'eventuale archivio WordPress /_old/. Nessuna garanzia di sicurezza assoluta e nessuna modifica al sito.

## [2026-09-02] security / website | Richiesta Kadence Security

- L'utente segnala Kadence Security sul vecchio sito e chiede l'integrazione prima del rilascio. Confermata l'esistenza del plugin ufficiale WordPress: https://wordpress.org/plugins/better-wp-security/ . Installazione e configurazione effettive del vecchio sito non ancora verificate.
- Non trasferibile come plugin eseguibile al frontend HTML/PHP autonomo. Eventuali regole server riutilizzabili richiedono lettura della configurazione reale e collaudo; la protezione WordPress non copre automaticamente le API autonome. Nessuna installazione o migrazione eseguita.

## [2026-09-02] evidence / website | Moduli Kadence visibili negli screenshot

- Negli screenshot dell'utente risultano attivi Two-Factor, Ban Users, Firewall Rules Engine, Local e Network Brute Force, Database Backups e Security Check Pro.
- Risultano disattivati File Change, Scheduled Site Scan ed Enforce SSL. Questo non dimostra assenza di HTTPS a livello hosting; Database Backups attivo non dimostra backup eseguiti, né Two-Factor attivo prova configurazione per ogni utente.
- Mancano ancora le impostazioni Advanced e le regole server generate per valutare il riutilizzo nel nuovo sito. Nessuna modifica alle impostazioni effettuata.

## [2026-09-02] evidence / website | Confronto System Tweaks

- Lo screenshot Advanced espanso mostra selezionati Protect System Files, Disable Directory Browsing e Disable PHP in Uploads, Plugins e Themes. Non prova l'applicazione effettiva delle regole server.
- Riletto .htaccess della copia da pubblicare: contiene già blocco elenco directory, protezione di configurazioni e dati e rifiuto delle richieste .php fuori dalle cartelle API ammesse. Obiettivi simili, non equivalenza completa al plugin o firewall Kadence.
- Nessuna modifica necessaria per duplicare queste impostazioni. Resta il collaudo Apache/Aruba e l'adattamento per il vecchio WordPress sotto /_old/, che sarebbe bloccato dalle attuali regole PHP. Nessuna modifica live.

## [2026-09-02] audit / website | Primo controllo collegamento PayPal

- Controllati in sola lettura gli endpoint PHP locali principali di creazione, cattura e webhook e common.php. Il loader SDK espone il Client ID; il segreto viene letto lato server da configurazione privata, protetta da .htaccess. Non sono state lette o riportate credenziali effettive.
- Importi calcolati lato server e confrontati con la prenotazione; cattura controlla stato COMPLETED e valuta EUR. Webhook richiede verifica firma PayPal, ma non controlla esplicitamente la valuta prima di paid(): da completare nel collaudo. Il percorso comune esaminato non mostra un rate limiter applicativo.
- Nessuna corrispondenza per client_secret, paypal_secret o access_token nella ricerca sui file HTML/JS della copia. Ricerca limitata a questi indicatori, non certificazione di assenza di segreti o compromissione.
- Le configurazioni live e la sicurezza dell'account PayPal non sono state verificate. Nessun accesso account, pagamento, rotazione chiavi, cambio DNS o acquisto. Prossimi controlli: protezione effettiva configurazioni su Aruba, abusi API, valuta webhook e idempotenza; sull'account password unica e passkey/2FA, anche sulla casella email associata. Fonti ufficiali: https://developer.paypal.com/security-guidelines e https://www.paypal.com/us/security/protect-your-account .

## [2026-09-02] proposal / website | Contenere il rischio di furto chiavi PayPal

- Proposta, non implementata: conservare il vecchio WordPress offline anziché eseguirlo sotto /_old/ con lo stesso utente hosting; una sottocartella o password HTTP non costituiscono isolamento dei processi.
- Per mantenere checkout automatico, valutare un servizio pagamenti separato con identità e segreti separati e API limitate alle operazioni previste. Non basta un sottodominio sul medesimo account. Richiede scelta e collaudo; nessun acquisto o migrazione autorizzato.
- Alternativa provvisoria: link creati dal pannello PayPal, senza segreto API sul sito; verificare disponibilità e impatto su caparre, posti e riconciliazione. Resta possibile la sostituzione dei link se il sito è compromesso. Non sostituire i flussi esistenti senza approvazione. Fonte: https://developer.paypal.com/payment-links-buttons/create-payment-link/ .

## [2026-09-02] requirement / website | Preservare Paga in 3 rate

- L'utente teme di perdere Paga in 3 rate passando ai link: preservare la possibilità di rateizzazione è un requisito della valutazione, non sostituire il checkout attuale senza verificarlo.
- La documentazione PayPal indica supporto Pay Later nei Payment Links and Buttons; non dimostra la disponibilità per ogni link o cliente italiano. Paga in 3 rate resta soggetto a idoneità e approvazione PayPal anche nel checkout attuale. Fonti: https://developer.paypal.com/payment-links-buttons/overview e https://www.paypal.com/it/cshelp/article/cos%C3%A8-paga-in-3-rate-help463 .
- Nessuna modifica al pagamento eseguita; verificare anche automazioni posti, caparre e riconciliazione prima di scegliere una variante.

## [2026-09-02] proposal / partnerships | Ripresa contatto SIRUI

- Preparata una bozza, non inviata: proposta principale SVS75 per contenuti timelapse con motion controller, mostrando preparazione del setup e risultato. Compatibilità meccanica da confermare prima di concordare il prodotto.
- Alternativa Traveler X-I per i progetti travel in Lapponia e Thailandia tra gennaio e febbraio 2027, secondo il calendario indicato da Davide.
- Incluso come riferimento il post fornito da Davide: https://www.instagram.com/p/DcLZxKWI__7/ . Contenuto non ispezionabile durante la verifica, quindi nessuna descrizione aggiuntiva dedotta.
- Recapiti e contenuti degli scambi privati restano fuori dalla wiki. Nessuna email inviata e nessun cambiamento allo stato del master.
- Integrazione dichiarata da Davide: collaborazioni anche tramite l'importatore italiano per il treppiede L324F e gli obiettivi anamorfici AF 20mm e 40mm f/1.8. Aggiunte alla presentazione nella bozza per dare continuità al rapporto; nessun invio effettuato.

## [2026-09-02] maintenance / partnerships | Invio SIRUI e bozza PGYTECH

- Davide ha confermato l'invio della proposta SIRUI. Aggiornata la riga esistente nel master a INVIATO, data 2026-09-02, mantenendo lo storico e specificando la fonte dichiarata; nessuna nuova verifica di consegna.
- Preparata una bozza PGYTECH per riprendere il rapporto con un progetto su uno zaino durante Lapponia e Thailandia, gennaio-febbraio 2027. OnePro Flex è una proposta iniziale, modello e capienza non ancora scelti da Davide. Nessuna email PGYTECH inviata.
- Verificati formule e aspetto dei cinque fogli; conservati gli altri dati del master e la data della precedente verifica generale Thunderbird.
- Davide ha richiesto di proporre OnePro Flex oppure OneMo Tactical nella stessa mail PGYTECH, come alternative e non come richiesta di due zaini. Nome OneMo Tactical verificato sul sito ufficiale: https://www.pgytech.com/products/onemo-tactical-backpack . Capienza da concordare, bozza non inviata.
- Requisito aggiunto: compatibilità dimensionale con easyJet. Il bagaglio piccolo incluso misura al massimo 45x36x20 cm; quello grande 56x45x25 cm e richiede la relativa franchigia. OneMo Tactical 25L (47x31x24) e 35L (54x33x24) rientrano nel grande non espansi, non nel piccolo. OnePro Flex 30L (49x33x26) e 40L (54x33x26) superano la profondità di 1 cm; 50L (62x33x26) supera anche l'altezza. Non presentare i Flex come conformi sulla base di una compressione non verificata. Fonti: https://www.easyjet.com/it/aiuto/bagaglio/bagaglio-a-mano ; https://www.pgytech.com/products/onepro-flex-backpack ; https://www.pgytech.com/collections/onemo-bags/products/onemo-tactical-backpack .
- Ricerca contatti pubblici PGYTECH: la pagina https://www.pgytech.com/pages/contact-us pubblica marketing@pgytech.com per marketing, info@pgytech.com per distribuzione e partnership commerciali, service@pgytech.com per assistenza clienti e support@pgytech.com per post-vendita. Per la proposta creator è consigliato il marketing. Non individuato un successore europeo di Rosalie verificabile pubblicamente. Nessun messaggio inviato.
- Precisazione di Davide: serve il bagaglio easyJet sotto il sedile (45x36x20 cm), non quello grande. Le versioni OneMo Tactical e OnePro Flex verificate non rientrano nelle dimensioni dichiarate. La proposta deve chiedere un modello alternativo entro questi limiti da carico, senza assumere che la compressione renda conformi i modelli precedenti.
- Preparata su richiesta la mail PGYTECH aggiornata: interesse per OneMo Tactical 25L, richiesta di verifica delle dimensioni con inserto e attrezzatura oppure suggerimento di un modello più compatto. Davide considera uno scarto pratico di 1-2 cm, che non costituisce una tolleranza ufficiale easyJet. La bozza richiama le precedenti collaborazioni sulle tracolle e i progetti Lapponia/Thailandia; non inviata.
## [2026-09-02] website | Pagina Lapponia integrata nella copia locale

- Aggiornato [Ricostruzione sito web](projects/website-rebuild.md): date confermate 13–17 gennaio 2027, quota 1.880 euro, pagina IT/EN e card home senza coming soon.
- PDF con dati precedenti tenuto fuori dal download pubblico. Modulo PHP collaudato con email simulate, non consegna reale. Da verificare SMTP su Aruba e riconfermare il contatto dell'operatore.
- Programmazione della pubblicazione e sito online invariati. Nessun dato privato o credenziale aggiunto alla wiki.

## [2026-09-03] outreach | Bozze di follow-up Islanda

- Preparati per revisione due testi di risposta, distinguendo il coordinamento di una data dalla richiesta di un aggiornamento sulla valutazione.
- Nessun messaggio inviato e nessuna modifica al tracker Excel. Testi e dettagli delle conversazioni restano fuori dal repository.

## [2026-09-03] audit | Verifica divergenza Git del Second Brain

- Verificato in sola lettura il remoto main: `875d89a59b3187a51c67cd7e339738b6c3461663`. Prima di questa nota, il ramo locale aveva 32 commit esclusivi e il remoto uno.
- Confermata la separazione intenzionale documentata nel commit `02ec0fc`: la versione pubblicata esclude lo storico locale non destinato alla diffusione. La pagina del sito coincide; l'indice remoto ha la descrizione aggiornata.
- Nessun merge, rebase, push o modifica alla variazione Instagram preesistente. Eventuale pubblicazione della sola nota operativa Islanda da autorizzare separatamente, partendo dalla versione remota e senza esportare lo storico locale.

## [2026-09-07] content | Reel John Wick e test Instagram

- Integrata nella [Pipeline contenuti](workflows/content-pipeline.md) la scheda del reel IMG_3442: analisi visiva, revisione proposta della copertina, caption e valutazione Trial Reel a 48–72 ore. Audio non verificato; contenuto non pubblicato e risultati da raccogliere. Nessuna nuova pagina duplicata.

## [2026-09-07] content | Revisione caption total black

- Sostituita la prima caption nella [Pipeline contenuti](workflows/content-pipeline.md), rifiutata da Davide. Fulcro confermato: sprecare il total black, ironia su John Wick / Baba Jaga senza riferimenti violenti o ritorni forzati alla fotografia. Nuova caption ancora proposta, non approvata né pubblicata su Instagram.

## [2026-09-07] content | Hashtag reel total black

- Aggiunti alla caption proposta nella [Pipeline contenuti](workflows/content-pipeline.md) cinque hashtag minuscoli pertinenti alla gag: #johnwick #babayaga #totalblack #ironia #autoironia.

## [2026-10-03] website | Aggiornamento recensioni Google

- Verificate dalla scheda Google pubblica 18 recensioni e valutazione media 5,0.
- Aggiornata la selezione del sito con sei recensioni a cinque stelle, dando priorità a quelle più recenti e pertinenti a workshop, viaggi e didattica.
- Conservati senza correzioni i testi italiani pubblici; aggiunte traduzioni inglesi fedeli. Nessun dato privato registrato.

## [2026-10-12] photography | Organizzazione archivio multimediale

- Integrato il metodo nel [Workflow di post-produzione](workflows/photo-processing.md): esclusioni prima della scansione, modello EXIF, classificazione prudente dei matrimoni, protezione dalle sovrascritture e registro riprendibile.
- Organizzati 8.403 RAW di matrimonio, 4.155 altre fotografie e 13 video, 16 proxy e 22 file collegati. Conservati nelle posizioni originali 209 RAW dubbi e un file non fotografico; modello EXIF disponibile per tutti i RAW, assente per due JPEG classificati visivamente e segnalati nel rapporto locale.
- Verifica finale superata: 12.819 file e 822.964.260.227 byte riconciliati, senza file mancanti o inattesi e con date e attributi degli spostamenti conservati. Quattro interi sottoalberi esclusi prima dell’ispezione. Classificazione per sequenze controllate e, per le cartelle miste, anteprime singole.
- Percorsi dei singoli file, registri e immagini restano locali. Aggiunto il frontmatter mancante a due registri storici del sito per consentire il controllo della wiki, mantenendo i loro testi e le date originali.
- Controllo della wiki pubblicabile superato su 52 file. Il controllo locale su 53 file segnala quattro problemi preesistenti: tre collegamenti storici verso sorgenti esterne al repository e il frontmatter di un ulteriore registro mobile. Conservati senza modifiche estranee a questa operazione.

## [2026-10-13] query | Musica Audiio per battesimo
- Creato [workflow](workflows/audiio-musica-battesimo.md).
- Aperto login Audiio; selezione e download in attesa dell'accesso dell'utente.

## [2026-10-13] website | Programma workshop Conero

- Rifinito il programma pubblico del workshop Conero: sabato Sentiero del Lupo e Due Sorelle di giorno, tramonto alla Vela; domenica alba alla Seggiola del Papa e al Passetto.
- La degustazione resta riservata ed è presentata soltanto come “una piccola sorpresa”. Allineate le pagine IT ed EN senza intervenire su moduli e pagamenti.
- Aperta e verificata nel browser la pagina locale canonica `Conero_2026/`: il nuovo programma è visibile e gli asset della pagina vengono caricati correttamente.
- Pubblicate su Aruba le tre pagine Conero aggiornate con backup automatico: canonica IT, copia workshop IT e versione EN. I file online coincidono con quelli locali, gli URL normali restituiscono HTTP 200 con il nuovo programma e la cache HTML è `no-store`. Aggiornato anche `SitoDave-Release` al commit `270ae85`.


## [2026-10-13] query | Selezione Hans battesimo e limite download
- Aggiornato [workflow Audiio](workflows/audiio-musica-battesimo.md): dieci candidati, uso cliente privato, prima licenza generata; download non completati nel browser di Codex.


## [2026-10-13] query | Blocco concreto WAV Audiio
- Download ufficiale Feather apre WAV CloudFront; browser Codex mostra blocco ChatGPT. Nessun file scaricato, nessun aggiramento.


## [2026-10-13] query | Cinque link Audiio per download manuale
- Ridotta la selezione a cinque candidati e consegnati i link ufficiali; download gestiti dall'utente.


## [2026-10-13] query | Possibilità montaggio CapCut
- Consultato [software](gear/software.md): CapCut già usato per montaggi rapidi e social.
- Domanda esplorativa, nessun montaggio autorizzato o avviato. In questa sessione il controllo delle app native non è abilitato; accesso e funzioni CapCut web da verificare prima di promettere un montaggio completo.


## [2026-10-13] query | Perimetro premontaggio battesimo
- L'utente vuole fornire percorsi locali di clip e musica: inserimento in timeline, tagli a tempo e disattivazione audio originale delle clip.
- Color e rifiniture restano all'utente. Percorsi ancora da ricevere. Compatibilità di una timeline modificabile CapCut ancora da verificare; non promettere un progetto importabile senza prova.


## [2026-10-13] query | Collegamento AI e DaVinci Resolve
- L'utente domanda se un'estensione con modelli Claude può essere configurata su DaVinci. Nome dell'estensione ancora sconosciuto.
- Documentazione ufficiale OpenAI conferma integrazioni tramite MCP; questo non prova compatibilità di una specifica estensione con Resolve. Documentazione scripting locale non trovata nel percorso standard. Nessuna configurazione o installazione eseguita.


## [2026-10-16] query | Verifica accesso montaggio CapCut
- Cartella di lavoro accessibile: inventariate 242 clip MP4 e tre WAV denominati Vestizione, Cerimonia e Ristorante. Contenuto delle riprese e degli audio non visionato o ascoltato.
- Richiesta: progetto CapCut Desktop modificabile di 180 secondi, nell'ordine vestizione, cerimonia, ristorante, con audio pertinente.
- CapCut risulta installato. Avvio tramite Computer Use fermo alla finestra Environment testing di VEDetector; cattura della finestra fallita due volte per timeout. Editor non accessibile e nessun progetto creato.
- Prossima azione: apertura manuale di CapCut fino alla schermata editor, poi nuova verifica del controllo desktop. I file sorgenti restano disponibili e non occorre ricaricarli.

## [2026-10-16] query | CapCut aperto manualmente, controllo non disponibile
- L'utente comunica di aver creato il progetto vuoto. Computer Use rileva ora la finestra CapCut.exe 9.0.0.3858.
- Due catture della finestra falliscono per timeout anche dopo attivazione e nuova selezione. Lettura accessibilita disponibile, ma espone soltanto finestre generiche, senza timeline o comandi utilizzabili.
- Nessuna clip visionata o importata; nessun montaggio eseguito. Serve ripristinare la cattura desktop prima di poter verificare e modificare il progetto.

## [2026-10-16] query | Nuovo tentativo controllo CapCut
- Su richiesta ripetuta, finestra CapCut nuovamente rilevata e attivata. Entrambe le nuove catture falliscono: FrameArrived timed out e window capture timed out.
- Nessuna modifica al progetto e nessuna visione delle clip. Il limite del collegamento desktop persiste.

## [2026-10-16] query | Screenshot editor e accesso file progetto
- Screenshot utente conferma progetto vuoto 1016 (1). File JSON locali leggibili, durata zero e nessuna traccia.
- Verificata estrazione di un fotogramma di C0002.MP4 usando ffmpeg gia installato con CapCut. Non equivale alla visione completa delle clip.
- Chiesto inserimento manuale della sola C0002.MP4 in timeline per leggere lo schema effettivamente salvato da questa versione e valutare un progetto modificabile senza automazione visiva.

## [2026-10-16] query | File premontaggio CapCut di tre minuti
- Creato [workflow e stato verifiche](workflows/capcut-premontaggio-locale.md): 242 clip campionate, selezione di 60 segmenti, tre WAV, durata esatta di 180 secondi a 50 fps.
- Consegnabili preparati localmente: progetto e ZIP, anteprima MP4, CSV tagli e rapporto. Anteprima decodificata con 9.000 fotogrammi e senza errori video; apertura del progetto nativo in CapCut non ancora verificata.
- L'utente chiede di lasciare CapCut aperto e preparare soltanto i file: nessuna registrazione del nuovo progetto o modifica all'app.

## [2026-10-16] query | Registrazione progetto Battesimo_3min in CapCut
- Chiusa regolarmente l'app, salvato backup dell'indice e registrata una copia separata del progetto da 180 secondi, senza sovrascrivere gli altri progetti.
- CapCut riaperto sulla schermata principale; nuova voce confermata nell'indice. Il limite di cattura desktop persiste, quindi apertura della timeline non confermata e richiesto un clic manuale sul progetto.

## [2026-10-16] query | Correzioni CapCut nella copia v2
- Creato e registrato Battesimo_3min_v2 a 25 fps e 180 secondi, preservando i 60 tagli, audio, colore e versione precedente.
- Applicate le modifiche richieste a velocita, zoom, porzioni sorgente e chiusura. Stabilizzazione, rampa e fade video sono in copie elaborate; dettagli e limiti nel [workflow](workflows/capcut-premontaggio-locale.md).
- Controlli automatici passati e nove media derivati verificati. App riaperta; apertura della timeline v2 e render nativo non confermati.

## [2026-10-16] query | Titoli iniziali e finali nella v2 corrente
- Aggiunti due testi nativi in Georgia Italic avorio, con data letta dai metadati.
- Backup e confronto della versione corrente: tutte le tracce e i materiali preesistenti invariati, incluse le aggiunte video dell'utente. Durata e 25 fps preservati.
- Aggiornati progetto e copia ZIP con titoli; [workflow](workflows/capcut-premontaggio-locale.md) aggiornato senza dati identificativi del cliente.

## [2026-10-16] query | Progetto CapCut Integrale
- Creato e registrato un progetto separato a 25 fps, 46:14:05, con 241 clip ripulite e un originale tecnico conservato nei Media.
- Musica completa ripetuta nelle rispettive fasi, audio originale disattivato, livello colore della v2 preservato. Versioni precedenti verificate invariate; dettagli e limiti nel [workflow](workflows/capcut-premontaggio-locale.md).

## [2026-10-16] query | Brief nuovo film matrimonio e ricerca Audiio
- Concordato lavoro in due step: prima singolo strumentale Audiio con download Personal Project richiesto, poi progetto CapCut lungo quanto il brano.
- Brief: occhio della sposa, hyperzoom, ricordi alternati dei due protagonisti in bianco e nero con halation, nero e ritorno all'occhio; vestizioni alternate, cerimonia e festa, culmine sui fuochi FPV, bacio e dissolvenza al bianco con testo film. Colore teal and orange caldo.
- Inventario iniziale: 179 video, tre FPV. Nessuna identificazione visiva dei momenti chiave ancora eseguita. Browser non avviabile dopo un ripristino: nessun brano selezionato, licenziato o scaricato. Brief completo conservato localmente, senza pubblicare media o nomi dei clienti.

## [2026-10-16] query | Nuovo tentativo accesso Audiio
- Scheda account aperta dall utente; riprovato accesso con sessione browser ripristinata. Errore locale persistente: failed to write kernel assets, percorso non trovato. Nessun brano ascoltato, scaricato o licenziato.

## [2026-10-16] query | Film matrimonio CapCut sul brano fornito
- Preparati progetto separato a 25 fps, 225 secondi e 67 segmenti, con ricordi alternati, occhio, fuochi sul culmine e finale bianco con film.
- Anteprima decodificata senza errori: 5.625 fotogrammi. Trattamenti incorporati nelle copie; tagli e testo nativi, originali disponibili. Metodo e limiti nel [workflow](workflows/capcut-premontaggio-locale.md).

## [2026-10-16] query | Registrazione film matrimonio in CapCut
- Registrato il progetto separato dopo conferma di chiusura dell app. Backup dell indice conservato localmente; tutti i media presenti e tutti i progetti precedenti verificati invariati. Apertura e riproduzione della timeline non ancora confermate.

## [2026-10-16] query | Rimozione color dal film corrente
- Ripristinati i sorgenti senza la color dell'agente su 52 segmenti, preservando esattamente le due riprese iniziali colorate dall'utente, i loro livelli, il bianco e nero e tutte le altre modifiche.
- Backup e nuova copia ZIP; confronto dei tempi e delle altre tracce passato, durata invariata. Dettagli nel [workflow](workflows/capcut-premontaggio-locale.md).

## [2026-10-22] query | Verifica collaborazioni Islanda
- Verificati i thread scaricati in Thunderbird relativi alle due collaborazioni richieste. La lettura delle risposte comprende le citazioni delle email inviate.
- Il tracking del 26 agosto e precedente alle conferme successive e non descrive lo stato attuale.
- Riepilogo dettagliato consegnato privatamente a Davide; termini commerciali e dati di prenotazione esclusi dalla wiki pubblicabile.
- Nessuna email inviata. Nessuna modifica al tracker esterno.

## [2026-10-22] operation | Correzione moduli viaggi e aggiornamento SEO
- Rimossa la dicitura commerciale contestata dai badge e dalle note pubbliche dei viaggi; verifica estesa ai workshop attivi.
- Ripristinati gli endpoint email Azzorre e Islanda tramite allowlist Apache mirata. Azzorre usa ora il trasporto SMTP condiviso e fallisce in modo esplicito se la consegna non viene accettata.
- Due email di collaudo marcate come test sono state accettate dal server, una per Davide e una per il referente del tour operator.
- Aggiornati title, meta description, canonical, hreflang e sitemap delle pagine pubbliche interessate. JSON-LD e sitemap XML validati.
- Pubblicazione Aruba verificata confrontando 29 file locali e remoti con SHA-256; cache svuotata. Commit sito `80c18f6` su `origin/master`.

## [2026-10-23] operation | Bonifica vecchia pagina Canfaito
- Eliminata in locale e su Aruba la struttura ritirata `Canfaito_Conero_2026`, insieme ai due alias HTML italiano e inglese. Rimossa anche la copia locale non produttiva.
- Conservata la landing attiva `Conero_2026`, comprese le risorse condivise e gli identificatori interni necessari al suo funzionamento.
- Rimossa dalla configurazione Apache l'autorizzazione all'esecuzione della vecchia API. I redirect storici sono rimasti attivi.
- Verifica live: Conero IT ed EN rispondono HTTP 200; i tre vecchi URL rispondono 301 verso Conero; la vecchia API risponde 403. Cache HiSpeed Aruba svuotata.
- Commit sito `2572080` pubblicato su `origin/master`.

## [2026-10-23] operation | Pubblicazione home con ADV Maven Talon Lights
- Pubblicati su Aruba `index.html` e `adv-popup.js` dalla copia operativa `L:\Sito_Dave_Opt`; conservato il backup remoto `index~1.html`.
- La home richiama lo script con versione `adv-popup.js?v=20261023-2`; le risposte live applicano direttive `no-cache`/`no-store` per ridurre il rischio di servire la versione precedente.
- Verifica live completata: home e script rispondono HTTP 200, il popup Maven Talon Lights compare nel DOM e gli SHA-256 remoti coincidono con i file locali.
- Il popup pubblico usa un fallback statico con scadenza 13 novembre 2026 perché Aruba Easy Linux non esegue il backend FastAPI. Il conteggio click e chiusure resta disponibile solo nell'ambiente locale finché non verrà pubblicato un backend compatibile.
- Commit locale del sito: `31ed13a`.

## [2026-10-24] backend / sitemanager | Collaudo e hardening locale
- Eseguita la suite completa del backend: 70 test superati. Verificati anche avvio Uvicorn, health check, login, sessione protetta, workshop gestiti e ADV.
- Le password SiteManager nuove usano Argon2id; il vecchio hash viene migrato dopo un accesso valido. Aggiunti blocco temporaneo dopo tentativi falliti, requisiti password coerenti nel frontend, invalidazione delle altre sessioni dopo il cambio password e limite alla richiesta ripetuta di OTP.
- In produzione non viene più creato automaticamente un amministratore con password nota: l'inizializzazione richiede una credenziale configurata oppure un utente già presente.
- Ripulito il mount della vecchia pagina Canfaito, disattivato il log SQL verboso di default e corretto il timestamp UTC del log email.
- Aggiunta una configurazione pytest che limita la raccolta alla cartella test ed evita le directory di stato protette.
- Backend lasciato esclusivamente locale; nessuna modifica pubblicata su Aruba. Commit sito `0cef04f`.

## [2026-10-24] planning / backend | Priorità evolutive
- Prima priorità: unificare SiteManager con l'autenticazione amministrativa già persistente, eliminando token e OTP conservati soltanto in memoria e la duplicazione tra `/api/sitemanager` e `/api/admin`.
- Seconda priorità: scegliere un ambiente capace di eseguire FastAPI in modo continuo, con HTTPS, database gestito, backup fuori macchina, monitoraggio e staging; Aruba Easy Linux resta adatto al frontend/PHP ma non al processo ASGI attuale.
- Prima di estendere il pannello: test end-to-end dei flussi critici, webhook PayPal idempotenti e riconciliabili, coda affidabile per email/report, audit consultabile e procedure di ripristino provate.
- Evoluzioni utili successive: calendario operativo workshop, gestione rimborsi e anomalie, ruoli separati, dashboard conversioni rispettosa del consenso e pubblicazione contenuti con anteprima, approvazione e rollback.

## [2026-10-24] backend / sitemanager | Integrazione operativa locale
- Unificata l'autenticazione di SiteManager con sessioni persistenti e OTP condiviso; il token del pannello resta nella sessione del browser e non nello spazio persistente.
- Aggiunta una coda email persistente con deduplicazione, tentativi automatici e stato consultabile. Anche il report settimanale passa dalla coda.
- I webhook PayPal verificati vengono registrati in modo idempotente e riconciliati con prenotazione, importo e valuta; le anomalie restano visibili senza segnare il pagamento come riuscito.
- Aggiunta una dashboard operativa con posti, saldi, email fallite, anomalie di pagamento, lavori falliti e ADV in scadenza.
- Gli annullamenti ripristinano i posti una sola volta. Le richieste di rimborso sono tracciate, ma nessun rimborso viene eseguito automaticamente.
- Introdotti ruoli con permessi specifici, pubblicazione e ritiro programmati dei contenuti, diagnostica protetta di database, spazio disco, backup, email e pagamenti.
- Creato un controllo di rilascio ripetibile. Esito finale: JavaScript valido e 81 test backend superati; resta un solo avviso di deprecazione proveniente da una dipendenza di test.
- Lavoro solo locale, nessuna pubblicazione su Aruba e nessuna operazione finanziaria reale. Stato di ripresa salvato in `_project_state/backend-integration`; comando previsto: `riprendi`.

## [2026-10-24] backend / sitemanager | Comandi grafici e collaudo finale locale
- Collegata l'interfaccia SiteManager alle funzioni già presenti nel backend: salute del sistema, riconciliazione PayPal, richieste di rimborso, coda email, pubblicazioni programmate e gestione ruoli.
- Il login SiteManager imposta ora la sessione amministrativa HttpOnly e il token CSRF usati dagli endpoint protetti. I contenuti mostrati nel pannello vengono costruiti come nodi testuali, senza inserire HTML proveniente dai dati.
- Sincronizzato il catalogo reale delle pagine con il sistema di programmazione senza sovrascrivere file o stati già gestiti. Corretti inoltre endpoint e conteggi dei workshop.
- Bonificati i dati fittizi lasciati dai vecchi test. Le prove ora usano una password temporanea, ripristinano sempre l'hash operativo e cancellano le proprie righe.
- Verifica finale: JavaScript valido, resa nel browser corretta, database integro e 81 test su 81 superati. Commit sito `1f59d2e`, pubblicato su `origin/master`.
- Il pannello resta operativo in locale. Il deploy online richiede un servizio Python/ASGI persistente; il piano Aruba Easy Linux ospita il sito statico ma non può tenere in esecuzione FastAPI/Uvicorn.

## [2026-10-24] hosting | Verifica ambiente per SiteManager online
- Controllato direttamente il pannello Aruba: sull'account del dominio risulta un solo servizio, Hosting Easy Linux con PHP, senza VPS o Cloud Server associati.
- Verificati gli endpoint pubblici previsti: `/SiteManager/`, `/api/health` e `/api/admin/health` rispondono 404. Il backend non è quindi attivo sul dominio.
- Il servizio Aruba adatto è separato dall'hosting condiviso: Cloud VPS Linux oppure Application Platform Cloud, entrambi capaci di eseguire Python. L'attivazione comporta un nuovo servizio e una decisione economica dell'utente; nessun acquisto è stato eseguito.
- La pubblicazione del solo frontend amministrativo è stata esclusa perché produrrebbe un pannello visibile ma privo di API operative.
- Ricontrollo successivo: l'Area Clienti continua a mostrare un solo servizio attivo, Hosting Easy Linux. Il deploy operativo di SiteManager resta sospeso fino all'attivazione di un ambiente Python/ASGI compatibile.


## [2026-10-30] operation | Reel TM Panel: programmazione da completare
- Richiesta autorizzata: Reel Instagram e Facebook, 30 ottobre 2026 ore 18:30 Europe/Rome; video `101_TMPanel(1).mp4`, cover `Thumbnail Reels.png`, caption approvata nella chat Gestione Metricool Social.
- Menzioni: @gasparesilverii e @tonalitymasks. Hashtag: #tmpanel #photoshopitalia #postproduzionefotografica #fotografiapaesaggistica #luminositymasks.
- Account verificati tramite Metricool: brand DaveLuongo.ph (7511050), Instagram davepics_91 e pagina Facebook 109551627247823. L'utente ha confermato l'account Google proprietario per l'accesso.
- Esito: NON programmato. Il connettore ha respinto il percorso locale del video; la preparazione web contiene i due formati Reel e la caption, ma il caricamento Chrome richiede che l'utente abiliti Allow access to file URLs nell'estensione ChatGPT.
- Ripresa: caricare video e copertina, impostare 18:30, confermare Programma e rileggere il calendario/API per verificare entrambi i provider, media e copertina. Nessuna pubblicazione da dichiarare completata senza tale verifica.
- Collegamento: [Pipeline contenuti](workflows/content-pipeline.md).

## [2026-10-30] operation | Reel TM Panel programmato e verificato
- Superato il blocco caricamento Chrome dopo intervento dell'utente. L'originale 2160x3840 eccede il limite di larghezza Instagram mostrato da Metricool; creata copia H.264 1080x1920 a 30 fps, durata originale 53,75 secondi e audio AAC copiato senza ricodifica. Originale intatto. L'editor web non terminava l'elaborazione, quindi usata conversione locale.
- Caricata Thumbnail Reels.png come miniatura condivisa. Caption approvata, menzioni e cinque hashtag presenti.
- Creazione riuscita; verifica indipendente getScheduledPosts: ID 410999582, UUID -3371656872743646805; 2026-10-30T18:30:00 Europe/Rome; facebook PENDING, instagram PENDING; entrambi type REEL, autoPublish true, draft false, video e videoThumbnailUrl presenti.
- Stato verificato: programmazione confermata per entrambe le piattaforme. Pubblicazione effettiva futura, non ancora verificabile alle 10:52.
- [Calendario Metricool](https://app.metricool.com/planner/calendar?blogId=7511050&userId=5847477). Evidenza visiva conservata negli output della chat corrente.

## [2026-10-30] operation | Collaboratore Instagram per reel TM Panel
- Su richiesta di Davide aggiunto loris_ferrini_photography come collaboratore Instagram del reel TM Panel.
- Aggiornamento Metricool riuscito; rilettura indipendente conferma instagramData.collaborators con username corretto e deleted false. Nuovo ID 411002051, UUID invariato -3371656872743646805.
- Confermati caption invariata, video e copertina conservati; Instagram e Facebook PENDING, pubblicazione automatica il 30 ottobre 2026 alle 18:30 Europe/Rome.
- Configurazione del collaboratore salvata in Metricool; accettazione dell'invito da parte di Loris non verificata.

## [2026-11-06] sito / gear | Articoli SIGMA 85mm F1.2 e 35mm F1.4 II
- Preparati in locale due nuovi articoli, costruiti sul formato del test SIGMA 24-70mm e sui relativi script video: `test-sigma-85mm-f1-2-art.html` e `test-sigma-35mm-f1-4-ii-art.html`.
- Titoli e H1 riportano la dicitura corretta `(Ambassador)`. I testi mantengono un tono diretto, tecnico e personale, senza presentare come definitive prove ancora iniziali.
- Integrate le quattro fotografie prodotto fornite. In ciascun articolo restano tre placeholder espliciti per i futuri sample fotografici.
- Aggiunte le due schede alla pagina Gear con collegamenti locali verificati. La versione inglese non è stata inventata: il relativo comando resta disattivato in attesa della traduzione.
- Verificati parsing HTML, asset locali, collegamenti Gear e resa delle due pagine nel browser locale. Nessuna pubblicazione online e nessun commit del sito eseguiti: il materiale resta in revisione in `L:\Sito_Dave_Opt`.
- Nella griglia Gear sono state create due versioni scontornate e verticali, con elemento frontale in alto e baionetta in basso. Negli articoli sono state invece mantenute le fotografie originali con fondo bianco, come richiesto durante la revisione. Riferimenti HTML e dimensioni intrinseche verificati nell'anteprima locale.

## [2026-11-06] sito / viaggi | Revisione quota Azzorre 2027
- Aggiornata localmente la pagina Azzorre secondo l'Opzione 2 con colazione: €2.925 a persona per 8 partecipanti più Davide. La variante indicativa per 4 partecipanti paganti, con quinta persona sul divano letto, è riportata nella nota a €3.040.
- Chiarito in hero, riepilogo, quota, JSON-LD e sezione voli che sono inclusi soltanto i voli interni SATA. Il volo da e per l'Italia e i relativi servizi accessori restano acquistabili a parte.
- Aggiornate le inclusioni: colazioni a São Miguel e Pico, mezzo da 9 posti, coperture del veicolo, guidatore aggiuntivo, oneri aeroportuali ed escursione condivisa whale & dolphin watching a São Miguel.
- Corretto il programma spostando il whale & dolphin watching da Pico a São Miguel. Verificati HTML, assenza dei vecchi prezzi e resa nel browser locale. Nessuna pubblicazione online eseguita.

## [2026-11-06] decision | Avvio plugin Photoshop UXP
- Creata [scheda progetto](projects/photoshop-uxp-plugin.md).
- Letta la chat originale: funzione ancora da scegliere con Davide. Successivamente MVP, interfaccia, codice, test e packaging.

## [2026-11-07] checkpoint | Astro Sky Blender 0.1.0
- Aggiornata la [scheda progetto](projects/photoshop-uxp-plugin.md) dalla baseline v0.6.1 e dall'Implementation Plan v1.0.
- Preview UXP impacchettata con lo strumento Adobe; nove test del motore passati. Installazione Creative Cloud e prove Photoshop ancora aperte.
- Prossimo passo: prova della fixture 16 bit, rollback e verifica numerica di H-alpha in Photoshop.

## [2026-11-07] checkpoint | Collaudo Astro Sky Blender in Photoshop
- Tentativo del 7 novembre 2026. Photoshop 2025 aperto e finestra Apri raggiunta. La cattura della finestra è scaduta e il controllo remoto non ha potuto inserire il percorso. In attesa di caricare foreground.tif e lo script QA nell'app.

## [2026-11-07] checkpoint | Collaudo Astro Sky Blender in Photoshop
- Tentativo del 7 novembre 2026. foreground.tif aperto in Photoshop in RGB/16 e dialogo Astro Sky Blender QA visibile. I pulsanti non sono esposti al controllo remoto. Analisi e rollback in attesa della prova.

## [2026-11-07] checkpoint | Analisi Astro Sky Blender in Photoshop
- 7 novembre 2026. Analyze only riuscito in Photoshop 2025 sulla fixture RGB/16: 34 corrispondenze, Similarity, traslazione (−54, −34) px e RMS 0,00004879 px. Rilevati 86.836 pixel di cielo; campionamento H-alpha utilizzabile. Prossima prova: errore iniettato e rollback.

## [2026-11-07] checkpoint | Ripresa della prova di rollback Astro Sky Blender
- Il pulsante OK chiude il riepilogo di Analyze only. Verificata la finestra foreground.tif attiva senza dialoghi. Il rollback si avvia rilanciando lo script QA.

## [2026-11-07] checkpoint | Rollback Astro Sky Blender in Photoshop
- Rollback Photoshop 2025 verificato sugli ID dei livelli di primo livello. Errore iniettato dopo STARLESS e risultato Original top-level IDs intact: true. Prossimo passo: Build on a test copy e verifica dei livelli.

## [2026-11-07] checkpoint | Compositing e Layer Style H-alpha
- Photoshop 2025 ha completato il compositing della 0.1.0. Davide conferma il gruppo e richiede per H-alpha Screen, solo R in Advanced Blending, opacità e riempimento 100% e Blend Clipped Layers as Group attivo. La 0.1.1 imposta e verifica solo R via Photoshop. Da confermare in Layer Style sulla fixture.

## [2026-11-07] checkpoint | Sky Replacement nativo per Astro Sky Blender
- Davide richiede Sky Replacement nativo come gruppo padre di ASTRO SKY BLENDER. Preview 0.2.0 implementa il flusso guidato: eseguire Edit > Sky Replacement con Output to New Layers, selezionare il livello cielo e usare Blend into Sky Replacement. Il plugin riusa la maschera nativa, integra il gruppo astro e nasconde il cielo di riferimento. Prova Photoshop ancora aperta.

## [2026-11-07] checkpoint | STARLESS come sorgente di Sky Replacement
- Il file da fornire a Sky Replacement è starless.tif della stessa cartella dei quattro TIFF. La 0.2.1 lo indica nel pannello, nello script QA e nel collaudo. Importare e selezionare STARLESS nel dialogo nativo prima di Output to New Layers. Importazione manuale nella preview, integrazione Photoshop da collaudare.

## [2026-11-07] checkpoint | Registrazione dello STARLESS dopo Sky Replacement
- Sequenza concordata: importare starless.tif in Sky Replacement per ottenere maschera e fusione native. Poi registrare star.tif sulle stelle del foreground originale, calcolare Similarity o Affine e applicare la stessa trasformazione ai quattro TIFF, STARLESS incluso. Il plugin inserisce il cielo registrato nel gruppo nativo. Flusso completo da verificare in Photoshop.

## [2026-11-07] checkpoint | Proposta per input astro flessibili
- Proposta per input flessibili: H-alpha e Starsoft opzionali e omessi se assenti. Base obbligatoria STARLESS o cielo completo. Nel caso separato registrare da star.tif, nel caso completo dalle stelle dello stesso file. Solo STARLESS richiede geometria gia registrata o allineamento manuale. Solo stelle separate richiedono una base. Il file base alimenta Sky Replacement. La 0.2.1 richiede ancora quattro TIFF.

## [2026-11-07] checkpoint | Modalità blue hour e TIFF opzionali
- Preview 0.3.0: registrazione stellare disattivabile per foreground blue hour. Il plugin salta il rilevamento e usa le coordinate originali con controllo di copertura. Base starless.tif o sky.tif, componenti aggiuntivi opzionali. Dieci test locali passati; collaudo Photoshop aperto.

## [2026-11-07] checkpoint | Pannello Astro Sky Blender con mascotte
- Preview 0.3.1: pannello Photoshop ridisegnato con la mascotte originale fornita da Davide. Tre passaggi per file, allineamento e fusione. Gli indicatori mostrano i TIFF caricati. Anteprima browser e integrità CCX controllate; dieci test locali passati. Resa dei controlli Adobe in Photoshop da verificare.

## [2026-11-09] review | Reel ironico sulla post-produzione

- Esaminato l'export verticale `102_Post(1).mp4` (72,54 s) tramite fotogrammi e sottotitoli. Hook in auto nei primi due secondi, lavorazione fino a circa 1:01, foto a pieno schermo intorno a 1:01–1:03, battuta sul minuto al ritorno in camera e chiusura sull'idea di risultato. Timing della voce e mix audio non valutati.
- Proposta di montaggio da provare: conservare il ritorno in bianco e nero per «se velocizzi il video», comprimere il timelapse a 12–18 secondi scegliendo trasformazioni visibili, riprendere la foto finita sotto l'ultima frase per dare un riferimento concreto al risultato immaginato. Nessun intervento sul video.

## [2026-11-09] checkpoint | Proposta di serate per circoli fotografici

- Recuperati testo concordato e 45 recapiti dalla chat «Thread serio avviato». Preparate 39 email principali per Pavia e Milano e 6 riserve separate, con un destinatario per messaggio. Proposta gratuita in presenza o online, a scelta tra «Inseguendo la luce» e un incontro tecnico. Officina Fotografica di Paderno Dugnano esclusa dalla lista di partenza.
- Aggiunte due cartelle locali al profilo Thunderbird e preparato un archivio EML con i principali in gruppi da cinque. Il trasferimento nella cartella Bozze dell'account resta da fare. Invio manuale a cura di Davide. Nessun messaggio spedito.

## [2026-11-09] checkpoint | Bozze dei circoli caricate in Thunderbird

- Verificati i 39 messaggi principali nella cartella Bozze di info@davideluongo.it. Il passaggio intermedio da un altro account e stato corretto e quella cartella Bozze e tornata a zero. I sei recapiti alternativi restano nella cartella locale RISERVA. Nessuna email inviata.

## [2026-11-11] update | Sample per l'articolo SIGMA 85mm F1.2

- Selezionate tre fotografie tra i quattro file consegnati: ritratto del cane per stacco e transizione del fuoco, fotocamera sul tavolo per la separazione dei piani, dettaglio architettonico per resa delle texture e contrasto.
- Create copie JPEG per il web con lato lungo di 2048 px, lasciando intatti gli originali. I file sono stati inseriti nell'articolo locale `blog/test-sigma-85mm-f1-2-art.html` senza didascalie.
- Il riquadro della prova sulle stelle resta volutamente vuoto: nessuna delle fotografie consegnate documenta quella prova. L'articolo rimane locale e non pubblicato.
- Revisione successiva: `FPL00047` e stata inserita nel riquadro rimasto libero con taglio quadrato 2048 x 2048 px. I due sample affiancati, cane e fotocamera, sono stati uniformati in verticale nel rapporto 2:3 a 1365 x 2048 px. Controllata la resa nel browser locale. Nessuna pubblicazione.

## [2026-11-11] release | Pubblicazione articolo SIGMA 85mm F1.2

- Pubblicato `blog/test-sigma-85mm-f1-2-art.html` su davideluongo.it con i sample approvati, i due affiancati uniformati in rapporto 2:3 e il crop quadrato. Verificato dal vivo il caricamento di tutte le immagini.
- Aggiornati online la pagina Gear, `data/articles.json` e `sitemap.xml`. Il rilascio del sito corrisponde al commit `3b8e0f6` del repository SitoDave-Release; Aruba ha conservato copie di backup dei file sovrascritti.
- Collaudato SiteManager in produzione: `/api/health` risponde 200 con versione 3.0.0; setup-status, contenuti e workshop pubblici rispondono correttamente; le API amministrative rifiutano le richieste anonime con 401. Frontend produttivo e locale risultano allineati. Nessun deploy del backend eseguito, perche non mancavano componenti.

## [2026-11-15] update | Allineamento locale IT/EN e SiteManager

- Uniformati gli endpoint usati dai moduli informazioni e dai pagamenti One-to-One: le pagine italiane e inglesi chiamano ora le route FastAPI condivise `/api/send-info-email`, `/api/create-paypal-order` e `/api/capture-paypal-order`, senza percorsi relativi che finivano sotto `/en/api`.
- Corretti il caricamento del footer di Minorca EN e i residui italiani visibili nelle pagine inglesi Home, Gear, One-to-One, Travel & Hospitality, Thank You e in due articoli SIGMA.
- Il catalogo Page Manager restituisce ora, per ogni entita, le versioni IT/EN realmente presenti e lo stato `complete` o `incomplete`. Il pannello mostra link separati e segnala le traduzioni mancanti invece di esporre un solo URL italiano.
- Restano da tradurre, e sono ora dichiarate mancanti dal backend, le pagine EN di Azzorre 2027, Islanda 2027, The Project e l'articolo SIGMA 85mm F1.2. Foreste Casentinesi usa correttamente il percorso inglese dedicato.
- Verifica locale: 86 test backend/frontend passati, sintassi JavaScript e JSON valide, controllo nel browser su Home EN, Gear EN, One-to-One EN, Travel & Hospitality EN e Thank You EN. Nessuna pubblicazione eseguita.

## [2026-11-15] release | Pubblicazione allineamento italiano e inglese

- Pubblicato su Aruba il commit sito `8bf964f`. Sono ora online le versioni inglesi di Azzorre 2027, Islanda 2027, The Project e dell'articolo SIGMA 85mm F1.2, insieme agli aggiornamenti di Blog, Gear, dati articoli e sitemap bilingue.
- Prima del rilascio la suite completa ha chiuso con 87 test superati; validati anche JavaScript, JSON e XML. Dopo la pubblicazione sono state controllate senza bypass le quattro nuove pagine, le pagine Blog e Gear italiane e inglesi e la sitemap.
- La cache dinamica Aruba è stata cancellata dal pannello e il pannello ha confermato l'operazione.
- SiteManager continua a rispondere in produzione: `/api/health` restituisce HTTP 200, versione 3.0.0 e ambiente `production`; una richiesta anonima al catalogo amministrativo restituisce correttamente 401. Il deploy del backend non è stato eseguito perché le chiavi SSH disponibili sul PC sono state rifiutate dal VPS. La release backend verificata resta quindi quella già attiva, senza dichiarare allineato il nuovo codice locale.

## [2026-11-20] update | ADV Vanguard, Azzorre e calendario 2027

- Integrata localmente una nuova ADV Vanguard Black Friday con video nativo, codice `DAVIRPO2026`, collegamento alla pagina ufficiale Vanguard, chiusura manuale e pianificazione dal 20 novembre al 1° dicembre 2026. Il frontend e SiteManager gestiscono anche attivazione, disattivazione, scadenza e conteggi; la suite era arrivata a 88 test superati prima degli ultimi aggiornamenti editoriali.
- Aggiornata la pagina Azzorre IT/EN con date 27 giugno–10 luglio 2027, tre isole confermate (São Miguel, Pico e Terceira), quota €3.350 e gruppo di 4 partecipanti più Davide. Allineati programma, home, dati strutturati, catalogo contenuti e Page Manager.
- Spostato il workshop Cinque Terre dal 13–14 marzo al 20–21 marzo 2027 nelle home IT/EN e nelle note operative correnti. Le righe storiche precedenti nel log restano invariate.
- Ottimizzato il caricamento della hero nelle home IT/EN: il vecchio poster AI è stato sostituito dal primo fotogramma reale del timelapse (54 KB), precaricato insieme al video. La pagina locale è stata riaperta in Chrome per la revisione.
- Le modifiche editoriali e il pacchetto completo non sono ancora stati pubblicati online, in attesa dell'approvazione finale di Davide.

## [2026-11-20] fix | Partita IVA nei footer

- Verificata sul documento Aruba Fatturazione Elettronica la Partita IVA corretta di Davide Luongo: `IT03024030185`.
- Sostituito il precedente numero errato in tutte le pagine italiane e inglesi e nel template backend. Aggiunto il prefisso `IT` anche ai footer che riportavano soltanto il numero.
- Controllati 44 file HTML con footer: tutti riportano `IT03024030185` e nessuno conserva il vecchio valore. Suite completa: 88 test superati.
- Modifica registrata nel repository, non ancora pubblicata su Aruba.

## [2026-11-23] release | Pubblicazione frontend e backend `8eb2319`

- Installata sul VPS la release backend `8eb2319` in `/srv/sitemanager/releases/8eb2319`. Prima del cambio release è stato salvato il database in `/srv/sitemanager/shared/backups/pre-8eb2319-20261120-182517`; la release precedente resta disponibile in `/srv/sitemanager/releases/5e5842d`.
- Verificati in produzione `sitemanager` e Nginx attivi. `/api/health` risponde HTTP 200 con versione 3.0.0 e ambiente `production`; l'endpoint pubblico ADV restituisce Vanguard Black Friday attiva, codice `DAVIRPO2026`, video nativo e scadenza 1° dicembre 2026.
- Ruotata la credenziale amministrativa del VPS dopo il deploy; il nuovo valore è conservato soltanto nel file protetto locale dedicato e non viene riportato nel Second Brain.
- Pubblicato su Aruba il frontend del commit `8eb2319` con sovrascrittura dei file esistenti. Online risultano la nuova home italiana, Azzorre 2027 a €3.350 per 4 partecipanti più Davide, Cinque Terre 20–21 marzo 2027, il video Vanguard e la Partita IVA `IT03024030185`.
- La cache dinamica HiSpeed è stata cancellata dal pannello Aruba, che ha confermato l'operazione. Controlli HTTPS: home IT, home EN, Azzorre, video ADV, script ADV e API pubblica rispondono HTTP 200.
- Rimossi dal File Manager l'archivio di rilascio e la cartella temporanea generata durante l'estrazione. La radice pubblica conserva soltanto i file attivi e i backup Aruba già esistenti.

## [2026-11-23] feature / sito locale | Portfolio Wedding bilingue e collegamento dalla homepage

- Selezionate 10 fotografie dal matrimonio di Marica e Gianluca in `M:\MatrimonioMaricaGian`, evitando duplicati della stessa scena tra colore e bianco e nero: 6 immagini a colori e 4 in bianco e nero.
- Esportate copie web con lato lungo massimo 2048 px in `assets/wedding/`; gli originali non sono stati modificati.
- Create le pagine locali `wedding.html` e `en/wedding.html`, con racconto editoriale, galleria responsive, metadati SEO bilingui e CTA verso il modulo informazioni esistente. Nessun prezzo o pacchetto è indicato.
- La card Wedding nelle home IT/EN non è più `Coming Soon`: immagine, titolo e pulsante portano alla pagina dedicata. Come copertina è stato usato il ritratto orizzontale degli sposi a bordo piscina.
- Verifica locale eseguita su desktop e viewport mobile: 10 immagini caricate, nessun overflow orizzontale, versione inglese senza residui italiani, CTA collegata al soggetto `Servizio Fotografico Wedding`. I 7 test mirati di parità bilingue e asset di rilascio risultano superati.
- Il solo errore console osservato in locale proviene da CookieYes, che rifiuta l'host `127.0.0.1`; non riguarda il codice della pagina. Nessuna pubblicazione su Aruba eseguita.

## [2026-11-24] release | Pubblicazione portfolio Wedding bilingue

- Pubblicate su Aruba le pagine `wedding.html` e `en/wedding.html`, le 10 fotografie ottimizzate e le card Wedding aggiornate nelle home italiana e inglese.
- Prima della sovrascrittura sono state create copie di backup delle due home nel File Manager Aruba. Il pacchetto pubblicato ha SHA-256 `1D2A8468834DD97436B44A56F7C89785C56F81A7B67C7E41E8A64E391887E5AA`.
- Corretta e pubblicata anche la traduzione del modulo informazioni nella pagina Wedding inglese, mantenendo nascosto l'indirizzo destinatario nel testo introduttivo.
- La cache dinamica HiSpeed è stata cancellata e il pannello Aruba ha confermato l'operazione.
- Verifica live senza parametri di bypass: entrambe le home espongono tre collegamenti alla rispettiva pagina Wedding; le pagine Wedding IT/EN caricano 10 immagini e il modulo inglese mostra titolo, testo e campi tradotti. I 7 test mirati di parità bilingue e asset risultano superati.
- Commit sito: `db62ec4` per il portfolio e `e11ef88` per la correzione finale del modulo inglese.

## [2026-11-28] docs | Verifica retroattiva sito e Second Brain

- Confrontati il registro e le schede operative con la cronologia del sito fino a `e11ef88`. Il registro copre già il ritiro di Conero, il recupero password via email, gli articoli SIGMA, i rilasci bilingui, l’ADV Vanguard, la partita IVA e il portfolio Wedding.
- Aggiornate le schede operative con la pubblicazione di Azzorre e del calendario 2027 e con i riferimenti alle pagine Wedding. Gli stati di pubblicazione derivano dalle verifiche registrate durante i rilasci.

### 2026-12-13 — Rilascio workshop 2027, landing e Timelapsing

Preparato e inviato a GitHub SitoDave-Release il commit 7bbcb83. Comprende home IT/EN, calendario e pagine workshop 2027, landing Workshop e Viaggi, Timelapsing e modifiche al backend di prenotazione. Pacchetti frontend e backend e registro di ripresa salvati localmente. Controllo sintattico superato per entrambi i JavaScript dei workshop. Accesso SSH diretto al VPS da completare. Consultare il registro locale per l’esito di pubblicazione su Aruba.

Frontend estratto su Aruba e cache svuotata. Tutti i 52 file del pacchetto corrispondono alle risposte pubbliche. Le 13 pagine sostituite hanno un backup locale. Le rimozioni dei media sono registrate nel repository; quelle sull’hosting restano da applicare. Il pacchetto backend e la procedura di rilascio sono già sul VPS e l’impronta del pacchetto è stata verificata. L’attivazione richiede la password sudo dell’utente amministrativo.

### 2026-12-13 — Correzioni Cinque Terre e Timelapsing

Ricostruita in locale la pagina Cinque Terre con date 20–21 marzo 2027, quota €349, Mauro Boccali e quattro foto. Tolto il segnaposto anche dalle home IT/EN. Il programma dettagliato non è stato recuperato dalla cartella disponibile. Reso cliccabile il video della scheda Timelapsing su entrambe le home, con collegamento alla pagina del progetto.

Pubblicato su Aruba il frontend 896e868, già su GitHub. Salvato il backup delle tre pagine sostituite. Verificata la corrispondenza dei sette file pubblici al pacchetto di rilascio, oltre alla landing /workshop-e-viaggi.html e al link verso Cinque Terre.

Attivazione del backend in attesa di autenticazione sudo. Il pacchetto sul VPS è pronto. Il percorso di recupero delle credenziali iniziali è documentato nel report SiteManager del 6 novembre. Nessuna credenziale copiata nel log.

SiteManager risponde su /api/health. Corretto il controllo della procedura di rilascio, che usava /health, e adeguata l’estrazione agli strumenti presenti sul VPS. Pacchetto verificato; nuova attivazione in attesa di sudo.

Backend 7bbcb83 attivato sul VPS nella release 7bbcb83-v2. Verificati puntamento, servizio attivo e status ok su /api/health via HTTPS in produzione. Nessuna transazione reale eseguita.

Collaudo produzione: Aruba SMTP ha accettato una mail di prova inviata dal servizio SiteManager alla casella del sito alle 11:39 CET. PayPal impostato in sandbox ma privo di credenziali; nessun ordine PayPal aperto o catturato. Il collaudo end-to-end richiede le credenziali sandbox.

Confronto PayPal: il file di configurazione attivo del VPS risale al 9 novembre e non è stato sovrascritto dal rilascio di dicembre. La mail di prova è stata ricevuta da Davide; inviata soltanto alla casella del sito.

Controllo pubblico prenotazioni workshop 2027: configurazione PayPal restituisce HTTP 503. Le richieste di informazioni restano distinte dalle prenotazioni con pagamento e conferma del posto.

Indicato il percorso ufficiale PayPal Developer → Apps & Credentials → Sandbox → app REST per recuperare Client ID e Secret. Nessuna credenziale raccolta; collaudo ancora in attesa.

Controllo delle tracce storiche PayPal: la wiki distingue il sandbox del backend FastAPI dal checkout PHP Live delle vecchie landing. Nessuna credenziale sandbox recuperata dai file locali esaminati. Configurazione VPS invariata.

Letto il file locale fornito da Davide senza esporre le chiavi. PayPal Sandbox ha rifiutato la verifica OAuth. Configurazione del VPS invariata; verificare che entrambe le credenziali appartengano all’app nella scheda Sandbox.

Controprova sull’endpoint OAuth PayPal Sandbox: HTTP 401 invalid_client anche dopo l’aggiornamento del file. Il prefisso del Client ID coincide ancora con l’app precedentemente osservata nella scheda Live. Nessun valore riportato; VPS invariato.

PayPal Sandbox: OAuth riuscito e configurazione attivata sul VPS. PayPal ha accettato tre ordini di prova Val d’Orcia da 50, 324 e 449 EUR, con link di approvazione e senza cattura. L’endpoint checkout risponde 200 su SiteManager e 404 sul dominio pubblico del sito. Nessun checkout live attivato.

Creato con il codice backend un ordine PayPal Sandbox da 50 EUR per Val d’Orcia, su database isolato e posti fittizi. Totale 324 EUR e saldo 274 EUR verificati. In attesa dell’approvazione dell’acquirente di prova. Verificato anche il preflight: l’origine del sito pubblico non è ancora abilitata dal VPS.

Preparato in locale il collegamento checkout tra sito e VPS, con abilitazione del pulsante soltanto per Live e workshop attivo con disponibilità. Verifica endpoint: le schede workshop 2027 interrogate restituiscono 404 sul VPS. Restano da configurare credenziali Live, origine del sito e capienza del workshop da aprire.

Creati e verificati sul VPS gli otto workshop nazionali 2027, in bozza, con capienza e disponibilità di 8 posti ciascuno. Val d’Orcia 449 EUR, altri workshop 349 EUR. Nessuna vendita aperta. In attesa delle nuove credenziali Live.

Predisposto lo stesso checkout per i sei workshop 2027 che hanno già un modulo: apertura solo quando PayPal è Live e l’evento è attivo con disponibilità. Piemonte e Dardagna/Lago Santo hanno pagine Coming Soon. Chiavi Live non ancora presenti; nessuna vendita aperta.

Pervenuto il file locale per PayPal Live. OAuth di produzione ha restituito HTTP 401; nessuna chiave riportata, nessun ordine creato e nessun cambio della configurazione VPS.

Credenziali PayPal Live accettate con OAuth HTTP 200. Rilasciato c70415a sul VPS e sul sito, con file JavaScript verificati. Il tentativo Live ha ripristinato Sandbox perché manca il webhook obbligatorio. Trovato un caso da collaudare: la notifica di cattura può marcare una prenotazione pagata prima dell’aggiornamento dei posti e dell’invio dell’email. Workshop in bozza, nessun addebito Live.

Release b34ed5d attiva in Sandbox sul VPS. Test isolati superati: webhook prima della risposta, duplicati, un solo posto per conferma, coda email senza doppioni, nessuna cattura con posti esauriti. L’ordine PayPal Sandbox effettivo è CREATED e deve essere approvato da un account compratore di prova prima della cattura e dell’invio delle due email. Live ancora chiuso.

Collaudo PayPal Sandbox riuscito: caparra di 50 EUR acquisita, prenotazione confermata, posti di prova 2 → 1 e due email accettate da Aruba SMTP. Webhook Live registrato; HTTPS e preflight verificati. Aperte le prenotazioni per sei workshop con 8 posti ciascuno; Piemonte e Dardagna/Lago Santo restano in bozza. Nessun addebito reale di prova.

Controverifica pubblica: landing HTTP 200, checkout Live in EUR, sei workshop attivi con 8 posti ciascuno, Piemonte e Dardagna/Lago Santo ancora in bozza.

### 2026-12-14 — ADV Natale con Vanguard

Pubblicato sulla home italiana il popup Natale con Vanguard tramite SiteManager, con video /assets/adv/vanguard-natale-2026.mp4 e pulsante verso https://www.vanguardworld.it/. Campagna dal 14 dicembre 2026 al 7 gennaio 2027 incluso, fuso Europe/Rome. Verificati in produzione riproduzione, chiusura e destinazione. Video nel commit 94efbb4 di SitoDave-Release.

### 2026-12-15 — Islanda 2027: foche lungo la costa

Aggiornate localmente le pagine IT/EN. Rimossi i riferimenti alle balene e la relativa uscita dalle inclusioni. Inserita la fotografia IMG01623 ottimizzata (1365 × 2048) e descritta la possibilità di osservare e fotografare le foche dalla riva. Modifica del sito in attesa di pubblicazione.

### 2026-12-15 — PDF regalo nella landing social

Aggiunto in locale il pulsante Riscuoti il tuo regalo prima della lista dei workshop nella landing workshop-e-viaggi.html. Download diretto di Oltre il filtro, PDF originale allegato da Davide. Verificati collegamento, ordine del pulsante e identità del file. Pubblicazione sito in attesa.

Pubblicati su Aruba la landing social con il PDF regalo e Islanda 2027 in italiano e inglese con la foto della foca, come da commit 4bfa88a. Cache svuotata, backup locale delle tre pagine e tutti e cinque i file verificati online rispetto al pacchetto di rilascio.

### 2026-12-17 — Behind the Shot: Call for Geminids

Aggiornate localmente le home IT/EN con la foto di Pietra Parcellara, il racconto degli imprevisti e i dati di scatto. Layout mobile con titolo e didascalia, foto quadrata e schede tecniche in quest’ordine. Desktop a due colonne. Pubblicazione in attesa.

Pubblicato su Aruba il commit sito a154c2a. Cache svuotata. Verificato nel browser a 390 px su entrambe le home che la foto si carichi e compaia fra la didascalia e le schede tecniche.

### 2026-12-18 · Download della guida «Oltre il filtro»
- Modifica collaudata in locale in `L:\Sito_Dave_Opt`: il pulsante regalo della landing pubblica punterà al download del SiteManager. In anteprima locale il pulsante conserva il PDF statico.
- Insights e il PDF settimanale mostrano le richieste di download e i visitatori unici stimati per giorno. Il conteggio esclude richieste parziali, prefetch dichiarati e bot riconoscibili. L'identificativo giornaliero è pseudonimizzato. La stessa persona può ricomparire in giorni diversi.
- Test con database temporaneo: PDF originale restituito come allegato, due richieste dello stesso browser nello stesso giorno contate come due download e un visitatore stimato, esclusioni e filtri temporali verificati.
- Pubblicazione da eseguire: aggiornare e verificare prima il SiteManager sul VPS, poi pubblicare il nuovo link della landing su Aruba. Le richieste al vecchio PDF statico possono essere presenti nel Report Documenti di Aruba se il servizio Statistiche era attivo. Il pannello non ha risposto al controllo e non è stato importato alcun dato storico.

### 2026-12-18 · Ripristino del conteggio visite in Insights
- Il tracker pubblico inviava le visite a `/api/analytics/track` su Aruba, dove una richiesta con corpo vuoto ha restituito HTTP 404. SiteManager ha risposto HTTP 422 alla stessa richiesta incompleta e ha accettato le richieste preliminari da entrambi i domini pubblici. Nessuna visita di test inviata in produzione.
- Correzione in locale: il tracker usa SiteManager dai domini pubblici e viene caricato dallo script CookieYes comune alle pagine pubbliche, inclusa la landing. Registra una sola visualizzazione per caricamento con la categoria analytics accettata. Verificati instradamento, consenso, deduplicazione e ripiego da beacon a fetch.
- Pubblicazione e verifica su Insights ancora da eseguire. Le visite perse non si ricavano dal database di SiteManager; eventuali dati Aruba sono da verificare a parte.

### 2026-12-18 · Editor visuale SiteManager, prima parte locale
- Il catalogo esistente conserva i filtri per articoli, workshop, viaggi e istituzionali. Aggiunto accesso all’editor dei testi per ogni versione HTML esistente IT/EN. Il salvataggio modifica i blocchi di testo semplice e conserva HTML, immagini, script e moduli circostanti. Un controllo della revisione rifiuta i salvataggi su copie superate.
- Valido per la copia locale di SiteManager. API, salvataggio su file temporaneo, escaping, conservazione dell’HTML e conflitti verificati. Interfaccia browser e pubblicazione Aruba ancora da collaudare.
- Il generatore articoli imposta canonical, descrizione, Open Graph e dati BlogPosting. Restano da implementare il flusso completo di creazione e rimozione per viaggi e workshop, l’allineamento dei riferimenti pubblici, metadata coerenti sulle modifiche visuali e la pubblicazione su Aruba con ripristino.

### 2026-12-18 · Insights per categoria e per pagina
- SiteManager mostra la distribuzione delle visualizzazioni tra articoli, workshop, viaggi e altre pagine. Il filtro del dettaglio usa lo stesso periodo del riepilogo. Ogni pagina vista mostra titolo, URL, visualizzazioni, unici stimati, quota del traffico e visualizzazioni per sorgente.
- Le varianti con `index.html` e slash finale sono riunite. Le versioni italiana e inglese restano consultabili per singolo indirizzo. I dati sono ricavati dalle visite già registrate, senza nuovi tracker.
- Il PDF settimanale include i totali per categoria e mostra le visualizzazioni effettive nella classifica pagine. Test locale con database temporaneo superato per periodi, classificazione, sorgenti, alias e PDF. Verifica browser e pubblicazione ancora da eseguire.

### 2026-12-18 · Pubblicazione Insights e tracciamento
- Commit sito `028ec4a` su GitHub e attivo su SiteManager. Rilascio VPS costruito dalla release attiva `b34ed5d`, conservata per ripristino. Health HTTPS, dashboard, JavaScript e servizio di aggregazione sul database di produzione verificati. L’editor visuale è fuori da questo rilascio.
- Su Aruba pubblicati e confrontati col commit i cinque file di tracciamento e landing. Le copie dei quattro file già presenti sono nella cartella locale temporanea `aruba-before-028ec4a`. Home IT ed EN caricano lo script comune e il PDF regalo risponde dal VPS.
- Una singola visita tecnica etichettata `verifica_rilascio` è arrivata al database via endpoint pubblico. Il browser di collaudo ha caricato il tracker e il nuovo link del PDF, ma il pannello CookieYes non si è aperto in quella sessione. L’acquisizione tramite consenso reale dal browser resta da verificare. Nessuna importazione storica eseguita.

### 2026-12-18 · Iscrizioni Excel e richieste per workshop
- Corretto in locale il catalogo Excel di SiteManager, che leggeva soltanto una lista con Foreste Casentinesi. Ora legge gli eventi nazionali dal database, comprese le bozze, e conserva la scheda storica. I viaggi internazionali restano fuori.
- Ogni scheda e il relativo Excel mostrano le richieste di informazioni già archiviate nel CRM per quell’evento, con data, mittente, oggetto e testo. Il modulo salva nel CRM prima dell’invio SMTP. I messaggi inviati fuori dal modulo tramite mailto o dalla casella non sono presenti nel CRM.
- Verificati con dati fittizi elenco eventi, isolamento tra workshop e generazione Excel con protezione dalle formule. Pubblicazione e verifica browser ancora da eseguire.

### 2026-12-18 · Pubblicazione iscrizioni Excel e richieste workshop
- Rilascio mirato `7089b5c` pubblicato su GitHub e su SiteManager, con `028ec4a` conservata sul VPS per ripristino.
- Verificati salute HTTPS, interfaccia servita, nove workshop nel catalogo e generazione di ogni Excel con scheda Richieste informazioni coerente con i messaggi mostrati in SiteManager. API partecipanti e download rispondono 401 senza sessione. Nessun dato personale copiato nella nota.

### 2026-12-27 · Bonifica locale ReverseFrame
- Aggiornata la copia web dentro ReverseFrame_Container. La configurazione Apache del sito protegge il container e la CSP di ReverseFrame limita script, mappe, font e richieste alle origini necessarie. Restano noindex e accesso diretto senza login.
- Chiave Google Maps in memoria per la pagina aperta, con rimozione dell'eventuale valore persistito in precedenza. Rendering delle schede con nodi e testo, validazione coordinate Nominatim e service worker limitato agli URL pubblici predefiniti del tool.
- jsPDF aggiornato a 4.2.1 dal registro npm con verifica d'integrità. Corretto il troncamento dei testi lunghi nel PDF. Verificati sintassi JS, file della cache, esclusione delle URL non previste e generazione PDF di prova.
- Nessuna pubblicazione. Prima del rilascio verificare header effettivi Aruba, mappe con chiave Google abilitata, PDF completo e modalità offline nel browser.

### 2026-12-27 · ReverseFrame, preparazione del collaudo Aruba
- Pacchetto statico verificato con 41 file, incluso .htaccess. L’indirizzo definitivo rispondeva 404 al controllo. Il pacchetto resta locale.
- Per collaudare la vista satellitare serve una chiave browser Google Maps JavaScript API abilitata per il dominio. Nessuna chiave inclusa nel pacchetto. Pubblicazione subordinata al collaudo di satellite, PDF e offline.

### 2026-12-28 · ReverseFrame senza Google Maps
- Sostituito Google Maps con il livello Foto aeree OpenAerialMap, sovrapposto a OpenStreetMap a partire dallo zoom 14. Aggiornati URL di navigazione del PDF, CSP e cache della PWA. Nessuna chiave richiesta.
- Verificati accensione e spegnimento del livello, risposta del fornitore in una zona coperta e assenza di foto nella tessera di prova vicino a Lerici. Verificati in locale il recupero HTML dalla cache e l'export PDF completo con tessere non disponibili.
- Pacchetto statico aggiornato e verificato. Restano collaudo nel browser su Aruba e pubblicazione via link diretto.

### 2026-12-28 · ReverseFrame pubblicato su Aruba
- URL definitivo https://www.davideluongo.it/ReverseFrame/ verificato in HTTPS con noindex e CSP. Nessun riferimento nel menu o nella sitemap aggiunto. Copia di collaudo spostata in area privata e non raggiungibile al vecchio URL. Lo ZIP statico di caricamento resta nella radice e non contiene patch, chiavi o istruzioni interne.
- Collaudo browser Aruba a Freetown: sei tessere OpenAerialMap caricate e PDF scaricato e verificato come PDF valido. Tutti i 36 URL della cache rispondono con i contenuti attesi sul link definitivo. Fallback senza rete verificato in locale con interruzione simulata, senza disconnessione effettiva del browser Aruba.

### 2026-12-29 · ReverseFrame, selezione guidata dalla mappa
- Solo locale: Scegli sulla mappa apre direttamente il planner con A attivo. Il campo A consente di cercare una zona e centrare la mappa. Il clic sul punto di ripresa A passa a B, con guida persistente sul significato dei punti.
- Verificati sintassi JavaScript e flusso A → B con test locale simulato. Aggiornata la versione della cache PWA. Aruba invariata.

### 2026-12-29 · ReverseFrame, modalità Giorno e Notte
- Aggiunto solo in locale il selettore Giorno/Notte. Giorno usa il Sole per anteprima, direzione, allineamenti e PDF. Nasconde filtri lunari e livelli stellari, senza alterarne le impostazioni. Notte ripristina il soggetto precedente.
- Verificati sintassi JS, ricerca di un allineamento solare reale, esclusione del Sole sotto l’orizzonte e indipendenza dai filtri notturni. Test completo nel browser e pubblicazione non eseguiti. Aggiornata la versione della cache PWA.

### 2026-12-29 · ReverseFrame, classe Bortle e luci notturne
- In Notte il riquadro di scatto permette di annotare manualmente la classe Bortle da 1 a 9 per il punto A. La classe è mantenuta durante la sessione per singole coordinate e riportata nel PDF notturno. Nessuna conversione automatica dalle luci al suolo alla qualità del cielo.
- Il toggle Luci notturne sovrappone NASA Black Marble 2016, con attribuzione e limite di zoom nativo del servizio. Il livello si disattiva passando a Giorno. Aggiornate CSP e versione della cache PWA.
- Verificati sintassi JS, accensione e spegnimento simulati, separazione delle classi per coordinate e una tessera PNG NASA vicino a Lerici. Modifica solo locale e browser non ancora collaudato.

### 2026-12-29 · ReverseFrame, segnalazioni e proposte
- Aggiunta in locale una sezione espandibile in fondo a ReverseFrame. Prepara una bozza nel client di posta per info@davideluongo.it con oggetto Reverse Frame Ticket, tipo di richiesta e messaggio.
- Riportato il 10% di sconto su tutti i workshop nazionali e, per i viaggi internazionali, sul solo compenso fotografico. Aggiornata la versione della cache PWA.
- Verificati destinatario, oggetto, codifica del messaggio e le due categorie. Nessun invio di prova o pubblicazione.

### 2026-12-29 · ReverseFrame, Panorama Via Lattea
- Aggiunta in locale la modalità Panorama all'avvio, con il solo punto A, ricerca zona, mappa e rotazione della proiezione cilindrica tramite trascinamento o azimut.
- Ampiezze 180°, 270° e 360°. Arco estivo e invernale disponibili sempre, doppio arco solo a 360°. Calcolo del piano galattico in coordinate equatoriali J2000 e proiezione all'ora locale scelta, con indicazione se manca il buio astronomico.
- Stima separata dei pannelli cielo e foreground per focale, formato, orientamento, copertura verticale e sovrapposizione (40% predefinito). La cucitura del 360° conserva sovrapposizione tra primo e ultimo pannello.
- Verificati sintassi, centro e anticentro galattico, copertura e chiusura dell'anello, risposta a focale e overlap. Anteprima geometrica senza collaudo browser in questo turno. Cache PWA aggiornata. Aruba invariata.

### 2026-12-29 · ReverseFrame Panorama pubblicato
- Pubblicati su Aruba Panorama Via Lattea e gli aggiornamenti locali precedenti di ReverseFrame allo stesso link diretto. Verificati in produzione i file serviti, noindex e CSP.
- Collaudo browser: avvio con A, doppio arco a 360°, disabilitazione del doppio arco a 180° e aggiornamento del conteggio pannelli.

### 2026-12-29 · ReverseFrame, Sky Composer per Panorama
- Il Panorama locale ora proietta la stessa mappa stellare NASA dello Sky Composer in vista cilindrica a 180°, 270° e 360°, calcolata per punto A, azimut e orario. La traccia estiva/invernale resta come guida disattivabile e come ripiego se non si carica la texture.
- Verificati sintassi, campionamento delle texture su tutti i FOV, rotazione e riuso del buffer con un test simulato. Aggiornata cache PWA. Aruba invariata, resa browser ancora da verificare.

### 2026-12-29 · ReverseFrame, stima Bortle automatica
- Sostituito in locale l'inserimento manuale con stima automatica per coordinate del punto A. SiteManager calcola SQM e fascia Bortle dal modello Sky Brightness 2025 di Jurij Stare. Il PDF riporta la stima se disponibile.
- Chiave richiesta dal fornitore e prevista esclusivamente lato server in LIGHT_POLLUTION_MAP_API_KEY. Verificati con risposte simulate classi, assenza dati, credenziale assente e ordine delle coordinate. Collaudo reale e pubblicazione in attesa della chiave.

### 2026-12-29 · ReverseFrame, meteo per le finestre di scatto
- Aggiunta in locale la sezione Meteo ai risultati diurni e notturni. Usa il punto A e mostra le previsioni orarie per le finestre future entro 15 giorni da quando si pianifica, con invito a ricontrollarle prima di partire.
- Verificati soglia dei 15 giorni, assenza di richieste fuori orizzonte e risposta di 384 ore del servizio. Open-Meteo gratuito limitato alla prova locale. Per la produzione serve una fonte abilitata. Aggiornata la cache PWA.

### 2026-12-29 · ReverseFrame, riquadri meteo
- Le finestre entro 15 giorni mostrano data e icona in una griglia adattabile allo schermo. Orario e dettagli meteo restano nella descrizione dell'icona e nel tooltip. Verificati sintassi, formato della data e file serviti in locale. Cache PWA aggiornata.

### 2026-12-29 · ReverseFrame, link Bortle sul punto A
- Il link alla Light Pollution Map si aggiorna con latitudine e longitudine di A e apre la mappa centrata sul punto a zoom 12. Controllato il formato usato dalla mappa pubblica e verificata la generazione del link con due coordinate. Cache PWA aggiornata in locale.

### 2026-12-29 · ReverseFrame, terreno sotto l’arco galattico
- Il Panorama riusa i dati altimetrici dello Sky Composer e proietta il profilo del terreno sotto il cielo. La guida galattica si interrompe dietro il rilievo. In assenza di dati, resta l’orizzonte geometrico con uno stato esplicito.
- Verificati sintassi, profilo altimetrico di Maramozza e continuità a 360° con un test simulato. Cache PWA aggiornata in locale.

### 2026-12-29 · ReverseFrame, direzione A–B del Panorama
- Il Panorama ora usa A come punto di osservazione e B come direzione, con ricerca prima di aprire il planner e marker modificabili sulla mappa. Il segmento A–B centra l’inquadratura. Ruotando l’anteprima si aggiorna anche B e il cambio di arco conserva la direzione scelta.
- Verificati sintassi, punti coincidenti, direzione e rotazione con un test simulato. Cache PWA aggiornata in locale.

### 2026-12-29 · ReverseFrame, comandi A–B coerenti
- Il Panorama riprende da Allineamento i campi Fotocamera e Direzione / paesaggio, il pulsante Aggiorna e i marker A e B. I punti sono modificabili dalla mappa e dai campi. Verificati sintassi, collegamento dei campi e aggiornamento di B in un test simulato. Modifica locale.

### 2026-12-29 · ReverseFrame, H-alpha nel Panorama
- Aggiunto il livello H-alpha Finkbeiner allo Sky Composer panoramico, con interruttore e intensità regolabile. La proiezione segue punto A, direzione e orario ed è disegnata dietro al terreno.
- Verificati sintassi, proiezioni a 180°, 270° e 360°, opacità e mantenimento del rendering in Allineamento con test simulati. Modifica locale.

### 2026-12-29 · ReverseFrame, rendering del cielo panoramico
- Il Panorama usa lo stesso renderer WebGL di Allineamento per cielo e H-alpha in un unico passaggio, conservando la proiezione cilindrica e il ripiego su CPU. La tela viene ridimensionata solo se cambiano le dimensioni effettive.
- Verificati sintassi, attesa delle texture, ripiego, impostazioni a 180°, 270° e 360° e intensità H-alpha con un test simulato. Compilazione shader nel browser e prestazioni sul dispositivo da misurare. Modifica locale.

### 2026-12-29 · ReverseFrame, date italiane e arco sperimentale
- Allineamento e Panorama accettano GG/MM/AAAA e HH:MM a 24 ore indipendentemente dalla lingua del browser. La data di partenza della ricerca usa lo stesso ordine. Il menu mostra Arco Via Lattea (sperimentale).
- Verificati sintassi, conversioni, data bisestile, date non valide, orario a 24 ore e cambio ora legale. Modifica locale.

### 2026-12-29 · ReverseFrame, aggiornamento su Aruba
- Pubblicati sul link diretto i formati italiani, la dicitura Arco Via Lattea (sperimentale) e gli aggiornamenti cumulativi del Panorama. Salvata copia dei file pubblici sostituiti prima del rilascio.
- Verificati HTTPS, noindex, integrità dei dieci file e apertura dell’arco con H-alpha, terreno e doppio arco a 360° nel browser. Il meteo resta limitato all’anteprima locale in attesa di una fonte per la produzione.

### 2026-12-29 · ReverseFrame, planner condiviso per Arco e Allineamento
- Arco usa il pannello di Allineamento: mappa A/B, impostazioni della fotocamera, Sky Composer, ricerca con finestre, meteo ed export PDF. Restano nel pannello le opzioni specifiche per arco, ampiezza e griglia dei pannelli.
- La ricerca dell’arco usa centro o anticentro galattico come riferimento. Per doppio arco, seleziona il migliore dei due risultati per giorno. In browser locale verificati apertura condivisa, risultati, profilo altimetrico e doppio arco. Sintassi verificata dopo l’aggiunta della griglia e dell’inclinazione alla vista.
- Le icone meteo compaiono solo quando ci sono finestre entro 15 giorni e una fonte meteo disponibile. Open-Meteo è abilitato solo nell’anteprima locale. La fonte per il sito pubblico resta da configurare. Modifica non pubblicata.

### 2026-12-29 · ReverseFrame, meteo pubblico su Aruba
- Attivati i riquadri meteo in produzione tramite API sullo stesso dominio e Visual Crossing senza chiave. Il backend conserva le risposte per 30 minuti, limita le richieste a monte e non inoltra l’IP dei visitatori. Fonte attribuita nei riquadri.
- Usa i dati orari disponibili e quelli giornalieri per il resto dell’orizzonte di 15 giorni, con etichetta distinta. Verificati dal browser pubblico 15 riquadri, tooltip orario e giornaliero e avviso di ricontrollo. Verificati inoltre rifiuto delle coordinate non valide e aggiornamento della cache PWA.
- Rilascio mirato al meteo, con copie dei due file pubblici sostituiti. Il planner unificato resta nella copia locale.
