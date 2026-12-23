---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["6-Protocolli di comunicazione.pdf#page=8", "6-Protocolli di comunicazione.pdf#page=9"]
---

# Handshake a quattro fasi e WAIT

## Definizione · [[6-Protocolli di comunicazione.pdf#page=8|p. 8]]–[[6-Protocolli di comunicazione.pdf#page=9|9]]

Seguire data_ready e accepted e prevenire perdite di eventi.

## Spiegazione · [[6-Protocolli di comunicazione.pdf#page=8|p. 8]]–[[6-Protocolli di comunicazione.pdf#page=9|9]]

| Fase | data_ready | accepted | Azione |
|---|---|---|---|
| Idle | 0 | 0 | pronto a iniziare |
| 1 | 1 | 0 | A valida il dato |
| 2 | 1 | 1 | B campiona e conferma |
| 3 | 0 | 1 | A riconosce ACK e ritira richiesta |
| 4 | 0 | 0 | B termina il protocollo |

Con clock diversi, A campiona accepted su clkA, B campiona data_ready su clkB. Una richiesta rimane asserita finché il ricevente la riconosce. Per elaborazione lunga serve eventualmente un DONE confermato a sua volta.

Descrizione a WAIT nelle slide: A assegna data_lines/newly_prepared_data e data_ready alto, attende accepted alto, pone data_ready basso. B attende data_ready alto, legge e alza accepted, attende data_ready basso e abbassa accepted. Per implementazione sincrona scegliere i fronti di clock per rilevare gli eventi. WAIT UNTIL è usato come rappresentazione comportamentale: non tutti i template sono sintetizzabili.

Nel frammento del sistema A la richiesta accompagna il dato. A può ritirarla solo dopo la conferma.

```vhdl
data_lines <= newly_prepared_data; data_ready <= '1';
WAIT UNTIL accepted = '1';
data_ready <= '0';
```

Il sistema B risponde alla richiesta e rimuove la conferma quando la richiesta rientra.

```vhdl
WAIT UNTIL data_ready = '1';
accepted <= '1';
WAIT UNTIL data_ready = '0';
accepted <= '0';
```

La quarta fase è visibile nel secondo frammento. Il primo termina già all'abbassamento di data_ready. Non contiene un'ulteriore WAIT su accepted basso. Nell'implementazione sincrona le condizioni vengono esaminate in corrispondenza del clock.

![[asdi-l12-6-protocolli-p8.jpg]]

![[asdi-l12-6-protocolli-p9.jpg]]

## Perché importa

Protocolli sincroni, asincroni e semisincroni, handshaking e tempificazione degli eventi.

## Connessioni

- [[protocolli-handshake]] — argomento precedente.
- [[protocolli-comunicazione-lezione]] — contesto della lezione.

## Fonti · [[6-Protocolli di comunicazione.pdf#page=8|p. 8]]–[[6-Protocolli di comunicazione.pdf#page=9|9]]

- [[protocolli-comunicazione-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
