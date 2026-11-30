# AVDESK · Stimolazione Visiva

**AVDESK** è un'applicazione web client-side per esercizi di stimolazione visiva e misurazione dei tempi di reazione, sviluppata a partire dall'architettura dell'omonimo software desktop realizzato in Visual Basic 6.

🌐 **Demo online:** [avdesk-alpha.vercel.app](https://vercel.app)

---

## ✨ Funzionalità principali

* **Doppia modalità di stimolazione**
  * **Colore/posizione casuale (*Random LED*)**: generazione probabilistica degli stimoli configurabile per fasce dello schermo (Sinistra, Centro, Destra) e profilo percentuale dei colori (Rosso, Grigio, Nero, Blu, Giallo, Verde, Bianco).
  * **Piani di modulazione**: sequenze pre-programmate (es. `PIANO_ALFA`, `PIANO_BETA`, `PIANO_GAMMA`, ecc.) con editor visivo integrato per creare, modificare ed eliminare sequenze personalizzate cliccando direttamente sull'anteprima dello schermo.
* **Modalità Training**: consente di eseguire sessioni di prova senza registrazione dei risultati né feedback di esito in tempo reale.
* **Feedback audio sintetizzato**: generazione di segnali acustici tramite *Web Audio API* senza dipendenze esterne.
* **Configurazione portabile `.INI`**: supporto completo per l'esportazione e l'importazione dei parametri, dei profili colore e dei piani di modulazione tramite file `AVDESK_parametri_STIMOLAZIONI.ini`.
* **Analisi e tracciamento risultati**:
  * Salvataggio automatico delle sessioni in `localStorage`.
  * **Mappa spaziale X-Y** interattiva su `<canvas>` per visualizzare la distribuzione degli stimoli (intercettati, distrattori, falsi positivi, timeout).
  * Esportazione dei riepiloghi e del log dettagliato per singolo stimolo (*trigger trace*) in formato **CSV** compatibile con Excel.
* **Supporto Multi-dispositivo**: utilizzabile sia da desktop (tasto `Spazio` per reagire, `Esc` per interrompere) sia da dispositivi touch/tablet.

---

## 🗂️ Struttura del progetto

```text
AVDESK/
├── index.html                        # Struttura interfaccia e finestre modali
├── style.css                         # Stile dark UI, layout responsive e animazioni LED
├── app.js                            # Logica principale, gestione stato sessione, audio e storage
├── traccia_grafico.js                # Modulo grafico HTML5 Canvas per la mappa spaziale X-Y
├── AVDESK_parametri_STIMOLAZIONI.ini # File di configurazione e piani di modulazione predefiniti
├── favicon.png                       # Icona dell'applicazione
└── LICENSE.txt                       # Licenza d'uso e diritti sul software
```

---

## 🚀 Avvio in locale

Essendo un'applicazione **Vanilla HTML/CSS/JavaScript** priva di dipendenze o build step, non richiede installazione di pacchetti:

1. Clona o scarica il repository.
2. Avvia un server web locale nella cartella del progetto (necessario affinché il browser possa caricare `AVDESK_parametri_STIMOLAZIONI.ini` via `fetch`):
   * Con **VS Code**: usa l'estensione *Live Server*.
   * Con **Python**:
     ```bash
     python -m http.server 8080
     ```
3. Apri il browser all'indirizzo `http://localhost:8080`.

---

## 📄 Licenza e Copyright

**AVDESK · Stimolazione Visiva** — Versione Web 3.0.0 GRAPHICS  
Copyright © 2026 **Rossano Fracassa** — Tutti i diritti riservati.

L'accesso e l'utilizzo del software sono regolati dai termini riportati nel file [`LICENSE.txt`](./LICENSE.txt). È vietata la copia, la modifica, la redistribuzione o la pubblicazione di opere derivate senza preventiva autorizzazione scritta dell'autore.

---

## 📬 Contatti

* **Autore:** Rossano Fracassa
* **E-mail:** [rossano.fracassa@gmail.com](mailto:rossano.fracassa@gmail.com)
