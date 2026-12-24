---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["7-Interfaccia seriale.pdf#page=13", "7-Interfaccia seriale.pdf#page=14", "7-Interfaccia seriale.pdf#page=15"]
---

# Datapath e controllori RX/TX della UART

## Definizione · [[7-Interfaccia seriale.pdf#page=13|p. 13]]–[[7-Interfaccia seriale.pdf#page=15|15]]

Descrivere PISO/SIPO, contatori di bit e baud, stati e segnalazione.

## Spiegazione · [[7-Interfaccia seriale.pdf#page=13|p. 13]]–[[7-Interfaccia seriale.pdf#page=15|15]]

Ogni direzione possiede shift register (PISO per trasmissione, SIPO per ricezione), contatore bit, contatore del baud e CU. RX ha anche verifica di errore; RDA indica dato disponibile e TBE buffer TX libero.
- RX Idle: RXD alto; quando scende, EightDelay attende 8 tick (centro start); WaitFor0/WaitFor1 totalizzano 16 tick per raggiungere il bit successivo; GetData incrementa dataCtr e attiva lo shift. Al termine dei 10 bit dell'esempio (8 dato, parità, stop) CheckStop abilita il controllo degli errori. I due stati di attesa possono essere sostituiti da un contatore correttamente azzerato.
- TX Idle fino a WR=1 (o TBE basso); Transfer carica 1 & parity_bit & DBIN & 0 e azzera tfCtr; Shift invia il bit meno significativo; Delay impone il tempo di bit; a tfCtr=12 (11 bit del frame più un alto di separazione) torna Idle.

**Segui il ricevitore nel diagramma.** Idle azzera i contatori finché RXD rimane alto. Alla discesa entra in EightDelay. Con un clock a 16 volte il baud, otto impulsi portano al centro dello start. WaitFor0 e WaitFor1 attendono insieme altri 8 + 8 impulsi. Il primo dato si legge quindi dopo 24 impulsi dall'inizio dello start. GetData comanda rShift e incrementa dataCtr. La sequenza si ripete ogni 16 impulsi. Nella configurazione della figura il conteggio 1010 in binario vale dieci, cioè otto dati, una parità e uno stop. CheckStop abilita il controllo degli errori. Il conteggio dipende dal formato del frame.

![[asdi-l13-7-interfaccia-p13-fig1.png]]

![[asdi-l13-7-interfaccia-p14-fig1.png|525]]

![[asdi-l13-7-interfaccia-p15-fig1.png|525]]

### Perché il trasmettitore conta dodici intervalli e il ricevitore dieci · [[7-Interfaccia seriale.pdf#page=13|p. 13]]–[[7-Interfaccia seriale.pdf#page=15|15]]

Il diagramma TX carica il registro in ordine da MSB a LSB, ma presenta per primo il bit meno significativo. La concatenazione si legge quindi in ordine inverso sul filo.

| Posizione sul filo | TX | Conteggio dei campioni in GetData |
|---|---|---|
| 1 | start a 0 | nessuno, serve per sincronizzare |
| 2–9 | DBIN da 0 a 7 | da 1 a 8 |
| 10 | parity_bit | 9 |
| 11 | stop a 1 | 10 |
| 12 | separazione alta | nessuno |

Transfer carica il registro e azzera il contatore. Shift presenta un bit, Delay ne garantisce la durata prima di consentire il successivo. Quando tfCtr raggiunge 1100, cioè dodici, si torna in Idle. L'istante in cui il buffer diventa libero è quello del trasferimento nel registro di scorrimento. In quell'istante la trasmissione seriale del carattere deve ancora svolgersi.

Questo esempio usa parità e un intervallo aggiuntivo. Nel formato 8N1 la parità manca e il frame contiene dieci bit in tutto, start compreso.

## Perché importa

Frame asincrono, oversampling, errori e interrupt, RS232, controllori UART e USART.

## Connessioni

- [[rs232-e-ttl]] — argomento precedente.
- [[usart-sincrona]] — argomento successivo.
- [[interfaccia-seriale-lezione]] — contesto della lezione.

## Fonti · [[7-Interfaccia seriale.pdf#page=13|p. 13]]–[[7-Interfaccia seriale.pdf#page=15|15]]

- [[interfaccia-seriale-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
