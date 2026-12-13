---
title: Workshop e photo tour
type: area
status: active
updated: 2026-11-28
summary: Area che raccoglie l'offerta formativa, i workshop sul campo, i photo tour e la mentorship One-to-One.
tags:
  - workshops
  - photo-tours
  - mentorship
  - business
---

# Workshop e photo tour

## Progetto Timelapsing

La scheda Neewer mostra il file originale fornito da Davide, senza maschera o ritaglio.

Creata in locale la pagina `timelapsing.html`, collegata dalla scheda della home italiana. Include il video del Nivolet, il racconto in prima persona, il corredo con scontorni Syrp, Sirui e SHARGE e i quattro loghi ufficiali dei software. Il pulsante apre una mail a `info@davideluongo.it` con oggetto `timelapse course`. Resta da completare la foto del Neewer senza gli accessori.

## Landing Workshop e viaggi

La fascia d’apertura usa la panoramica scelta da Davide, in una copia JPEG da 1920 px. Una sfumatura dietro al titolo lascia visibile la fotografia e migliora la leggibilità.

Uniformato in locale il caricamento CookieYes sulle 54 pagine pubbliche IT/EN. La landing include anche il comando per riaprire le preferenze. La persistenza della scelta è gestita da CookieYes e va verificata sul dominio configurato dopo il rilascio.

Le schede Maven Filters, H&Y Filters, BrightinStar, Vanguard e RCE Foto usano le immagini fornite da Davide per la sezione sconti.

In fondo alla landing locale è stata aggiunta una sezione con quattro link affiliati (Move Shoot Move, Maven, H&Y e BrightinStar) e i codici Vanguard e RCE Foto già presenti sul sito. Le immagini riusano gli asset locali a scopo illustrativo. La pagina resta in anteprima.

La pagina locale `workshop-e-viaggi.html` ha il titolo «Scegli la tua prossima avventura!» e riunisce nove workshop 2027, quattro viaggi e la Nuova Zelanda sotto «Progetti 2028». I titoli aprono le schede nella stessa tab. Ogni pulsante informazioni apre una mail con l’oggetto dell’evento e il pulsante finale porta al One-to-One sul campo. Le quote dei workshop 2027 restano da definire.

## Calendario 2027 Rev.A in preparazione

Aggiornamento locale: ritirato Alpi 2027, sostituito da Friuli il 25–26 settembre a €349, senza appuntamento a novembre. Adattati dal 2026 i programmi Friuli e Dardagna–Doccione. Home IT/EN, landing bio e Page Manager aggiornati a otto appuntamenti. Piemonte, Cinque Terre e Dardagna–Lago Santo sono in anteprima Coming soon con contatto informazioni.

Lerici e Tellaro: adattato il cronoprogramma del 2026 alla scheda locale del 27–28 febbraio 2027. Incluse le sessioni sul mare, tramonto, alba da San Terenzo, star trail facoltativo e revisione in Camera Raw o Lightroom.

Lerici e Tellaro: inserite nella pagina locale quattro immagini pubbliche dei post Instagram indicati da Davide. Per il primo carosello è stata usata l’anteprima esposta da Instagram; l’indice esatto non è verificabile dai metadati pubblici.

Rocca Calascio: aggiornate quattro fotografie e riscritta l’anteprima attorno a un unico spot, dal tramonto alla sessione di astrofotografia prevista con meteo favorevole. Quota €349.

I moduli di prenotazione dei nove workshop richiedono nome, cognome, email e telefono. L’API PayPal verifica i dati prima di creare l’ordine. Le schede spiegano che il numero serve per il gruppo WhatsApp del workshop.

Preparata una scheda PDF di una pagina per Val d’Orcia, con tre fotografie, programma del 7–9 maggio, quote con e senza venerdì e contatto email. Alloggio e domenica restano da confermare.

Abilitato in locale il pulsante ufficiale PayPal Pay Later per il pagamento integrale Val d’Orcia, quando PayPal lo rende disponibile. La caparra usa il pulsante PayPal standard. Verifica sandbox e rilascio ancora da fare.

Val d’Orcia: aggiornati in locale rimborsi, avvisi ultimi posti e modulo informazioni con scelta Davide/Mauro. Il checkout calcola lato server €449 con venerdì o €324 senza, caparra €50 e residuo rispettivamente €399 o €274. Sei test mirati passati con PayPal e SMTP simulati. Per il collaudo con i servizi esterni servono configurazione sandbox, SMTP e una scheda evento attiva nell’ambiente di test.

Val d’Orcia: nessuna escursione su sentieri. Il programma può variare in base al meteo, con una possibile sessione di astrofotografia a cielo sereno. L’astroinseguitore è facoltativo: chi non ne ha uno può contare su Davide.

La scheda Cipressi della Val d’Orcia usa la copia web di IMG_9106.jpg, già usata in copertina.

