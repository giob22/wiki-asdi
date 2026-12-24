---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["7-Interfaccia seriale.pdf#page=6", "7-Interfaccia seriale.pdf#page=7", "7-Interfaccia seriale.pdf#page=8"]
---

# Ricezione UART: campionamento, errori e interrupt

## Definizione · [[7-Interfaccia seriale.pdf#page=6|p. 6]]–[[7-Interfaccia seriale.pdf#page=8|8]]

Ricostruire il campionamento a centro bit e distinguere le condizioni di errore.

## Spiegazione · [[7-Interfaccia seriale.pdf#page=6|p. 6]]–[[7-Interfaccia seriale.pdf#page=8|8]]

Il ricevitore rileva il fronte di start e campiona a frequenza multipla del baud, spesso 16× o 64×. Con 16× attende 8 tick per il centro dello start, poi 16 per il centro di ogni bit successivo. Questo massimizza il margine rispetto ai bordi e permette di riallinearsi a ogni frame.

| Errore | Causa |
|---|---|
| Overrun | nuovo dato arriva prima del consumo del precedente |
| Framing | stop bit non alto all'istante previsto |
| Parità | incoerenza fra parità attesa e ricevuta |

L'IRQ di ricezione segnala frame ricevuto; l'IRQ TX segnala che il buffer è vuoto perché il dato è stato trasferito nello shift register, non necessariamente trasmissione fisica conclusa.

![[asdi-l13-7-interfaccia-p6-fig1.png]]

### Dal fronte di start alla diagnosi di errore · [[7-Interfaccia seriale.pdf#page=6|p. 6]]–[[7-Interfaccia seriale.pdf#page=8|8]]

A 9600 baud il riferimento a 16× produce 153600 impulsi al secondo. Un tick dura circa 6,51 μs. Il centro dello start cade dopo 8 tick e quello del dato di indice k dopo 8 + 16 × (k + 1) tick. Nel frame 8N1 il dato 0 si campiona al tick 24, il dato 7 al tick 136 e lo stop al tick 152. A 64× il centro dello start cade al tick 32 e si procede a intervalli di 64.

La distinzione tra errori segue i punti del percorso. Con RX basso al centro dello stop manca la chiusura del frame. Con parità abilitata si confronta il bit ricevuto con quello calcolato. Un dato ricevuto correttamente può comunque andare perso se il precedente è ancora in attesa di lettura. In quest'ultimo caso va esaminato il tempo di servizio del ricevitore.

## Perché importa

Frame asincrono, oversampling, errori e interrupt, RS232, controllori UART e USART.

## Connessioni

- [[uart-frame]] — argomento precedente.
- [[rs232-e-ttl]] — argomento successivo.
- [[interfaccia-seriale-lezione]] — contesto della lezione.

## Fonti · [[7-Interfaccia seriale.pdf#page=6|p. 6]]–[[7-Interfaccia seriale.pdf#page=8|8]]

- [[interfaccia-seriale-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
