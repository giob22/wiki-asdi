---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["6-Protocolli di comunicazione.pdf#page=1", "6-Protocolli di comunicazione.pdf#page=2", "6-Protocolli di comunicazione.pdf#page=3", "6-Protocolli di comunicazione.pdf#page=4"]
---

# Regole e modelli della comunicazione

## Definizione · [[6-Protocolli di comunicazione.pdf#page=1|p. 1]]–[[6-Protocolli di comunicazione.pdf#page=4|4]]

Distinguere validazione del dato tramite tempo condiviso o eventi.

## Spiegazione · [[6-Protocolli di comunicazione.pdf#page=1|p. 1]]–[[6-Protocolli di comunicazione.pdf#page=4|4]]

Un protocollo definisce come entità comunicanti scambiano dati e controllo (esempio CPU-memoria). A può depositare un dato e asserire strobe: B legge un nuovo valore soltanto quando strobe lo segnala. Con riferimento temporale comune B può campionare al fronte noto.

- Asincrono: richiesta e risposta sono definiti come eventi. Gli eventi possono essere rilevati a livello di segnale oppure campionati su clock locali.
- Sincrono: unità con riferimento temporale comune noto; eventuali controlli hanno significato in relazione al fronte comune.
- Semisincrono: tempo comune, ma controllo aggiuntivo quando un dispositivo non è pronto: può inviare wait.

## Perché importa

Protocolli sincroni, asincroni e semisincroni, handshaking e tempificazione degli eventi.

## Connessioni

- [[protocolli-handshake]] — argomento successivo.
- [[protocolli-comunicazione-lezione]] — contesto della lezione.

## Fonti · [[6-Protocolli di comunicazione.pdf#page=1|p. 1]]–[[6-Protocolli di comunicazione.pdf#page=4|4]]

- [[protocolli-comunicazione-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