Aggiornata l’anteprima Val d’Orcia con quattro foto e le tappe del venerdì nelle Crete Senesi e del sabato in Val d’Orcia. Fattoria Pieve a Salti è indicata come alloggio da confermare. Il programma di domenica resta da definire.

Quote in landing bio e nelle schede locali: €349 per i sette workshop di due giorni, incluso Friuli nel nuovo slot, e €449 per Val d’Orcia, di tre giorni. Iscrizioni ancora chiuse.

Audit del database locale in sola lettura: individuati cinque workshop di prova creati dai test dei pagamenti e due schede 2026 ritirate ancora segnate come attive (Conero e Friuli). Nessuna delle sette ha prenotazioni collegate nel database esaminato. Prima della rimozione vanno controllati anche gli altri riferimenti. I test amministrativi dei pagamenti ora usano un database in memoria e SiteManager conteggia le bozze 2027 tra i workshop. Verifica locale: 11 test superati.

Ultimo avanzamento locale: i moduli caricano l’SDK PayPal alla richiesta di pagamento usando il client ID pubblico del backend, coerente con il suo ambiente sandbox o live. Il flusso rimane chiuso nelle bozze. Rimossi altri 20 media versionati senza riferimenti nelle cartelle pubbliche Foreste e Minorca IT/EN. Verificati sintassi JavaScript e 13 test mirati. Restano il collaudo con configurazione sandbox e il controllo delle entità runtime.

La revisione del calendario porta a nove i workshop italiani. Lerici e Tellaro (27–28 febbraio), Dardagna e Lago Santo (10–11 aprile), Piemonte (4–5 settembre), Alpi (25–26 settembre), Dardagna e Doccione (16–17 ottobre) e Friuli (12–14 novembre) sono in collaborazione con Manuel Linari. Cinque Terre (20–21 marzo), Val d’Orcia (7–9 maggio) e Rocca Calascio (31 luglio–1 agosto) sono in collaborazione con Mauro Boccali.

In locale sono state predisposte le landing italiane con quattro segnaposto fotografici per evento, il carosello sulle due home e le bozze nel catalogo SiteManager. Restano da completare l’integrazione PayPal e la verifica dei media e delle entità prima della bonifica. Questa revisione è ancora locale.

Il checkout locale usa gli endpoint PayPal condivisi e l’identificativo della singola pagina. Per aprire le prenotazioni servono quota, caparra e posti approvati, configurazione dei workshop nel database, SDK configurato e collaudo sandbox. La prima passata di bonifica ha rimosso quattro copie JPG senza riferimenti sotto `assets/`. Il controllo delle altre cartelle e delle entità resta aperto.

## Stato operativo di novembre 2026

Il workshop Riviera del Conero è stato ritirato dal progetto locale e dal repository del sito. Sono state eliminate landing canonica, copie IT/EN e standalone, asset dedicati, card home, sitemap, configurazioni operative del backend, riferimenti SiteManager, analytics e seed. I record storici di iscrizioni e pagamenti e il report presenze privato sono stati conservati. La rimozione è stata pubblicata sul VPS SiteManager e sullo spazio web Aruba il 9 novembre. Le tre vecchie URL pubbliche restituiscono ora 404.

Tra i workshop nazionali 2026 resta nel catalogo locale soltanto Foreste Casentinesi (28–29 novembre).

