# Informativa sulla Privacy — PhotoAuto

**Applicazione:** PhotoAuto (Android — ID pacchetto `com.aistudio.photoauto.vrqmtx`)  
**Repository Ufficiale:** `https://github.com/Alexander291938937/PhotoAuto`

---

> **Sintesi trasparente (in breve):** PhotoAuto ti permette di fotografare veicoli privati reali dal vivo, farli valutare tramite Intelligenza Artificiale, costruire un garage virtuale sincronizzato e scambiare o regalare veicoli con altri collezionisti. **Non vendiamo mai i tuoi dati**, non usiamo tracker pubblicitari, non accediamo alla tua galleria fotografica, oscuriamo automaticamente le targhe prima del salvataggio su cloud e ti permettiamo di **eliminare definitivamente tutti i tuoi dati in qualsiasi momento direttamente dall'app**.

---

## 1. Titolare del Trattamento e Quadro Normativo

La presente Informativa sulla Privacy ("Informativa") descrive in modo completo e trasparente come **PhotoAuto** (di seguito anche l'"Applicazione" o il "Servizio"), progetto indipendente distribuito tramite il repository ufficiale `Alexander291938937/PhotoAuto` (il "**Titolare del Trattamento**"), raccoglie, utilizza, conserva, protegge e cancella i dati personali degli utenti.

Il trattamento avviene nel rigoroso rispetto di:
- **Regolamento (UE) 2016/679 ("GDPR")** — Regolamento Generale sulla Protezione dei Dati;
- **D.Lgs. 30 giugno 2003, n. 196 ("Codice in materia di protezione dei dati personali")**, come modificato dal D.Lgs. 101/2018 e successivi aggiornamenti;
- **Provvedimenti e Linee Guida del Garante per la Protezione dei Dati Personali** (Italia);
- **Google Play User Data Policy** (inclusi i requisiti su trasparenza, minimizzazione dei permessi e cancellazione dati in-app);
- **California Consumer Privacy Act (CCPA) / California Privacy Rights Act (CPRA)** per gli utenti residenti in California, ove applicabile.

Per qualsiasi richiesta relativa alla privacy, all'esercizio dei diritti GDPR o a segnalazioni di sicurezza è possibile contattare il Titolare tramite i canali ufficiali del progetto indicati nella pagina del repository `https://github.com/Alexander291938937/PhotoAuto` oppure tramite l'indirizzo di contatto pubblicato nella scheda di distribuzione dell'applicazione.

---

## 2. Inventario Completo dei Dati Trattati

PhotoAuto applica rigorosamente il principio di **minimizzazione dei dati** (Art. 5, par. 1, lett. c GDPR). Di seguito è elencata ogni singola categoria di dati effettivamente raccolta o elaborata dall'app.

### 2.1 Dati di Autenticazione e Profilo Google
Quando accedi tramite **Google Sign-In (Jetpack Credential Manager)** e **Firebase Authentication**, PhotoAuto tratta:
- **UID Firebase (`uid`)**: identificativo tecnico univoco generato da Firebase Auth per associare i tuoi dati;
- **Nome visualizzato (`displayName`)**: nome pubblico del profilo Google usato nel Conto e negli Scambi;
- **URL della foto profilo (`photoUrl`)**: link pubblico all'immagine avatar del tuo account Google, mostrato nel Conto e nelle schermate Scambi/Regali (con fallback automatico alle iniziali in assenza di foto o offline);
- **Token di autenticazione OAuth/ID**: utilizzati temporaneamente in memoria e gestiti in modo sicuro dagli SDK ufficiali Google/Firebase per verificare l'identità della sessione.

> **Nota importante sull'email:** l'indirizzo email del tuo account Google è gestito internamente da Firebase Authentication per la tua autenticazione, ma **non viene copiato nei documenti pubblici di Firestore**, non è visibile ad altri collezionisti e non viene usato per newsletter o marketing.

### 2.2 Dati del Profilo Collezionista e Preferenze Social
Nel documento `/profiles/{userId}` e nell'indice `/friend_codes/{code}` su Cloud Firestore vengono salvati:
- **Codice Amico (`friendCode`)**: codice alfanumerico condivisibile (es. `PA-XXXX-XX`) per consentire ad amici selezionati di trovarti;
- **Preferenza di visibilità Scambi (`isPublicTrader`)**: **Privato per impostazione predefinita (`false`)**; solo se attivi esplicitamente l'opzione il tuo profilo compare nella vetrina pubblica degli Scambi;
- **Preferenze sui Regali**:
  - `giftNotificationsEnabled` (**attivo per impostazione predefinita**): controlla la ricezione di avvisi per regali di veicoli;
  - `autoAcceptGifts` (**disattivato per impostazione predefinita**): controlla se i regali ricevuti debbano essere accettati automaticamente o sottoposti alla tua conferma manuale;
- **Statistiche di collezione**: numero di veicoli verificati (`verifiedCarCount`) e valore stimato virtuale complessivo in EUR (`portfolioValueEur`);
- **Identificativo di sessione attiva (`activeSessionId`)**: token tecnico casuale necessario a garantire la **Sessione a Dispositivo Singolo** (evitando conflitti di sincronizzazione tra due telefoni collegati allo stesso account);
- **Timestamp di sistema**: data e ora di creazione e ultimo aggiornamento (`createdAt`, `updatedAt`).

### 2.3 Fotografie dei Veicoli, Anteprime e Impronte Crittografiche
- **Acquisizione solo dal vivo (CameraX)**: le foto sono scattate esclusivamente tramite la fotocamera dell'app. PhotoAuto **non accede mai** alla galleria foto/video di sistema.
- **Copia locale ad alta risoluzione**: salvata nella directory privata isolata dell'applicazione (`filesDir`) sul dispositivo, inaccessibile ad altre app standard; l'immagine originale non oscurata viene eliminata dal dispositivo subito dopo l'applicazione dell'oscuramento targhe.
- **Anteprima compressa per il Cloud (`thumbnailBase64`)**: versione JPEG ridimensionata e compressa, **già sottoposta a oscuramento targhe e auto-inquadratura**, sincronizzata su Cloud Firestore per consentire il backup del Garage e la visualizzazione negli scambi/regali.
- **Impronte crittografiche e firme anti-duplicato**:
  - `photoHash` e `assetHash`: digest **SHA-256** (64 caratteri esadecimali) non reversibili utilizzati come certificato di autenticità dello scatto;
  - **Registro anti-duplicato (`spottedSignatures` / firme veicolo)**: metadati sintetici (marca, modello, anno stimato, fascia cromatica/impronta visiva del veicolo già fotografato o trasferito) conservati per impedire che lo stesso veicolo venga accreditato più volte sullo stesso account o raggirato tramite scambi/regali tra account multipli.

### 2.4 Dati di Valutazione AI e Scheda Tecnica del Veicolo
Per ogni veicolo salvato nella collezione (`/cars/{carId}` e database locale Room):
- categoria (Auto, Moto, Bici, Monopattino, Altro), marca, modello, allestimento, anno stimato, eventuale soprannome personalizzato impostato dall'utente;
- stato perizia (`PENDING_AI`, `VERIFIED`, `UNVERIFIED`), esito autenticità (`authentic`), percentuale di confidenza anti-spoofing, eventuale motivazione tecnica di scarto (`spoofReason`);
- scheda tecnica stimata (potenza CV, 0–100 km/h, velocità massima, descrizione motore, note sulle condizioni estetiche), indice e fascia di rarità, motivazione della stima e valore virtuale in EUR;
- identificativo del modello AI utilizzato (`appraisedByModel`).

### 2.5 Dati di Geolocalizzazione (Facoltativi)
Solo se concedi espressamente il permesso Android di posizione (`ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION`):
- vengono acquisite **una tantum al momento dello scatto** le coordinate geografiche (`latitude`, `longitude`) e il nome approssimativo della località (`locationLabel`) tramite Fused Location Provider e Geocoder di Android;
- questi dati servono esclusivamente a posizionare il tuo avvistamento nella **Mappa Avvistamenti** personale.
- **Nessun tracciamento continuo o in background**: PhotoAuto non richiede mai `ACCESS_BACKGROUND_LOCATION` e non registra i tuoi spostamenti quando non stai scattando una foto. Se neghi il permesso, l'app continua a funzionare normalmente salvando il veicolo senza coordinate (`hasLocation = false`).

### 2.6 Dati di Scambi, Regali, Estratto Conto e Notifiche
- **Proposte di Scambio e Regalo (`/trades/{tradeId}`)**: UID e nome visualizzato dei due partecipanti, tipo operazione (scambio o regalo), ID e riepilogo dei veicoli offerti/richiesti, valori virtuali totali, nota opzionale scritta dall'utente, stato (`PENDING`, `ACCEPTED`, `DECLINED`, `CANCELLED`) e timestamp;
- **Estratto Conto Virtuale (`/users/{userId}/ledger/{entryId}`)**: storico cronologico delle variazioni del patrimonio virtuale (verifiche, scambi, regali, rimozioni, rivalutazioni);
- **Notifiche In-App (`/users/{userId}/notifications/{notifId}`)**: avvisi su esiti AI, scambi, regali e sincronizzazioni.

### 2.7 Dati Tecnici di Rete, Cache Aggiornamenti e Diagnostica
- Stato di connettività del dispositivo (solo verifica presenza rete per gestire la modalità offline);
- Cache locale degli aggiornamenti e della documentazione GitHub salvata in `SharedPreferences` (`photoauto_github_http_cache`: risposte pubbliche JSON/Markdown, header `ETag`, timestamp di aggiornamento e stato rate-limit temporaneo), priva di qualsiasi dato personale dell'utente.

### 2.8 Categorie di Dati che PhotoAuto NON Raccoglie
PhotoAuto **non raccoglie, non richiede e non tratta mai**:
- Foto o video esistenti nella galleria del dispositivo (`READ_EXTERNAL_STORAGE`, `READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO`);
- Contatti della rubrica, SMS, registro chiamate o calendario;
- Registrazioni audio o accesso al microfono;
- Dati biometrici (impronte digitali, riconoscimento facciale);
- Dati bancari reali, carte di pagamento, IBAN o documenti d'identità;
- Advertising ID (GAID), cookie di profilazione pubblicitaria o telemetria di tracciamento comportamentale cross-app;
- Posizione in background.

---

## 3. Privacy di Terzi e Oscuramento Targhe (Privacy-by-Design)

Poiché PhotoAuto consente di fotografare veicoli in luoghi pubblici, la tutela della privacy di terzi (proprietari dei veicoli e passanti) è integrata a livello architetturale:

1. **Oscuramento Automatico AI delle Targhe**: durante la perizia, il modello di visione individua i riquadri di tutte le targhe leggibili (sia del veicolo principale sia di eventuali veicoli presenti sullo sfondo). Prima del salvataggio definitivo e prima di qualunque invio a Cloud Firestore, l'app disegna in modo **permanente e irreversibile** una placca opaca `PHOTOAUTO` direttamente sui pixel della foto e della miniatura, ed elimina il file temporaneo non oscurato dal dispositivo.
2. **Strumento Manuale "Copri targa"**: qualora una targa, un adesivo identificativo o un dettaglio sensibile risulti parzialmente visibile (es. angolazioni estreme, scarsa luce), l'utente dispone in ogni momento del comando manuale **Copri targa** nella scheda del veicolo per oscurare ulteriori aree con un tocco o trascinamento, aggiornando automaticamente anche la copia su cloud.
3. **Divieto di Ripresa di Persone e Luoghi Privati**: agli utenti è vietato inquadrare intenzionalmente volti riconoscibili di passanti o minori, interni di abitazioni private o dati personali esposti (es. pass disabili, indirizzi privati).

---

## 4. Finalità del Trattamento e Basi Giuridiche (Art. 6 GDPR)

| Finalità del Trattamento | Dati Coinvolti | Base Giuridica (GDPR) |
| :--- | :--- | :--- |
| **Autenticazione, creazione profilo, sync cloud e gestione Garage** | UID, nome visualizzato, avatar Google, veicoli, anteprime, estratto conto | **Esecuzione del contratto / servizio richiesto** (Art. 6, par. 1, lett. b) |
| **Perizia AI, certificazione SHA-256, auto-inquadratura e oscuramento targhe** | Fotografia del veicolo acquisita dal vivo, metadati tecnici generati | **Esecuzione del contratto** (Art. 6, par. 1, lett. b) e **Legittimo interesse alla tutela privacy terzi** (Art. 6, par. 1, lett. f) |
| **Gestione scambi e regali tra collezionisti** | Codice Amico, profilo, veicoli verificati, proposte di scambio/regalo, note | **Esecuzione del contratto** (Art. 6, par. 1, lett. b) |
| **Sicurezza, anti-spoofing, anti-duplicato multi-account e sessione singola** | Hash SHA-256, firme anti-duplicato, `activeSessionId`, controlli `firestore.rules` | **Legittimo interesse del Titolare** a prevenire frodi, abusi e perdita di dati (Art. 6, par. 1, lett. f) |
| **Geolocalizzazione avvistamenti su Mappa** | Coordinate GPS e località testuale al momento dello scatto | **Consenso esplicito dell'utente** tramite permesso Android (Art. 6, par. 1, lett. a) — facoltativo e revocabile |
| **Visibilità pubblica nella vetrina Scambi** | Nome visualizzato, avatar, Codice Amico, statistiche e veicoli verificati | **Consenso esplicito (opt-in)** tramite interruttore `Profilo Scambi: Pubblico` (Art. 6, par. 1, lett. a) |
| **Notifiche di sistema Android** | Titolo/testo notifica per perizie, scambi e regali | **Consenso esplicito** tramite permesso `POST_NOTIFICATIONS` e interruttore in-app (Art. 6, par. 1, lett. a) |
| **Controllo aggiornamenti e sicurezza versione su GitHub** | Versione app (`User-Agent` tecnico) e header cache `ETag` | **Legittimo interesse** alla sicurezza e compatibilità dell'app (Art. 6, par. 1, lett. f) |
| **Adempimento di obblighi legali o richieste dell'Autorità** | Dati strettamente pertinenti all'obbligo di legge | **Obbligo legale** (Art. 6, par. 1, lett. c) |

---

## 5. Permessi Android Dichiarati e Come Revocarli

PhotoAuto dichiara nel proprio `AndroidManifest.xml` esclusivamente i 6 permessi strettamente necessari:

1. **`INTERNET` (normale, automatico)**: necessario per autenticazione Google/Firebase, sincronizzazione Firestore, perizie AI Gemini e controllo aggiornamenti GitHub.
2. **`ACCESS_NETWORK_STATE` (normale, automatico)**: rileva lo stato online/offline per accodare automaticamente gli scatti quando non c'è campo.
3. **`CAMERA` (runtime, richiesto al primo uso della fotocamera)**: indispensabile per fotografare veicoli reali dal vivo tramite CameraX.
4. **`ACCESS_FINE_LOCATION` e `ACCESS_COARSE_LOCATION` (runtime, facoltativi)**: usati solo se concessi e solo durante lo scatto per aggiungere il pin sulla Mappa Avvistamenti.
5. **`POST_NOTIFICATIONS` (runtime su Android 13+, facoltativo)**: usato per mostrare notifiche locali su perizie completate, scambi e regali ricevuti.

Puoi revocare in qualsiasi momento qualsiasi permesso runtime da: **Impostazioni Android → App → PhotoAuto → Autorizzazioni**.

---

## 6. Elaborazione Tramite Intelligenza Artificiale (Google Gemini)

Per riconoscere il veicolo, verificare che si tratti di un mezzo reale (anti-spoofing), individuare eventuali targhe da oscurare e generare la scheda tecnica/valutazione virtuale:
- la foto scattata viene trasmessa in modo cifrato (HTTPS/TLS) all'API di visione di **Google Gemini** (`generativelanguage.googleapis.com`);
- non vengono allegati alla richiesta AI il tuo nome, la tua email, il tuo Codice Amico o le tue coordinate GPS esatte;
- la valutazione generata è puramente **ricreativa e informativa** e **non costituisce un processo decisionale automatizzato con effetti giuridici o similmente significativi** ai sensi dell'Art. 22 del GDPR;
- in **Modalità Offline** (o assenza di rete), nessuno scatto lascia il dispositivo: la foto resta salvata in locale nel database Room e viene valutata solo al ripristino della connessione.

---

## 7. Destinatari, Sub-Responsabili e Servizi di Terze Parti

I tuoi dati non vengono mai venduti, affittati o ceduti a broker di dati o reti pubblicitarie. Per erogare il Servizio, PhotoAuto si avvale esclusivamente dei seguenti fornitori tecnici affidabili:

| Fornitore / Servizio | Ruolo e Dati Trattati | Informativa di Riferimento |
| :--- | :--- | :--- |
| **Google LLC — Firebase Authentication & Cloud Firestore** | Autenticazione utenti, archiviazione database cloud in tempo reale, applicazione regole di sicurezza zero-trust (`firestore.rules`). | `https://firebase.google.com/support/privacy` |
| **Google LLC — Google Sign-In / Credential Manager & Play Services Location** | Accesso sicuro tramite account Google e calcolo opzionale delle coordinate GPS / Geocoding. | `https://policies.google.com/privacy` |
| **Google LLC — Gemini API** | Analisi visiva on-demand dello scatto del veicolo per riconoscimento, anti-spoofing, auto-zoom e rilevamento targhe. | `https://ai.google.dev/gemini-api/terms` |
| **GitHub, Inc. (Microsoft)** | Consultazione pubblica di `releases`, `README.md`, file del repository e download diretto APK da `Alexander291938937/PhotoAuto`. **Nessun dato personale dell'utente viene inviato a GitHub** (solo IP di connessione standard, `User-Agent` con versione app ed `ETag`). | `https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement` |

Potremo altresì comunicare dati strettamente necessari qualora richiesto da un'autorità giudiziaria, amministrativa o di pubblica sicurezza in forza di un obbligo di legge vincolante.

---

## 8. Visibilità dei Dati verso Altri Utenti

PhotoAuto è progettato con impostazioni **Privacy-by-Default**:
- **Profilo Privato (predefinito)**: il tuo profilo non appare negli elenchi pubblici. Solo chi riceve direttamente da te il tuo **Codice Amico** può cercarti per visualizzare i tuoi veicoli verificati e proporti uno scambio o un regalo.
- **Profilo Pubblico (opt-in volontario)**: attivabile o disattivabile istantaneamente dal Conto o dalla sezione Scambi. Quando attivo, il tuo nome visualizzato, l'eventuale avatar Google, il Codice Amico, il numero di veicoli verificati e il valore virtuale stimato sono visibili nella vetrina Scambi.
- **Dati mai visibili agli altri utenti**: email Google, stato delle preferenze private, estratto conto dettagliato, notifiche personali, veicoli in attesa/non verificati e file originali sul tuo dispositivo.

---

## 9. Trasferimenti Internazionali di Dati (Extra-SEE)

L'infrastruttura di Google (Firebase, Google Cloud, Gemini API) e di GitHub può comportare il trasferimento e il trattamento di dati su server situati al di fuori dello Spazio Economico Europeo (SEE), inclusi gli Stati Uniti d'America. Tali trasferimenti avvengono nel rispetto del Capo V del GDPR sulla base di:
- **Decisione di adeguatezza UE-USA (EU-US Data Privacy Framework — DPF)**, a cui Google LLC e GitHub/Microsoft aderiscono;
- **Clausole Contrattuali Standard (SCC)** approvate dalla Commissione Europea (Art. 46, par. 2, lett. c GDPR) e misure tecniche supplementari di cifratura.

---

## 10. Misure di Sicurezza Tecniche e Organizzative (Art. 32 GDPR)

Adottiamo misure tecniche e organizzative adeguate al rischio per proteggere i dati da accessi non autorizzati, alterazione, divulgazione o distruzione:
- **Cifratura in transito**: tutte le comunicazioni verso Firebase, Gemini API e GitHub avvengono esclusivamente su canali cifrati **HTTPS / TLS**;
- **Cifratura a riposo sul cloud**: Cloud Firestore e Firebase Authentication cifrano i dati a riposo sui server Google Cloud;
- **Sicurezza Zero-Trust su Firestore (`firestore.rules`)**: ogni lettura e scrittura è autenticata tramite Firebase Auth con verifica rigorosa della proprietà del documento, convalida degli schemi dati e transazioni atomiche per impedire manipolazioni negli scambi e nei regali;
- **Protezione credenziali applicative**: le chiavi tecniche dell'app sono protette con cifratura autenticata **AES-256-GCM** con binding all'ID applicativo;
- **Isolamento sandbox Android**: il database locale Room e le immagini scattate risiedono nella memoria privata dell'app;
- **Validazione rigorosa dei link esterni**: il sistema di aggiornamento verifica che ogni URL aperto o scaricato appartenga esclusivamente ai domini ufficiali HTTPS di GitHub del progetto;
- **Sessione a dispositivo singolo**: impedisce sovrascritture silenziose o accessi simultanei non coordinati.

---

## 11. Periodo di Conservazione dei Dati (Data Retention)

- **Dati dell'account, Garage, Estratto Conto e Notifiche**: conservati finché l'account resta attivo, oppure fino a quando elimini un singolo veicolo o richiedi la cancellazione completa dei dati.
- **Immagini locali non oscurate**: eliminate immediatamente dal dispositivo al termine dell'oscuramento targa.
- **Cache locale degli aggiornamenti GitHub**: TTL automatico di 30–60 minuti, sovrascritta ad ogni aggiornamento e rimossa alla disinstallazione dell'app.
- **Dati locali su dispositivo**: rimossi immediatamente al momento della cancellazione account in-app o della disinstallazione dell'applicazione (fatti salvi eventuali backup di sistema Android gestiti dalle impostazioni del tuo dispositivo Google).
- **Log tecnici temporanei dei fornitori infrastrutturali (Google/Firebase)**: conservati secondo i rispettivi cicli di sicurezza standard e poi eliminati o anonimizzati automaticamente.

---

## 12. I Tuoi Diritti (Artt. 15–22 GDPR) e Cancellazione Immediata In-App

In qualità di interessato ai sensi del GDPR, hai il diritto di:
1. **Accesso (Art. 15)**: ottenere conferma dell'esistenza di dati che ti riguardano e consultarli (gran parte dei tuoi dati è consultabile in tempo reale direttamente nel Conto, nel Garage e nell'Estratto Conto);
2. **Rettifica (Art. 16)**: modificare o aggiornare i tuoi dati inesatti (es. soprannomi dei veicoli, oscuramento manuale targhe, nome profilo Google, preferenze di visibilità);
3. **Cancellazione — "Diritto all'oblio" (Art. 17)**: eliminare singoli veicoli in qualsiasi momento dalla relativa scheda, oppure **eliminare definitivamente l'intero account e tutti i dati associati direttamente dentro l'app**;
4. **Limitazione del trattamento (Art. 18)**: richiedere la limitazione nei casi previsti dalla legge;
5. **Portabilità dei dati (Art. 20)**: richiedere i dati da te forniti in formato strutturato di uso comune e leggibile da dispositivo automatico;
6. **Opposizione (Art. 21)**: opporti ai trattamenti basati sul legittimo interesse per motivi connessi alla tua situazione particolare;
7. **Revoca del consenso (Art. 7, par. 3)**: revocare in ogni momento il consenso a GPS, notifiche o profilo pubblico senza pregiudicare la liceità del trattamento precedente;
8. **Reclamo all'Autorità di Controllo (Art. 77)**: proporre reclamo al **Garante per la protezione dei dati personali** (`https://www.garanteprivacy.it`, Piazza Venezia 11, 00187 Roma, Italia) o all'autorità competente del tuo Stato membro UE.

