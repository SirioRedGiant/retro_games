# Press Start — Full Stack Retro Gaming E-Commerce

**Press Start** è una piattaforma e-commerce dedicata ai videogiochi retro a 8-bit e 16-bit, sviluppata in team da quattro sviluppatori partendo da zero.

Questo repository ospita il **backend REST API** (Node.js, Express 5 e MySQL).  
L'applicazione frontend (React 19 + Vite) è disponibile nel repository dedicato: **[GozziManuel/Press-Start](https://github.com/GozziManuel/Press-Start)**.

---

## Funzionalità principali

### Backend & API (`retro_games`)
- **Catalogo e ricerca avanzata:** endpoint dedicati per recuperare i titoli più venduti, gli ultimi aggiunti e filtrare il catalogo in modo dinamico per testo, genere, publisher e piattaforma con ordinamento per prezzo e nome.
- **Carrello, coupon e checkout:** gestione dell'ordine con validazione lato server dei codici promozionali e dei dati di checkout.
- **Conferma ordine via email:** invio automatico di riepilogo HTML tramite **Nodemailer**.
- **Sicurezza e media:** protezione degli endpoint con `express-rate-limit`, configurazione `cors` e gestione file tramite `multer`.
- **Assistente AI:** endpoint dedicato basato su API OpenAI a supporto della chat contestuale nella pagina di dettaglio del gioco.

### Frontend & Esperienza Utente (`Press-Start`)
- **Interfaccia e navigazione:** catalogo switchabile tra vista griglia e vista lista, pannello di ricerca avanzata, carrello persistente (*My Loot*) e flusso di checkout completo.
- **Game Assistant:** widget chat laterale nella pagina prodotto con suggerimenti rapidi sul titolo selezionato.
- **Interazioni ed Easter Egg:** animazione nella Hero section, scheda prodotto arricchita con GIF di gameplay, pagina *About Us* con animazioni ed effetti cursore dedicati per ogni membro del team, pagina 404 interattiva (cutscene introduttiva ed effetto torcia su nebbia per tornare alla Home) e un minigioco FPS nascosto nel footer che resta giocabile durante la navigazione e si interrompe automaticamente al momento del checkout.

---

## Stack Tecnologico

- **Backend:** Node.js, Express 5, MySQL (`mysql2`), Nodemailer, Multer, Express Rate Limit, CORS, Dotenv, OpenAI SDK
- **Frontend (repo collegato):** React 19, Vite, React Router 7, Axios, Bootstrap 5, GSAP, Framer Motion, Three.js / React Three Fiber
- **Database:** MySQL (schema relazionale progettato e popolato manualmente tramite CLI MySQL)

---

## Team e Ruoli

Il progetto è stato realizzato tramite workflow collaborativo su Git (branch dedicati e Pull Request):

- **Sirio Ghiringhelli ([@SirioRedGiant](https://github.com/SirioRedGiant)) & Jasmin Hegic ([@MhZ9191](https://github.com/MhZ9191]) :** sviluppo backend Express, architettura REST API, progettazione e gestione database MySQL. Lato frontend, ho inoltre curato l'animazione della Hero, la componente visiva delle schede prodotto, gli easter egg della pagina *About Us*, la pagina 404 interattiva e il minigioco nel footer.
- **Michele Brignola ([@Michele-Brignola](https://github.com/Michele-Brignola)):** sviluppo frontend e integrazione completa (backend + frontend) del Game Assistant AI.
- **Manuel Gozzi ([@GozziManuel](https://github.com/GozziManuel)):** sviluppo struttura e componenti frontend; **Jasmin Hegic** ha inoltre ottimizzato la logica di ricerca avanzata lato client.

