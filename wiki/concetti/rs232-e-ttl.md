---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["7-Interfaccia seriale.pdf#page=9", "7-Interfaccia seriale.pdf#page=10", "7-Interfaccia seriale.pdf#page=11", "7-Interfaccia seriale.pdf#page=12"]
---

# Livelli elettrici, RS232 e handshaking hardware

## Definizione · [[7-Interfaccia seriale.pdf#page=9|p. 9]]–[[7-Interfaccia seriale.pdf#page=12|12]]

Distinguere il controller UART dalla specifica elettrica e dal cablaggio.

## Spiegazione · [[7-Interfaccia seriale.pdf#page=9|p. 9]]–[[7-Interfaccia seriale.pdf#page=12|12]]

TTL: livelli logici vicino a 0 e Vcc (esempi 3,3–5 V). RS232: livello 0 positivo +3…+15 V, livello 1 negativo −3…−15 V, con migliore tolleranza al rumore. Non collegare direttamente livelli incompatibili. UART definisce framing, caratteri e ordine dei bit, RS232 anche livelli, pin e connettori fisici DE-9/DB-25.
DTE e DCE si collegano secondo lo standard; DTR/DSR stabiliscono la disponibilità/collegamento, RTS/CTS gestiscono flusso, DCD segnala portante e RI chiamata in arrivo. Un null modem consente comunicazione fra due DTE: nel caso minimo si incrociano TX/RX e si condivide GND.

![[asdi-l13-7-interfaccia-p11-fig1.png]]

![[asdi-l13-7-interfaccia-p11-fig2.png]]

![[asdi-l13-7-interfaccia-p12-fig1.png|525]]

### Leggere il connettore dal lato DTE · [[7-Interfaccia seriale.pdf#page=11|p. 11]]–[[7-Interfaccia seriale.pdf#page=12|12]]

| Pin DE-9 | Segnale | Direzione rispetto al DTE |
|---|---|---|
| 1 | CD | ingresso, portante |
| 2 | RD | ingresso dati |
| 3 | TD | uscita dati |
| 4 | DTR | uscita, terminale pronto |
| 5 | GND | riferimento comune |
| 6 | DSR | ingresso, apparato pronto |
| 7 | RTS | uscita, richiesta di invio |
| 8 | CTS | ingresso, consenso all'invio |
| 9 | RI | ingresso, chiamata in arrivo |

Nel diagramma DTR e DSR rimangono attivi per la sessione. All'interno di quella finestra RTS e CTS cambiano più volte. Una connessione già stabilita può dunque attraversare intervalli nei quali manca il consenso a inviare. Nel collegamento minimo tra due DTE, TD di ciascun terminale arriva a RD dell'altro, quindi si incrociano 3 e 2 e si collega 5 a 5.

## Perché importa

Frame asincrono, oversampling, errori e interrupt, RS232, controllori UART e USART.

## Connessioni

- [[uart-campionamento-errori]] — argomento precedente.
- [[uart-architettura]] — argomento successivo.
- [[interfaccia-seriale-lezione]] — contesto della lezione.

## Fonti · [[7-Interfaccia seriale.pdf#page=9|p. 9]]–[[7-Interfaccia seriale.pdf#page=12|12]]

- [[interfaccia-seriale-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
