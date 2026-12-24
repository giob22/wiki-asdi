---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["7-Interfaccia seriale.pdf#page=1", "7-Interfaccia seriale.pdf#page=2", "7-Interfaccia seriale.pdf#page=3", "7-Interfaccia seriale.pdf#page=4", "7-Interfaccia seriale.pdf#page=5"]
---

# Comunicazione seriale e frame UART

## Definizione · [[7-Interfaccia seriale.pdf#page=1|p. 1]]–[[7-Interfaccia seriale.pdf#page=5|5]]

Definire duplex, baud rate e framing asincrono.

## Spiegazione · [[7-Interfaccia seriale.pdf#page=1|p. 1]]–[[7-Interfaccia seriale.pdf#page=5|5]]

Trasmissione un bit alla volta: riduce le linee rispetto al bus parallelo. Sincrona con clock comune, asincrona con protocollo e riferimento locale. Simplex: una direzione; half duplex: entrambe per turni; full duplex: trasmettere e ricevere simultaneamente.

I parametri devono essere concordati: velocità, lunghezza del dato, ordine dei bit, start/stop e eventuale parità. UART usa TX, RX e GND; normalmente trasmette LSB-first. Linea idle alta, start=0, 5–9 bit dati, parità opzionale, uno o due stop=1. Configurazione 8N1: 1 start + 8 dati + nessuna parità + 1 stop = 10 bit; a 9600 bit/s il frame dura 10/9600 s ≃1,042 ms e la capacità utile massima è 7680 bit/s. I dispositivi devono condividere il baud concordato: la differenza massima del 10% indicata nella slide non va interpretata come garanzia universale, dipende dai tempi di campionamento e dal frame.

![[asdi-l13-7-interfaccia-p5-fig1.png]]

### Parametri da concordare prima dello start · [[7-Interfaccia seriale.pdf#page=3|p. 3]]–[[7-Interfaccia seriale.pdf#page=5|5]]

Le velocità elencate sono 1200, 2400, 4800, 9600, 57600 e 115200 baud. Nella trasmissione binaria illustrata si invia un bit per simbolo. La prima lista indica 5, 6, 7 e 8 bit di dato tipici. Il disegno del frame contempla anche 9 bit. Il numero di bit di dato esclude start, eventuale parità e stop.

Con 8N1 a 9600 baud ogni bit occupa circa 104,17 μs. Dieci intervalli per carattere danno al massimo 960 caratteri al secondo a linea continuamente occupata. Il rapporto utile è 8/10. Il ricevitore deve conoscere anche l'ordine dei bit per ricostruire il carattere.

## Perché importa

Frame asincrono, oversampling, errori e interrupt, RS232, controllori UART e USART.

## Connessioni

- [[uart-campionamento-errori]] — argomento successivo.
- [[interfaccia-seriale-lezione]] — contesto della lezione.

## Fonti · [[7-Interfaccia seriale.pdf#page=1|p. 1]]–[[7-Interfaccia seriale.pdf#page=5|5]]

- [[interfaccia-seriale-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
