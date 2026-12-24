---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["8-Il livello microarchitetturale - MIC1.pdf#page=19", "8-Il livello microarchitetturale - MIC1.pdf#page=20", "8-Il livello microarchitetturale - MIC1.pdf#page=21", "8-Il livello microarchitetturale - MIC1.pdf#page=22"]
---

# Ciclo del datapath, MAL e IADD

## Definizione · [[8-Il livello microarchitetturale - MIC1.pdf#page=19|p. 19]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=22|22]]

Seguire propagazione, aggiornamento al fronte e microistruzioni legali.

## Spiegazione · [[8-Il livello microarchitetturale - MIC1.pdf#page=19|p. 19]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=22|22]]

Il ciclo usa clock asimmetrico: fronte discesa inizia ciclo; Δw legge MIR e stabilizza controllo, Δx seleziona B, Δy elabora ALU/shifter, Δz stabilizza C e memoria. Fronte salita carica registri, N/Z e risposte della memoria avviate nel ciclo precedente; aggiornamento MPC quando MBR è disponibile.

Nel ciclo fetch istruzione: PC avanza, fetch legge un byte in MBR, dispatch tramite opcode, micro-routine, ritorno al fetch. Read è una word in MDR; fetch un byte in MBR. MAL rappresenta microoperazioni legali, non si possono scegliere simultaneamente SP e MDR come due sorgenti su B: uno deve passare prima da H.

IADD:
1. MAR=SP=SP−1; rd. Punta al penultimo operando e legge dalla memoria. L'operazione termina solo quando MDR riceve il dato nel ciclo successivo.
2. H=TOS. Si copia il precedente top in H mentre attende la memoria.
3. MDR=TOS=MDR+H; wr. Somma i due valori, deposita il risultato sulla nuova cima, lo registra anche in memoria; torna a Main1.
SP diminuisce di uno per due operandi rimpiazzati da un risultato. Esempio top 7, sotto 5: dopo IADD si ha 12 in TOS e SP ridotto di uno.

**Traccia di IADD.** Chiamiamo x la vecchia cima e y la parola subito sotto.

```text
IADD1  MAR=SP=SP-1; Read
IADD2  H=TOS
IADD3  MDR=TOS=MDR+H; Write; goto MAIN1
```

1. La ALU calcola B−1. SP scende di una parola e MAR riceve lo stesso indirizzo. La lettura di y parte a fine ciclo.
2. Durante l'attesa, H conserva x prelevato da TOS. A fine ciclo MDR riceve y.
3. La ALU somma MDR e H. TOS e MDR ricevono y+x, la scrittura aggiorna la parola indirizzata da MAR e il controllo torna a MAIN1. La pila ha perso una posizione e TOS è di nuovo coerente con la memoria.

![[asdi-l15-8-il-p19-fig1.png]]

Con SOURCE sul bus B e H sull’altro ingresso, le espressioni ammesse per DEST nella tabella MAL di p. 21 sono le seguenti.

| Famiglia | Espressioni |
|---|---|
| Trasferimento e complemento bit a bit | H, SOURCE, NOT H, NOT SOURCE |
| Somma | H + SOURCE, H + SOURCE + 1, H + 1, SOURCE + 1 |
| Differenza e negazione aritmetica | SOURCE − H, SOURCE − 1, −H |
| Logica | H AND SOURCE, H OR SOURCE |
| Costante | 0, 1, −1 |

### Controllare la legalità di una riga MAL · [[8-Il livello microarchitetturale - MIC1.pdf#page=19|p. 19]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=22|22]]

Per ogni riga individua una sola sorgente su B, l'eventuale uso di H e tutte le destinazioni che ricevono lo stesso risultato su C. L'operazione MDR = SP + MDR richiederebbe due sorgenti simultanee su B. La si scompone in due cicli.

```text
H = SP
MDR = H + MDR
```

Nel primo ciclo B porta SP, la ALU lo trasferisce e C carica H. Nel secondo B porta MDR mentre H fornisce l'altro addendo. L'uscita della ALU ritorna in MDR. In IADD3 la scrittura contemporanea di TOS e MDR è invece lecita perché entrambi ricevono la medesima somma.

> ⚠️ Contraddizione: nella lista MAL compaiono OC, SO e MAP. Confrontando le sigle con lo schema del datapath si riconoscono PC, SP e MAR. Le nove selezioni di B comprendono due letture dello stesso byte, MBR e MBRU. H è collegato direttamente al lato A.

## Perché importa

ISA stack-based, metodo e memoria, datapath MIC-1, microistruzioni, salto e microcodice IADD.

## Connessioni

- [[mic1-control-word]] — argomento precedente.
- [[mic1-ijvm-lezione]] — contesto della lezione.

## Fonti · [[8-Il livello microarchitetturale - MIC1.pdf#page=19|p. 19]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=22|22]]

- [[mic1-ijvm-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