Il calendario italiano 2027 comprende Cinque Terre il 20–21 marzo, Val d’Orcia il 7–9 maggio e Rocca Calascio dal 31 luglio al 1° agosto. Tutti sono indicati in collaborazione con [Mauro Boccali](https://www.instagram.com/mauro.boccali.ph/). Le home IT/EN mostrano le date e usano un unico pulsante finale per aprire il modulo informazioni. L’aggiornamento è stato pubblicato su Aruba il 23 novembre con il rilascio `8eb2319`.

## Aggiornamento storico del 28 settembre 2026

Conero (7–8 novembre) e Foreste Casentinesi (28–29 novembre) sono pubblicati con landing IT/EN, fotografie reali, disponibilità posti, moduli email e checkout PayPal di produzione. Il server ha accettato due email di collaudo indirizzate a `info@davideluongo.it`; i loader PayPal e la validazione server sono risultati attivi senza eseguire un acquisto.

Dettagli operativi: [Workshop autunnali 2026](../projects/autumn-workshops-2026.md).

I workshop sul campo, i viaggi fotografici e le mentorship One-to-One costituiscono la principale offerta formativa e commerciale del brand di Davide Luongo.

## Proposta di Valore

Esperienze fotografiche gestite in piccoli gruppi o sessioni individuali, basate su tre pilastri: studio della luce, pianificazione con strumenti dedicati (es. PhotoPills) e affiancamento costante sul campo e in post-produzione.

## Catalogo Workshop & Viaggi (`Sito_Dave`)

L'offerta è suddivisa in **Workshop Nazionali** (Italia) e **Viaggi Fotografici** (Estero), disposti in ordine cronologico dalla data attuale:

### 🇮🇹 Calendario Workshop Nazionali 2026 (storico)
1. **Workshop Friuli — Laghi e Cascate** (10-11 Ottobre 2026): Fontanon di Goriuda, Laghi di Fusine e alba alle sorgenti di Zelenci; quota €350, caparra €50, massimo 8 partecipanti e 3 posti mostrati come disponibili. Non è prevista una sessione notturna ufficiale; l'astrofotografia resta un'opportunità fuori programma se meteo e gruppo lo consentono (*Iscrizioni aperte*).
2. **Workshop Dardagna — Cascate dell'Appennino** (24-25 Ottobre 2026): pagina autonoma pubblicata su `https://www.davideluongo.it/Dardagna_2026/`, quota €350, caparra €50, massimo 8 partecipanti e docenza di Davide Luongo e Manuel Linari (*Iscrizioni aperte*).
3. **Workshop Riviera del Conero** (7-8 Novembre 2026): ritirato dal progetto locale e dal repository il 6 novembre 2026. La precedente pagina era pubblicata su `https://www.davideluongo.it/Conero_2026/`.
4. **Workshop Foreste Casentinesi** (28-29 Novembre 2026): boschi, corsi d'acqua e scene di fine autunno. Pagina pubblicata su `https://www.davideluongo.it/Foreste_Casentinesi_2026/`, quota €350 e caparra €50 (*Iscrizioni aperte*).

Il periodo del workshop al Colle del Nivolet è concluso. Cinque Terre e Val d’Orcia figurano nel calendario 2027 pubblicato sulle home.

### ✈️ Viaggi Fotografici 2027 (Anteprima)
1. **Photo Tour Lapponia** (Gennaio 2027): Caccia all'Aurora Boreale e paesaggi innevati artici.
2. **[Minorca Photo Tour 2027](../projects/minorca-2027.md)** (29 maggio-3 giugno 2027, date di lavoro): Faraglioni, fari e cieli bui in Riserva Starlight UNESCO (*Lista d'Attesa*). Durata commerciale da confermare.
3. **Photo Tour Azzorre** (27 giugno–10 luglio 2027): São Miguel, Pico e Terceira, €3.350 a persona e gruppo di 4 partecipanti più Davide. Il programma prevede 14 giorni e 13 notti con voli interni inclusi. Il volo dall’Italia si acquista a parte. Aggiornamento pubblicato su Aruba il 23 novembre con il rilascio `8eb2319`.
4. **Photo Tour Islanda** (Ottobre 2027): Cascate imponenti, spiagge di sabbia nera, ghiacciai e Aurore Boreali.


## Formazione & Mentorship One-to-One

Offerta individuale personalizzata fruibile sia da remoto sia sul campo:

- **Dal vivo**: dalla progettazione dello scatto alla sua realizzazione sul campo.
- **Da remoto**: elaborazione dei file e disamina compositiva e tecnica dei RAW, senza imporre lo stile del docente.
- Le videolezioni online sono organizzate in blocchi da un'ora su Google Meet. Registrazioni, appunti Gemini, file XMP e PSD vengono raccolti in un Drive a disposizione dello studente.
- Il preventivo viene costruito dopo un contatto telefonico, da effettuare entro il giorno successivo alla richiesta e nella fascia indicata dal cliente.
- È prevista anche la vendita diretta di ore singole a partire da 80 euro l'ora, con sconto progressivo da definire in modo non ambiguo prima dello sviluppo del checkout PayPal.

### Revisione pagina proposta il 21 agosto 2026

- Allineare il footer alle altre pagine del sito.
- Inserire sotto la hero tre confronti RAW/elaborato con cursore prima-dopo.
- Riscrivere vantaggi e personalizzazione con la voce diretta di Davide: nel One-to-One l'attenzione è tutta sullo studente e l'obiettivo è sviluppare una visione personale.
- Ridurre i percorsi principali a due schede, remoto e dal vivo, più una terza scheda per l'acquisto delle ore.
- Mantenere la sezione sul funzionamento e riscrivere le FAQ in base a modalità, materiali consegnati, telefonata e acquisto ore.
- Questa revisione è pianificata: al momento non risulta implementata nella pagina.

## Progetti & Workflow Collegati

- [Nivolet 2026](../projects/nivolet-2026.md)
- [Minorca 2027](../projects/minorca-2027.md)
- [Workshop autunnali 2026](../projects/autumn-workshops-2026.md)
- [Ricostruzione sito web](../projects/website-rebuild.md)
- [Workflow di lancio workshop](../workflows/workshop-launch.md)
- URL Friuli confermato: `https://www.davideluongo.it/Friuli_2026/`.
- URL Dardagna confermato: `https://www.davideluongo.it/Dardagna_2026/`.
- URL storico Conero: `https://www.davideluongo.it/Conero_2026/`; pagina ritirata localmente e online, con risposta 404 verificata il 9 novembre 2026.
- URL Foreste Casentinesi confermato: `https://www.davideluongo.it/Foreste_Casentinesi_2026/`.
