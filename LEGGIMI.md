# Posti in macchina – messa online

## 1. Crea il progetto Firebase (gratis)
1. Vai su console.firebase.google.com e crea un progetto (puoi disattivare Google Analytics).
2. Build > Authentication > Inizia > Accesso anonimo > Attiva.
3. Build > Firestore Database > Crea database > modalità produzione > regione europea (es. eur3).
4. Impostazioni progetto (ingranaggio) > Le tue app > icona web (</>) > registra l’app.
   Copia i valori di firebaseConfig (apiKey, authDomain, projectId, appId) in index.html.

## 2. Metti online i file (GitHub Pages, gratis)
1. Crea un repository pubblico su GitHub e carica tutti i file di questa cartella.
2. Settings > Pages > Branch main > Save. Dopo un minuto avrai un indirizzo tipo tuonome.github.io/nome-repo.
3. In Firebase: Authentication > Impostazioni > Domini autorizzati > aggiungi tuonome.github.io.

## 3. Imposta te come autista
1. Apri il sito dal telefono (se usi iPhone, apri l’app già installata nella schermata Home, vedi punto 4).
2. In fondo alla pagina tocca “mostra” e copia il tuo ID.
3. Incollalo in index.html (OWNER_UID) e in firestore.rules (al posto di INCOLLA_QUI_IL_TUO_ID).
4. In Firebase: Firestore Database > Regole > incolla il contenuto di firestore.rules > Pubblica.
5. Ricarica l’app: ora vedi il modulo “Nuovo viaggio”.

## 4. Installa l’app
- Android (Chrome): menu ⋮ > Installa app.
- iPhone (Safari): Condividi > Aggiungi alla schermata Home.
- Manda il link agli amici: aprono, scrivono il nome e prenotano.

## Da sapere
- Il tuo ID è legato al browser o all’app installata: se cancelli i dati o cambi telefono cambia, e dovrai aggiornare l’ID.
- Su iPhone l’app installata e Safari hanno ID diversi: prendi l’ID dall’app installata.
- Chiunque abbia il link può prenotare; i posti si possono liberare solo da chi li ha presi o da te.
