---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["8-Il livello microarchitetturale - MIC1.pdf#page=15", "8-Il livello microarchitetturale - MIC1.pdf#page=16", "8-Il livello microarchitetturale - MIC1.pdf#page=17", "8-Il livello microarchitetturale - MIC1.pdf#page=18"]
---

# Control store e logica JAM

## Definizione · [[8-Il livello microarchitetturale - MIC1.pdf#page=15|p. 15]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=18|18]]

Spiegare codifica della CW, MPC e salti su condizione/opcode.

## Spiegazione · [[8-Il livello microarchitetturale - MIC1.pdf#page=15|p. 15]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=18|18]]

Datapath: 9 controlli destinazione C, 9 possibili sorgenti B, 8 controlli ALU/shifter, 2 read/write MAR/MDR e fetch (29 segnali diretti). Poiché le sorgenti B sono mutuamente esclusive, 9 segnali diventano campo di 4 bit: 24 bit di controllo datapath. Con NEXT (9 bit) e JAM (3) si ottiene CW da 36 bit.

Control Store: 512 parole ×36. MPC indirizza MIR (microistruzione corrente). L'entry di una micro-routine ISA si colloca a indirizzo corrispondente all'opcode, es. IADD 0x60.
I bit meno significativi del prossimo MPC sono NEXT oppure NEXT OR MBR se JMPC=1: dispatch multiway. Il bit più significativo è
$$
MPC_{\mathrm{msb}}=Addr_{\mathrm{msb}}\lor(Z\land JAMZ)\lor(N\land JAMN).
$$
Qui le operazioni sono booleane. Consente salto condizionato verso il corrispondente indirizzo nell'altra metà della control store. Il diagramma completo connette MIR, decodifica, ALU e logica dei salti.

![[asdi-l15-8-il-p16-fig1.png]]

![[asdi-l15-8-il-p16-fig2.png]]

![[asdi-l15-8-il-p18-fig1.png]]

### Decodifica della parola e scelta della prossima microroutine · [[8-Il livello microarchitetturale - MIC1.pdf#page=15|p. 15]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=18|18]]

| Posizioni nella figura | Larghezza | Funzione |
|---|---|---|
| 0–8 | 9 | NEXT, indirizzo base |
| 9–11 | 3 | JMPC, JAMN, JAMZ |
| 12–19 | 8 | due comandi dello shifter e sei della ALU |
| 20–28 | 9 | abilitazioni delle destinazioni sul bus C |
| 29–31 | 3 | Write, Read, Fetch |
| 32–35 | 4 | selezione della sorgente B |

Tre bit distinguerebbero otto sorgenti, quindi per nove scelte ne servono quattro. Le destinazioni invece possono essere abilitate insieme, come MAR e SP durante IADD1. Il totale è 9 + 3 + 8 + 9 + 3 + 4 = 36 bit. Con nove bit di indirizzo si selezionano 512 parole, per 18432 bit di memoria di controllo.

Per il dispatch di IADD si parte da NEXT azzerato e da MBR = 0110 0000. Con JMPC attivo gli otto bit bassi diventano 0110 0000. Lasciando il bit alto a zero si ottiene 0x060. Un salto condizionato che forza il bit alto a uno mantiene gli otto bit bassi e aumenta l'indirizzo di 256. Se il bit alto era già uno, la OR lo lascia invariato.

> ⚠️ Contraddizione: nello schema della parola le etichette BUS C e ALU sotto i campi centrali risultano scambiate rispetto ai segnali elencati. SLL8, SRA1 e i sei ingressi di controllo appartengono al campo da otto bit. I nove nomi dei registri identificano le destinazioni C. Nella slide dei salti alcune righe scrivono MBR[0] anziché MPC[0]. La formula conclusiva e il circuito calcolano il bit alto di MPC.

## Perché importa

ISA stack-based, metodo e memoria, datapath MIC-1, microistruzioni, salto e microcodice IADD.

## Connessioni

- [[mic1-datapath-alu]] — argomento precedente.
- [[mic1-tempificazione-e-iadd]] — argomento successivo.
- [[mic1-ijvm-lezione]] — contesto della lezione.

## Fonti · [[8-Il livello microarchitetturale - MIC1.pdf#page=15|p. 15]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=18|18]]

- [[mic1-ijvm-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
