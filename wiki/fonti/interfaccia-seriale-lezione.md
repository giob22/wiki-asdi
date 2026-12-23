---
tipo: fonte
titolo: "Interfaccia seriale UART e USART"
file_raw: "teoria/7-Interfaccia seriale.pdf"
pagine: "1-16"
data_ingest: 2026-12-23
formato: slide-pdf
argomenti: ["Comunicazione seriale e frame UART", "Ricezione UART: campionamento, errori e interrupt", "Livelli elettrici, RS232 e handshaking hardware", "Datapath e controllori RX/TX della UART", "USART e funzionamento sincrono"]
---

# Interfaccia seriale UART e USART

## Sommario · [[7-Interfaccia seriale.pdf#page=1|p. 1]]–[[7-Interfaccia seriale.pdf#page=16|16]]

Frame asincrono, oversampling, errori e interrupt, RS232, controllori UART e USART.

## Punti chiave

1. [[uart-frame]] — Definire duplex, baud rate e framing asincrono.
2. [[uart-campionamento-errori]] — Ricostruire il campionamento a centro bit e distinguere le condizioni di errore.
3. [[rs232-e-ttl]] — Distinguere il controller UART dalla specifica elettrica e dal cablaggio.
4. [[uart-architettura]] — Descrivere PISO/SIPO, contatori di bit e baud, stati e segnalazione.
5. [[usart-sincrona]] — Spiegare differenze di clock e overhead fra UART e USART.

## Concetti introdotti

- [[uart-frame]]
- [[uart-campionamento-errori]]
- [[rs232-e-ttl]]
- [[uart-architettura]]
- [[usart-sincrona]]

## Domande aperte

Per distinguere gli intervalli del frame 8N1 da quelli del controllore con parità vedi [[uart-frame]] e [[uart-architettura]]. Le figure descrivono macchine a stati, senza un progetto VHDL della UART allegato.

## Domande da esame

- Spiega un frame 8N1.
- Perché si campiona 16 volte il baud?
- Qual è la differenza tra UART a livelli TTL e RS232?
- Traccia gli stati di RX/TX.

_Aggiornato: 2026-12-23 — creazione_
