<img width="100%" alt="banner (1)" src="https://github.com/user-attachments/assets/b6768e0e-dce4-46a1-8678-71a24cf2825e" />


<p align="center">
  <a href="https://github.com/Alexander291938937/PhotoAuto/releases/latest">
    <img src="https://img.shields.io/badge/Release-v1.0.0-0A84FF?style=for-the-badge&logo=github" alt="Release v1.0.0"/>
  </a>
  <img src="https://img.shields.io/badge/Android-API%2024%2B-30D158?style=for-the-badge&logo=android&logoColor=white" alt="Android API 24+"/>
  <img src="https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin & Jetpack Compose"/>
  <img src="https://img.shields.io/badge/Firebase-Auth%20%26%20Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase Auth & Firestore"/>
</p>

# PhotoAuto

**PhotoAuto** è un'app Android nativa in **Kotlin & Jetpack Compose** per fotografare, certificare, valutare e collezionare **veicoli privati reali dal vivo** — **auto, moto, bici, monopattini elettrici e altri mezzi privati riconoscibili** — trasformando ogni avvistamento in un patrimonio digitale sincronizzato sul cloud.

---

## Funzionalità Principali

- **Fotocamera dal vivo obbligatoria (CameraX)** — Nessun import dalla galleria: ogni scatto è acquisito direttamente dalla fotocamera con sigillo crittografico **SHA-256** e coordinate GPS opzionali.
- **Perizia AI Anti-Frode & Riconoscimento Multi-Veicolo** — Identifica marca, modello, allestimento, anno stimato, scheda tecnica, indice di rarità (1–100) e quotazione europea in EUR per **Auto, Moto, Bici, Monopattini e altri veicoli privati**. Scarta automaticamente foto a schermi, stampe, modellini, mezzi pubblici, flotte in sharing (Lime, Dott, Bird, BikeMi, ecc.) e veicoli non riconoscibili.
- **Auto-Zoom & Inquadratura Automatica** — L'AI individua il riquadro esatto del veicolo nello scatto e ritaglia/centra automaticamente la foto del Garage lasciando intatto l'hash originale di autenticità.
- **Conto Patrimoniale & Estratto Conto** — Grafico dell'evoluzione storica del valore certificato, statistiche della collezione e registro movimenti in tempo reale.
- **Garage Filtrabile per Categoria & Rarità** — Ricerca istantanea e filtri rapidi per stato, categoria (**Auto, Moto, Bici, Monopattino, Altro**) e fascia di rarità (*Comune, Rara, Esotica, Leggendaria, Unica*).
- **Mappa Avvistamenti & Scambi tra Amici** — Visualizza sulla mappa i luoghi degli avvistamenti e scambia veicoli verificati con altri collezionisti usando il **Codice Amico** con transazioni atomiche su Firestore.
- **Cloud Sync + Offline Queue** — Accesso con **Google Sign-In**, database locale **Room** e sincronizzazione automatica su **Cloud Firestore**. Se scatti offline, il veicolo viene salvato al sicuro e valutato automaticamente al ritorno online.
- **Chiave API Protetta con Crittografia AES-256-GCM** — La chiave `GEMINI_API_KEY` viene cifrata a tempo di build con **AES-256-GCM** legato all'`applicationId` (mai salvata in chiaro nel `BuildConfig` o nei file DEX) e decifrata solo in memoria al bisogno.
- **Aggiornamenti Integrati via GitHub Releases** — Controllo automatico all'avvio e manuale dal Conto verso `Alexander291938937/PhotoAuto` con verifica degli URL HTTPS ufficiali GitHub e download diretto dell'APK.

---

## Stack Tecnologico

| Area | Tecnologia |
| :--- | :--- |
| **UI & Design** | Jetpack Compose, Material 3, Edge-to-Edge, Liquid Glass Tab Bar |
| **Fotocamera & Media** | AndroidX CameraX, Coil, Auto-Zoom Bitmap Pipeline |
| **Intelligenza Artificiale** | Gemini Developer REST API (`gemini-3.8-flash` + failover `gemini-3.5-flash-lite`) |
| **Sicurezza Chiavi** | Build-time AES-256-GCM + SHA-256 AAD binding (`SecureApiKeyVault`) |
| **Persistenza & Cloud** | Room Database (offline-first) + Firebase Auth (Credential Manager) + Cloud Firestore |
| **Aggiornamenti** | GitHub Releases REST API (`GitHubUpdateChecker`) |

---

## Download & Installazione

1. Apri la pagina [**GitHub Releases**](https://github.com/Alexander291938937/PhotoAuto/releases/latest).
2. Scarica il file **`PhotoAuto.apk`** dall'ultima release.
3. Apri l'APK sul tuo dispositivo Android (Android 7.0 / API 24 o superiore) e conferma l'installazione.
4. Accedi con il tuo account Google per sincronizzare automaticamente il Garage.

---

## Configurazione per Sviluppatori (Build da Sorgente)

1. Clona il repository:
   ```bash
   git clone https://github.com/Alexander291938937/PhotoAuto.git
   cd PhotoAuto
   ```
2. Crea un file `.env` nella root del progetto (ignorato da Git) basato su `.env.example`:
   ```env
   GEMINI_API_KEY=la_tua_chiave_gemini_gratuita
   ```
3. Assicurati di avere il tuo `app/google-services.json` configurato per Firebase Auth & Firestore.
4. Compila l'APK:
   ```bash
   gradle :app:exportRootApk
   ```
   Durante la compilazione, `app/build.gradle.kts` cifra automaticamente `GEMINI_API_KEY` in **AES-256-GCM** prima di generare `BuildConfig` ed esporta l'APK pronto in `PhotoAuto.apk`.

---

## Sicurezza & Privacy

- Le chiavi API non sono mai committate nel repository (`.env` è in `.gitignore`) e non appaiono in chiaro nell'APK compilato.
- Ogni veicolo e proposta di scambio su Firestore è protetto da `firestore.rules` con controlli di proprietà basati su Firebase Auth.
- Il sistema di aggiornamento interroga esclusivamente `https://api.github.com/repos/Alexander291938937/PhotoAuto/releases/latest` e apre solo collegamenti HTTPS verificati su `github.com`.

---

<p align="center">
  Sviluppato con passione per i collezionisti di motori e due ruote · <a href="https://github.com/Alexander291938937/PhotoAuto/releases">Tutte le Release</a>
</p>
