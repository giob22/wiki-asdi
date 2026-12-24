---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["8-Il livello microarchitetturale - MIC1.pdf#page=11", "8-Il livello microarchitetturale - MIC1.pdf#page=12", "8-Il livello microarchitetturale - MIC1.pdf#page=13", "8-Il livello microarchitetturale - MIC1.pdf#page=14"]
---

# Datapath, ALU e porte memoria

## Definizione · [[8-Il livello microarchitetturale - MIC1.pdf#page=11|p. 11]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=14|14]]

Distinguere bus B, H, C, ALU, shifter e i registri.

## Spiegazione · [[8-Il livello microarchitetturale - MIC1.pdf#page=11|p. 11]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=14|14]]

Al MIC-1 appartengono ALU e registri a 32 bit. Il bus B seleziona un registro sorgente, H è l'altro operando dell'ALU, bus C trasporta il risultato verso una o più destinazioni. F0/F1 selezionano operazione, ENA/ENB abilitano ingressi, INVA inverte H, INC incrementa; N e Z segnalano negativo/nullo. Per operazioni a due sorgenti, caricare prima il primo valore in H, poi leggere il secondo su B. Shifter SLL8: shift logico sinistro di 8; SRA1 aritmetico destro di 1 conservando il segno.

Registri: CPP,LV,SP per memoria; PC istruzioni; MAR indirizzo dati, MDR word; TOS cima stack, OPC temporaneo, MBR byte istruzione. MAR non scrive su B, MBR non viene caricato da C.
Due porte memoria: word-port MAR/MDR a 32 bit e byte-port PC/MBR a 8 bit. MAR viene tradotto in byte address spostando due posizioni (4 byte/word); MBR può essere esteso con o senza segno su B.

![[asdi-l15-8-il-p12-fig1.png]]

![[asdi-l15-8-il-p12-fig2.png]]

![[asdi-l15-8-il-p14-fig1.png]]

![[asdi-l15-8-il-p14-fig2.png]]

### Come leggere la tabella dei sei comandi ALU · [[8-Il livello microarchitetturale - MIC1.pdf#page=11|p. 11]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=14|14]]

L'ordine delle colonne è F0, F1, ENA, ENB, INVA, INC. Si parte dalla scelta dell'operazione e degli ingressi abilitati. L'inversione riguarda il lato A, alimentato da H. L'incremento aggiunge uno.

| Comandi | Risultato | Lettura |
|---|---|---|
| 01 01 0 0 | B | inoltra la sorgente di B |
| 11 11 0 0 | A + B | abilita entrambi gli ingressi |
| 11 11 1 1 | B − A | somma a B il complemento di A più uno |
| 11 01 1 1 | B − 1 secondo la figura | combinazione da verificare, vedi sotto |
| 00 11 0 0 | A AND B | congiunzione bit a bit |
| 01 11 0 0 | A OR B | disgiunzione bit a bit |

> ⚠️ Contraddizione: la riga B−1 della tabella mostra INC = 1. Con ENA = 0 e INVA = 1 si ottengono tutti uno sul primo ingresso, cioè −1. Aggiungendo anche INC si avrebbe B−1+1 = B. Per ottenere B−1 dalla logica descritta, la combinazione coerente è 11 01 1 0. La distinzione è importante nel decremento di SP.

Per IADD servono in successione B−1, B e A+B. Lo shifter segue la ALU. La destinazione sul bus C si sceglie indipendentemente dall'operazione.

**Indirizzi.** Per una parola di quattro byte il bus fisico usa i trenta bit bassi di MAR seguiti da due zeri. Questo realizza la moltiplicazione per quattro sulla larghezza disponibile. PC indirizza già il singolo byte. Quando MBR alimenta B, la modalità MBRU riempie i 24 bit alti con zeri, la modalità con segno replica il bit 7.

## Perché importa

ISA stack-based, metodo e memoria, datapath MIC-1, microistruzioni, salto e microcodice IADD.

## Connessioni

- [[ijvm-invoke-return]] — argomento precedente.
- [[mic1-control-word]] — argomento successivo.
- [[mic1-ijvm-lezione]] — contesto della lezione.

## Fonti · [[8-Il livello microarchitetturale - MIC1.pdf#page=11|p. 11]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=14|14]]

- [[mic1-ijvm-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
