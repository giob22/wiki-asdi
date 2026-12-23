---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["7-Interfaccia seriale.pdf#page=16"]
---

# USART e funzionamento sincrono

## Definizione · [[7-Interfaccia seriale.pdf#page=16|p. 16]]

Spiegare differenze di clock e overhead fra UART e USART.

## Spiegazione · [[7-Interfaccia seriale.pdf#page=16|p. 16]]

Una USART supporta anche modalità sincrona: clock generato dal master e condiviso tramite una linea dedicata, dati in blocchi. Si eliminano start/stop/parità per carattere, usando una sequenza SYNC all'inizio o periodicamente, e un codice ridondante sull'intero frame per rilevare/correggere errori. Il clock comune facilita l'allineamento e riduce l'overhead.

## Perché importa

Frame asincrono, oversampling, errori e interrupt, RS232, controllori UART e USART.

## Connessioni

- [[uart-architettura]] — argomento precedente.
- [[interfaccia-seriale-lezione]] — contesto della lezione.

## Fonti · [[7-Interfaccia seriale.pdf#page=16|p. 16]]

- [[interfaccia-seriale-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