### Come Eliminare Tutti i Tuoi Dati Direttamente dall'App (Google Play Compliant)
1. Apri **PhotoAuto** e accedi alla scheda **Conto**.
2. Scorri fino alla sezione **Privacy, Scambi & Regali**.
3. Tocca **Richiedi Cancellazione Dati** e conferma toccando **Elimina Tutti i Dati**.

L'operazione esegue in modo **immediato e irreversibile**:
- la cancellazione dal cloud (Firestore) del tuo profilo collezionista, del Codice Amico, di tutti i tuoi veicoli, del tuo Estratto Conto e delle tue notifiche;
- la cancellazione delle proposte di scambio/regalo pendenti collegate;
- la pulizia completa del database locale Room, delle foto salvate sul dispositivo e delle preferenze locali;
- la disconnessione immediata dall'account Google (`CredentialManager` e `Firebase Auth`).

---

## 13. Tutela dei Minori

PhotoAuto non è destinato a bambini di età inferiore a **14 anni** in Italia (Art. 2-quinquies D.Lgs. 196/2003) o all'età minima digitale prevista dalla normativa del Paese di residenza dell'utente (tra 13 e 16 anni nell'UE; 13 anni negli USA ai sensi del COPPA). Se hai un'età inferiore a tale soglia, puoi utilizzare l'app solo con il consenso esplicito e sotto la supervisione di un genitore o titolare della responsabilità genitoriale. Qualora il Titolare venisse a conoscenza della raccolta involontaria di dati di un minore privo di autorizzazione, procederà senza indugio alla loro cancellazione.

---

## 14. Riepilogo Sicurezza Dati (Google Play Data Safety)

| Categoria Dati | Raccolto | Condiviso con Terzi Pubblicitari | Facoltativo | Cifrato in Transito | Eliminabile In-App |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Identità account (UID, Nome, Avatar Google) | Sì | No | No (necessario per login) | Sì (TLS) | Sì |
| Foto veicoli scattate dal vivo (targhe oscurate) | Sì | No | Sì (solo quando scatti) | Sì (TLS) | Sì |
| Posizione approssimativa / precisa | Sì | No | **Sì (facoltativo)** | Sì (TLS) | Sì |
| Cronologia scambi, regali, estratto conto | Sì | No | No (funzione core) | Sì (TLS) | Sì |
| Identificativo sessione dispositivo | Sì | No | No (sicurezza sessione) | Sì (TLS) | Sì |
| Galleria foto, contatti, microfono, pubblicità | **No** | **No** | — | — | — |

---

## 15. Diritti Aggiuntivi per Residenti in California (CCPA / CPRA)

Se risiedi in California, ai sensi del CCPA/CPRA hai diritto di: (a) conoscere quali categorie di informazioni personali raccogliamo e per quali scopi; (b) richiedere la cancellazione dei tuoi dati personali (eseguibile anche istantaneamente in-app); (c) rettificare dati inesatti; (d) non subire alcuna discriminazione per l'esercizio dei tuoi diritti. **PhotoAuto non vende ("Does Not Sell") e non condivide ("Does Not Share") dati personali per pubblicità comportamentale cross-context.**

---

## 16. Gestione delle Violazioni dei Dati (Data Breach)

In caso di violazione di sicurezza che comporti accidentalmente o in modo illecito la distruzione, la perdita, la modifica o l'accesso non autorizzato a dati personali, il Titolare attiverà le procedure previste dagli **Artt. 33 e 34 del GDPR**, notificando l'incidente all'Autorità Garante entro 72 ore (ove richiesto) e informando tempestivamente gli utenti interessati qualora la violazione presenti un rischio elevato per i loro diritti e libertà.

---

## 17. Modifiche alla Presente Informativa

Il Titolare si riserva il diritto di aggiornare periodicamente la presente Informativa per adeguarla a nuove funzionalità dell'applicazione, modifiche ai fornitori tecnici o novità normative. Il testo aggiornato è pubblicato nel repository ufficiale GitHub (`PRIVACY_POLICY.md`, affiancato al `README.md`) ed è sincronizzato automaticamente dall'applicazione: ogni qualvolta il documento subisce una modifica su GitHub, PhotoAuto rileva automaticamente la variazione tramite impronta crittografica del contenuto e avvisa l'utente in-app evidenziando le sezioni aggiornate.
