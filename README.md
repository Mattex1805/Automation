# Automation
# Amazon Product Ranking Bot

Robot UiPath che cerca prodotti su Amazon, li confronta con un punteggio
qualità/prezzo e salva la classifica su Google Sheet.

## Il problema
Confrontare manualmente più prodotti su Amazon (prezzo, valutazione,
numero di recensioni) richiede tempo ed è soggettivo. Questo robot
automatizza la raccolta dei dati e la scelta del prodotto migliore.

## La soluzione
1. **Input**: parametri letti da `Config.xlsx` (caricati in un dizionario)
2. **Elaborazione**:
   - apertura di Amazon e ricerca del prodotto (workflow `Apri_Amazon`)
   - estrazione dei primi 10 risultati in una DataTable
     (Nome, Link, Valutazione, Prezzo, Recensioni)
   - calcolo del punteggio qualità/prezzo per ogni riga
   - ordinamento e creazione della classifica
3. **Output**: classifica scritta su Google Sheet

## Strumenti
UiPath Studio · Google Sheets · Excel (configurazione)

## Gestione degli errori
Il flusso principale è racchiuso in un Try Catch nel `Main`, così il robot
gestisce eventuali problemi (pagina non caricata, elemento non trovato)
senza interrompersi in modo incontrollato.

## Risultato
[Aggiungi un dato reale, es. "Confronto di 10 prodotti in X minuti
invece di Y manualmente"]

## Come usarlo
1. Apri il progetto in UiPath Studio
2. Modifica `Config.xlsx` con la ricerca desiderata
3. Collega il tuo Google Sheet (nessuna credenziale è inclusa nel repo
4. Avvia il robot dal `Main`

## Possibili miglioramenti
- Logging più dettagliato degli errori
- Notifica via email a fine esecuzione
- Ricerca su più categorie di prodotti

## Screenshot
[Workflow])
<img width="2046" height="972" alt="Screenshot 2026-12-12 113927" src="https://github.com/user-attachments/assets/ac059deb-7446-4363-8e9e-f81f3b75225e" />
<img width="2045" height="952" alt="Screenshot 2026-12-12 113946" src="https://github.com/user-attachments/assets/a4104e17-2325-4432-baad-650d45c3ce0f" />
<img width="2050" height="985" alt="Screenshot 2026-12-12 114025" src="https://github.com/user-attachments/assets/54e1b90a-2944-4840-b55b-6bdf2bb98e13" />
<img width="2052" height="983" alt="Screenshot 2026-12-12 114208" src="https://github.com/user-attachments/assets/d8082422-5c31-4695-9ad8-d5260981166e" />
<img width="2055" height="988" alt="Screenshot 2026-12-12 114410" src="https://github.com/user-attachments/assets/76ec919e-be07-496c-823c-d8b82e62e4b0" />
<img width="2051" height="991" alt="Screenshot 2026-12-12 114427" src="https://github.com/user-attachments/assets/ef8d88ee-4e58-49e5-8fbd-49502d8bcba0" />
<img width="2047" height="976" alt="Screenshot 2026-12-12 114500" src="https://github.com/user-attachments/assets/011d0f80-29df-49b8-8a11-825fa47fc3cc" />
<img width="2047" height="987" alt="Screenshot 2026-12-12 114233" src="https://github.com/user-attachments/assets/4a84de81-a874-486e-82e2-4c88f8489042" />
<img width="2042" height="953" alt="Screenshot 2026-12-12 114256" src="https://github.com/user-attachments/assets/74812d1c-5f6f-41da-93ac-a735f1714fe4" />
<img width="2050" height="991" alt="Screenshot 2026-12-12 114311" src="https://github.com/user-attachments/assets/672030cc-d847-4026-a568-d7c0953830f2" />
[Classifica su Google Sheet]<img width="2416" height="1102" alt="Screenshot 2026-12-12 113654" src="https://github.com/user-attachments/assets/96831d27-4eea-499c-9b0c-3f6745fb76f4" />
