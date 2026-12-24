---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["6-Protocolli di comunicazione.pdf#page=5", "6-Protocolli di comunicazione.pdf#page=6", "6-Protocolli di comunicazione.pdf#page=7"]
---

# Handshaking a due e tre segnali

## Definizione · [[6-Protocolli di comunicazione.pdf#page=5|p. 5]]–[[6-Protocolli di comunicazione.pdf#page=7|7]]

Spiegare differenza fra consenso alla richiesta e completamento dell'operazione.

## Spiegazione · [[6-Protocolli di comunicazione.pdf#page=5|p. 5]]–[[6-Protocolli di comunicazione.pdf#page=7|7]]

- Handshake TX semplice: A presenta dato sul bus, invia strobe/leggi; B legge e risponde ACK. Due messaggi di sincronizzazione.
- TX completo: A presenta dato, alza REQ; B risponde ACK di disponibilità; elabora e invia DONE al termine. ACK non garantisce elaborazione già finita.
- RX completo: A manda REQ; B conferma ACK; prepara dato sul bus e invia strobe che ne valida la consegna.
- Nell'esempio semisincrono B può chiedere ad A di aspettare (wait) anche se condividono il clock. Un messaggio non obbliga un filo fisico distinto.

![[asdi-l12-6-protocolli-p6-fig1.png]]

## Perché importa

Protocolli sincroni, asincroni e semisincroni, handshaking e tempificazione degli eventi.

## Connessioni

- [[modelli-protocolli]] — argomento precedente.
- [[handshake-temporizzazione]] — argomento successivo.
- [[protocolli-comunicazione-lezione]] — contesto della lezione.

## Fonti · [[6-Protocolli di comunicazione.pdf#page=5|p. 5]]–[[6-Protocolli di comunicazione.pdf#page=7|7]]

- [[protocolli-comunicazione-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
