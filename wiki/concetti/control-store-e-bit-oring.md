---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["7-Controllo cablato e microprogrammato.pdf#page=15", "7-Controllo cablato e microprogrammato.pdf#page=16", "7-Controllo cablato e microprogrammato.pdf#page=17", "7-Controllo cablato e microprogrammato.pdf#page=18"]
---

# Control store, microprogrammazione orizzontale, verticale e bit-ORing

## Definizione · [[7-Controllo cablato e microprogrammato.pdf#page=15|p. 15]]–[[7-Controllo cablato e microprogrammato.pdf#page=18|18]]

Organizzare microistruzioni, salti e codifica compatta.

## Spiegazione · [[7-Controllo cablato e microprogrammato.pdf#page=15|p. 15]]–[[7-Controllo cablato e microprogrammato.pdf#page=18|18]]

Il microPC seleziona CW; un generatore indirizza l'inizio della micro-routine secondo l'opcode; un meccanismo modifica il flusso per salti.
- Orizzontale: un bit/signal, decodifica semplice, parole lunghe e sparse.
- Verticale: gruppi di segnali mutuamente esclusivi codificati. Ad esempio 16 operazioni ALU richiedono 4 bit anziché 16, più decoder. Un raggruppamento estremo minimizza la memoria a costo di decodifica più complessa.
- Per ridurre duplicazioni nella Control Store, condividere microfasi comuni (fetch, indirizzamento), oppure includere il next address nella CW.
- Bit-ORing: microistruzione a x60=01100000 e altra a x64=01100100 differiscono per un bit; arrivando da x5C alla successiva x60 si può cambiare soltanto il bit di peso 4 con OR se l'indirizzamento è indiretto. La logica di salto resta piccola.

![[asdi-l14-7-controllo-p15-fig1.png]]

### Calcolare il prossimo microindirizzo · [[7-Controllo cablato e microprogrammato.pdf#page=16|p. 16]]–[[7-Controllo cablato e microprogrammato.pdf#page=18|18]]

La memoria è indirizzata a byte e una microistruzione occupa quattro byte. Da 0x5C si avanza quindi a 0x60. La condizione di indirizzamento produce una maschera da combinare con OR.

| Modo | Indirizzo sequenziale | Maschera | Prossimo indirizzo |
|---|---|---|---|
| Immediato | 0110 0000 | 0000 0000 | 0110 0000 = 0x60 |
| Indiretto | 0110 0000 | 0000 0100 | 0110 0100 = 0x64 |

Il terzo bit da destra pesa quattro. Deve valere zero nella destinazione di base perché la OR può portarlo a uno, ma non può azzerarlo. La scelta degli indirizzi permette di condividere il prefisso della microroutine e separare soltanto le fasi che dipendono dal modo di indirizzamento.

## Perché importa

Unità di controllo, esempio A mod B, microfasi CPU, control store e codifica della control word.

## Connessioni

- [[cpu-microfasi-add]] — argomento precedente.
- [[controllo-cablato-microprogrammato-lezione]] — contesto della lezione.

## Fonti · [[7-Controllo cablato e microprogrammato.pdf#page=15|p. 15]]–[[7-Controllo cablato e microprogrammato.pdf#page=18|18]]

- [[controllo-cablato-microprogrammato-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
