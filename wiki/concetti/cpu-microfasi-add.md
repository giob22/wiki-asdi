---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["7-Controllo cablato e microprogrammato.pdf#page=13", "7-Controllo cablato e microprogrammato.pdf#page=14"]
---

# Microfasi di ADD (R3), R1

## Definizione · [[7-Controllo cablato e microprogrammato.pdf#page=13|p. 13]]–[[7-Controllo cablato e microprogrammato.pdf#page=14|14]]

Eseguire fetch, operand fetch, addizione e scrittura del risultato.

## Spiegazione · [[7-Controllo cablato e microprogrammato.pdf#page=13|p. 13]]–[[7-Controllo cablato e microprogrammato.pdf#page=14|14]]

Per ADD (R3), R1, dove il primo operando è memoria[R3], con istruzione di 4 byte e bus singolo:

| Passo | Segnali / effetto |
|---|---|
| 1 | PCout, MARin, Read, Add, AddPC, Zin: legge istruzione e calcola PC+4 |
| 2 | Zout, PCin, wait_for_mem_read |
| 3 | MDRin: dati dalla memoria |
| 4 | MDRout, IRin: istruzione acquisita |
| 5 | R3out, MARin, Read: indirizza operando |
| 6 | R1out, Yin, wait_for_mem_read |
| 7 | MDRin: operando ricevuto |
| 8 | MDRout, Add, Zin: somma con Y |
| 9 | Zout, R1in: scrive risultato; torna al fetch |

Il wait allinea l'accesso a memoria; Y conserva R1 mentre il bus preleva l'altro operando. Il risultato viene prima registrato in Z, poi in R1.

![[asdi-l14-7-controllo-p14.jpg]]

### Separare le due letture e gli usi di Z · [[7-Controllo cablato e microprogrammato.pdf#page=13|p. 13]]–[[7-Controllo cablato e microprogrammato.pdf#page=14|14]]

Nelle fasi 1–4 l'indirizzo viene da PC. Mentre la memoria cerca l'istruzione, Z conserva PC + 4 e lo trasferisce a PC. Al termine dell'attesa MDR contiene l'istruzione, che passa in IR. Nelle fasi 5–7 l'indirizzo viene invece da R3. Durante questa seconda attesa si salva R1 in Y. MDR ora contiene un operando. Nelle fasi 8–9 Z conserva la somma Y + MDR, che passa in R1. I due impieghi di Z sono separati dal completamento del fetch.

> ⚠️ Contraddizione: il riquadro descrittivo della figura usa A3 e D1. Il titolo e i segnali R3out, R1out e R1in identificano R3 come puntatore e R1 come destinazione. La tabella segue i segnali.

## Perché importa

Unità di controllo, esempio A mod B, microfasi CPU, control store e codifica della control word.

## Connessioni

- [[cpu-controllo-isa]] — argomento precedente.
- [[control-store-e-bit-oring]] — argomento successivo.
- [[controllo-cablato-microprogrammato-lezione]] — contesto della lezione.

## Fonti · [[7-Controllo cablato e microprogrammato.pdf#page=13|p. 13]]–[[7-Controllo cablato e microprogrammato.pdf#page=14|14]]

- [[controllo-cablato-microprogrammato-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
