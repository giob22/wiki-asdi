---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["7-Controllo cablato e microprogrammato.pdf#page=9", "7-Controllo cablato e microprogrammato.pdf#page=10", "7-Controllo cablato e microprogrammato.pdf#page=11", "7-Controllo cablato e microprogrammato.pdf#page=12"]
---

# Controllo della CPU, bus e control word

## Definizione · [[7-Controllo cablato e microprogrammato.pdf#page=9|p. 9]]–[[7-Controllo cablato e microprogrammato.pdf#page=12|12]]

Confrontare sequencer cablato e micro-routine per ogni istruzione ISA.

## Spiegazione · [[7-Controllo cablato e microprogrammato.pdf#page=9|p. 9]]–[[7-Controllo cablato e microprogrammato.pdf#page=12|12]]

Controllo cablato: rete logica per generare i comandi delle istruzioni; segnali funzione di opcode, modo d'indirizzamento, condition code, stato. Rapido, più costoso da estendere; tipicamente associato a RISC. Il sequencer può essere un contatore di fase. Controllo microprogrammato: sequenza di CW per ogni istruzione (micro-routine), Control Store contiene tutte le micro-routine; più flessibile, richiede accessi alla memoria di controllo.

Nel datapath a bus unico ogni registro bidirezionale ha due controlli indipendenti Rin e Rout; solo una sorgente alla volta deve pilotare il bus, molte destinazioni possono leggere. Y e Z sono registri temporanei dell'ALU; MAR/MDR gestiscono memoria; IR contiene istruzione; PC il prossimo indirizzo.

![[asdi-l14-7-controllo-p11-fig1.png]]

### Seguire un trasferimento sul bus unico · [[7-Controllo cablato e microprogrammato.pdf#page=9|p. 9]]–[[7-Controllo cablato e microprogrammato.pdf#page=12|12]]

Un segnale out seleziona chi pilota il bus. Un segnale in abilita il registro che ne campiona il valore. Per combinare due operandi, il primo attraversa il bus e viene conservato in Y. Solo dopo si seleziona la sorgente del secondo. La ALU dispone così dei due ingressi contemporaneamente. Z trattiene il risultato finché il bus è libero e può riportarlo nel registro di destinazione.

La rete cablata produce direttamente questa successione in funzione di istruzione e fase. Nella versione microprogrammata ogni parola di controllo determina quali segnali attivare insieme e il sequenziatore sceglie la parola successiva.

![[asdi-l14-7-controllo-p10-fig1.png]]

![[asdi-l14-7-controllo-p12-fig1.png]]

![[asdi-l14-7-controllo-p12-fig2.png]]

## Perché importa

Unità di controllo, esempio A mod B, microfasi CPU, control store e codifica della control word.

## Connessioni

- [[controllo-microprogrammato-mod]] — argomento precedente.
- [[cpu-microfasi-add]] — argomento successivo.
- [[controllo-cablato-microprogrammato-lezione]] — contesto della lezione.

## Fonti · [[7-Controllo cablato e microprogrammato.pdf#page=9|p. 9]]–[[7-Controllo cablato e microprogrammato.pdf#page=12|12]]

- [[controllo-cablato-microprogrammato-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
