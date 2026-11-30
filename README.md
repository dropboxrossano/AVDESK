# AVDESK · Stimolazione Visiva

![Version](https://img.shields.io/badge/versione-3.0.0%20GRAPHICS-14b8a6?style=flat-square)
![Stack](https://img.shields.io/badge/stack-HTML%20%7C%20CSS%20%7C%20Vanilla%20JS-20242e?style=flat-square)
![Dependencies](https://img.shields.io/badge/dipendenze-nessuna-3ecf8e?style=flat-square)
![License](https://img.shields.io/badge/licenza-Copyright%20%C2%A9%202026-e0a63e?style=flat-square)

**AVDESK** è un'applicazione web client-side per esercizi di stimolazione visiva e misurazione dei tempi di reazione, sviluppata a partire dall'architettura dell'omonimo software desktop realizzato in Visual Basic 6.

🌐 **Demo online:** [avdesk.netlify.app](https://avdesk.netlify.app)

![Sessione di stimolazione visiva AVDESK](assets/AVDESK_stimolazioni.png)

---

## ✨ Funzionalità principali

* **Doppia modalità di stimolazione**
  * **Colore/posizione casuale (*Random LED*)**: generazione probabilistica degli stimoli configurabile per fasce dello schermo (**Sinistra**, **Centro**, **Destra**) e profilo percentuale dei colori (**Rosso**, **Grigio**, **Nero**, **Blu**, **Giallo**, **Verde**, **Bianco**).
  * **Piani di modulazione**: sequenze pre-programmate (come `PIANO_ALFA`, `PIANO_BETA`, `PIANO_GAMMA`, `PIANO_DELTA`, `PIANO_EPSILON`, `PIANO_KAPPA`, `PIANO_LANDA`, `PIANO_OMICRON`, `PIANO_SIGMA`, `PIANO_OMEGA`) con editor visivo integrato per creare, modificare ed eliminare sequenze cliccando direttamente sull'anteprima dello schermo.
* **Modalità Training**: consente di eseguire sessioni di prova senza registrazione dei risultati né feedback di esito in tempo reale.
* **Feedback audio sintetizzato**: generazione di toni distinti tramite **Web Audio API** senza dipendenze esterne.
* **Configurazione portabile `.INI`**: supporto per esportazione e importazione di parametri, profili colore e piani di modulazione tramite file `AVDESK_parametri_STIMOLAZIONI.ini` (con caricamento automatico dei valori predefiniti al primo avvio e pulsante di ripristino).
* **Analisi, mappa spaziale X-Y ed esportazione**:
  * Salvataggio automatico delle sessioni in `localStorage`.
  * **Mappa spaziale X-Y** interattiva su `<canvas>` per visualizzare la distribuzione degli stimoli (`Beccato`, `Distrattori`, `Falso Positivo`, `Timeout`, `Interrotto`) con tabella percentuale.
  * Esportazione dei riepiloghi e del log dettagliato per singolo stimolo (*trigger trace*) in formato **CSV** (separatore `;`, decimali con virgola e BOM UTF-8 per Excel).
* **Supporto multi-dispositivo**: utilizzabile sia da desktop (`Barra Spazio` per reagire, `Esc` per interrompere) sia da smartphone/tablet tramite tocco sullo schermo[cite: 1, 2, 4, 6, 8, 9, 12, 13].

---

## 🖥️ Panoramica dell'interfaccia

### Parametri e Piani di modulazione
La finestra **Parametri sessione** permette di gestire account, intervallo tra stimoli, timeout di reazione, numero di stimoli, distribuzione orizzontale, colore bersaglio, profilo colori, raggio LED, suono e import/export `.INI`.

![Parametri sessione AVDESK](assets/AVDESK_Parametri.png)

Dalla sezione **Piani di modulazione** è possibile selezionare uno dei piani predefiniti o comporne di nuovi scegliendo il colore dalla tavolozza e toccando l'anteprima.

![Editor piani di modulazione AVDESK](assets/AVDESK_Piani.png)

### Mappa spaziale della traccia e Informazioni
Al termine di una sessione (o dallo storico risultati) è possibile aprire il grafico con la distribuzione percentuale X-Y degli stimoli.

![Mappa spaziale posizione stimoli AVDESK](assets/AVDESK_Grafico.png)

In alto a sinistra sullo stage è presente il pulsante informativo (`i`) con i recapiti dell'autore e i dettagli di versione[cite: 1, 4, 8, 9, 10, 11, 12].

![Informazioni e contatti AVDESK](assets/AVDESK_info.png)[cite: 10]

---

## 📖 Guida rapida all'uso

1. **Account e-mail**: al primo avvio viene richiesta un'e-mail account (salvata in `localStorage` e registrata tramite RPC su Supabase quando configurato).
2. **Impostazione sessione**: apri **Parametri** (icona ingranaggio in alto a destra) per regolare tempi, colore bersaglio e modalità (*Random* oppure *Piano di modulazione*), quindi premi **Salva parametri**.
3. **Esecuzione**: premi **Avvia sessione** (dopo il countdown reagisci con **Barra Spazio** o **tocco** solo quando compare il colore bersaglio; premi **Esc** o **Termina** per fermarti in anticipo).
4. **Analisi**: consulta il riepilogo a fine sessione o apri **Risultati sessioni** (icona documento in alto) per visualizzare la **Mappa spaziale X-Y**, il dettaglio per stimolo o esportare i file **CSV**[cite: 1, 4, 8].

---

## ⚙️ Struttura del file `.INI`

Il file `AVDESK_parametri_STIMOLAZIONI.ini` organizza configurazione, percentuali colore e sequenze in sezioni leggibili[cite: 1, 2]:

```ini
[AVDESK]
version=1
timeLed=3000
timeoutBarra=2000
numStimoli=100
percSx=48
percCentro=4
raggio=20
suono=errore
autosave=true
trace=true
targetColor=rosso
randomLed=true
activePlanId=

[PROFILE]
rosso=66
grigio=0
nero=18
blu=16
giallo=0
verde=0
bianco=0

[PLANS]
count=1
[PLAN1]
id=esempio_id
name=PIANO_ESEMPIO
count=2
; formato stimolo: xPct;yPct;colore;fascia
s1=0.25;0.5;rosso;sx
s2=0.75;0.5;blu;dx
