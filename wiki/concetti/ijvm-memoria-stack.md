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

| Opcode esadecimale | Istruzione e operandi | Effetto |
|---|---|---|
| 10 | BIPUSH byte | Inserisce il byte in pila |
| 59 | DUP | Duplica la cima |
| A7 | GOTO offset | Salta senza condizione |
| 60 | IADD | Sostituisce due parole con la somma |
| 7E | IAND | Calcola AND delle due parole |
| 99 | IFEQ offset | Estrae e salta se zero |
| 9B | IFLT offset | Estrae e salta se negativo |
| 9F | IF_ICMPEQ offset | Estrae due parole e salta se uguali |
| 84 | IINC varnum const | Aggiunge una costante alla variabile locale |
| 15 | ILOAD varnum | Inserisce la variabile locale in pila |
| B6 | INVOKEVIRTUAL disp | Invoca un metodo |
| 80 | IOR | Calcola OR delle due parole |
| AC | IRETURN | Ritorna con un intero |
| 36 | ISTORE varnum | Estrae e salva nella variabile locale |
| 64 | ISUB | Sottrae la cima dalla parola sottostante |
| 13 | LDC_W index | Inserisce una costante del pool |
| 00 | NOP | Nessuna operazione |
| 57 | POP | Elimina la cima |
| 5F | SWAP | Scambia le due parole superiori |
| C4 | WIDE | Estende l’indice successivo a 16 bit |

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

![[asdi-l15-8-il-p5-fig1.png]]

## Perché importa

ISA stack-based, metodo e memoria, datapath MIC-1, microistruzioni, salto e microcodice IADD.

## Connessioni

- [[ijvm-invoke-return]] — argomento successivo.
- [[mic1-ijvm-lezione]] — contesto della lezione.

## Fonti · [[8-Il livello microarchitetturale - MIC1.pdf#page=1|p. 1]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=6|6]]

- [[mic1-ijvm-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
