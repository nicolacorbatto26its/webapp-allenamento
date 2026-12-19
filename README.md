# 🏋️ WebApp Allenamento — Torso & Limbs

Web app mobile-first per il tracciamento dei carichi, delle ripetizioni e dei tempi di recupero in palestra, basata su una scheda a rotazione **Torso / Limbs** su **12 settimane (S1–S12)**.

👉 **Apri l'app online:** [https://nicolacorbatto26its.github.io/webapp-allenamento/](https://nicolacorbatto26its.github.io/webapp-allenamento/)

---

## ✨ Funzionalità principali

* **Rotazione intelligente Torso / Limbs:** possibilità di impostare **2, 3 o 4 allenamenti a settimana** con ereditarietà automatica sulle settimane successive e alternanza continua tra le sedute (es. `1-2-1` → `2-1-2`).
* **Progressione su 12 settimane (S1–S12):** ogni esercizio mostra il riferimento alla sessione effettivamente precedente in cui erano stati registrati carichi o ripetizioni, includendo una seduta precedente nella stessa settimana e la sessione più recente tra settimane con frequenza diversa (2, 3 o 4 allenamenti).
* **Timer di recupero persistente (3 min):** barra fissa in basso con aggiunta rapida `+30s`, chiusura manuale e conteggio basato su timestamp reale (continua a funzionare correttamente anche uscendo dall'app o bloccando lo schermo).
* **Salvataggio locale e Backup:** tutti i dati (`kg`, `reps`, note esercizio, note seduta, spunte) restano salvati nel `localStorage` del dispositivo, con funzioni integrate di **Esporta backup**, **Importa backup** e **Azzera tutto**.
* **Installabile come App (PWA):** ottimizzata per smartphone e installabile direttamente sulla schermata Home.

---

## 📋 Struttura delle sedute

### Seduta 1 — Torso
1. **Shoulder press con manubri** — 1 serie · rec. 3 min
2. **Alzate laterali con manubri** — 2 serie · rec. 3 min
3. **Croci petto al macchinario** — 2 serie · rec. 3 min
4. **Lat pulldown** — 2 serie · rec. 3 min
5. **Spinte su panca inclinata alla Smith** — 1 serie · rec. 3 min
6. **Row al cavo presa stretta con presa supina** — 1 serie · rec. 3 min
7. **Kelso shrug con manubri** — 2 serie · rec. 3 min
8. **Reverse flies** — 1 serie · rec. 3 min

### Seduta 2 — Limbs
1. **Alzate Y ai cavi** — 1 serie · rec. 3 min
2. **Pushdown con vulken** — 2 serie · rec. 3 min
3. **Curl ai cavi** — 2 serie · rec. 3 min
4. **Squat** — 1 serie · rec. 3 min
5. **Stacchi rumeni** — 2 serie · rec. 3 min
6. **Leg extension** — 2 serie · rec. 3 min

---

## 🗂️ Struttura del progetto

* `index.html` — Struttura principale dell'interfaccia
* `style.css` — Stili responsivi mobile-first e palette colori
* `data.js` — Configurazione delle sedute e degli esercizi
* `app.js` — Logica applicativa, gestione `localStorage`, rotazione settimane e timer
* `manifest.json` & `sw.js` — Configurazione PWA per l'installazione su dispositivo
