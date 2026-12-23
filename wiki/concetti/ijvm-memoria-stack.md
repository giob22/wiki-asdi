---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["8-Il livello microarchitetturale - MIC1.pdf#page=1", "8-Il livello microarchitetturale - MIC1.pdf#page=2", "8-Il livello microarchitetturale - MIC1.pdf#page=3", "8-Il livello microarchitetturale - MIC1.pdf#page=4", "8-Il livello microarchitetturale - MIC1.pdf#page=5", "8-Il livello microarchitetturale - MIC1.pdf#page=6"]
---

# ISA IJVM e modello di memoria

## Definizione · [[8-Il livello microarchitetturale - MIC1.pdf#page=1|p. 1]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=6|6]]

Comprendere costanti, frame locali, operand stack e area metodi.

## Spiegazione · [[8-Il livello microarchitetturale - MIC1.pdf#page=1|p. 1]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=6|6]]

MIC-1 di Tanenbaum implementa IJVM, sottoinsieme della JVM per interi. La microarchitettura esplicita ciò che serve a implementare la ISA: registri, ALU e bus.
Memoria: constant pool con base CPP, non sovrascritta; local variable frame (LV punta alla base) con parametri e variabili; operand stack contiguo (SP punta in cima); method area byte-addressed, PC punta alla prossima istruzione. Le word sono 32 bit. Le variabili locali si accedono per offset rispetto a LV.

Esempio a1=a2+a3: ILOAD a2, ILOAD a3 mettono due operandi sullo stack, IADD li rimuove e deposita la somma, ISTORE a1 estrae il risultato nella variabile. BIPUSH carica immediato, LDC_W da pool; operazioni IADD/ISUB/IAND/IOR; GOTO e salti condizionati IFEQ/IFLT/IF_ICMPEQ; SWAP/DUP/POP; INVOKEVIRTUAL/IRETURN. Nessuna I/O nel set illustrato.

![[asdi-l15-8-il-p6.jpg]]

### La pila durante a1 = a2 + a3 · [[8-Il livello microarchitetturale - MIC1.pdf#page=3|p. 3]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=6|6]]

Nel disegno LV resta sulla prima variabile e SP inizialmente indica a3. Le due copie introdotte con ILOAD sono temporanee. I valori locali di a2 e a3 restano nelle loro posizioni.

| Operazione | Operandi sopra le variabili locali, dal basso | Posizione di SP |
|---|---|---|
| Prima del calcolo | nessuno | LV + 2 |
| ILOAD della seconda variabile | a2 | LV + 3 |
| ILOAD della terza variabile | a2, a3 | LV + 4 |
| IADD | a2 + a3 | LV + 3 |
| ISTORE della prima variabile | nessuno | LV + 2 |

ISTORE scrive la somma all'indirizzo LV. A fine espressione il puntatore della pila è tornato al punto di partenza.

La tabella ISA include anche NOP (0x00), IINC (0x84), che incrementa una variabile locale di una costante, e WIDE (0xC4), prefisso che estende a 16 bit l'indice dell'istruzione seguente. IFEQ e IFLT estraggono una parola per testarla rispetto a zero, IF_ICMPEQ ne estrae due per confrontarle.

> ⚠️ Contraddizione: il testo introduttivo indica al più un operando esplicito. La stessa tabella riporta IINC con due campi, varnum e const. Vanno distinti i campi dell'istruzione dagli operandi impliciti prelevati dalla pila.

![[asdi-l15-8-il-p5.jpg]]

## Perché importa

ISA stack-based, metodo e memoria, datapath MIC-1, microistruzioni, salto e microcodice IADD.

## Connessioni

- [[ijvm-invoke-return]] — argomento successivo.
- [[mic1-ijvm-lezione]] — contesto della lezione.

## Fonti · [[8-Il livello microarchitetturale - MIC1.pdf#page=1|p. 1]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=6|6]]

- [[mic1-ijvm-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
