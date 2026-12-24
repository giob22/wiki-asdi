---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["VIVADO_Timing analysis.pdf#page=6", "VIVADO_Timing analysis.pdf#page=7"]
---

# Periodo e ritardi di ingresso e uscita

## Definizione · [[VIVADO_Timing analysis.pdf#page=6|p. 6]]–[[VIVADO_Timing analysis.pdf#page=7|7]]

Vincolare il pin E3 e separare i percorsi interni dagli I/O.

## Spiegazione · [[VIVADO_Timing analysis.pdf#page=6|p. 6]]–[[VIVADO_Timing analysis.pdf#page=7|7]]

Chiamando `clock` la porta del progetto, i due comandi della slide sono

```tcl
set_property -dict { PACKAGE_PIN E3 IOSTANDARD LVCMOS33 } [get_ports {clock}];
create_clock -period 10 -waveform {0 5} [get_ports {clock}];
```

La prima riga seleziona la porta e le assegna pin E3 e standard elettrico LVCMOS33. La seconda fissa un periodo di 10 ns, quindi $1/(10 \cdot 10^{-9})=100$ MHz. Salita a 0 e discesa a 5 ns danno 5 ns alti ogni 10, ossia duty cycle del 50%.

Il periodo vincola i percorsi tra elementi sincroni dello stesso dominio. Per ADATA → D di FLOP1 e BUS → D di FLOP4, `set_input_delay` contabilizza il tempo già consumato a monte. Rimane solo il resto del periodo per il percorso interno. Per CDATA → OUT2, `set_output_delay` riserva tempo al dispositivo a valle.

![[asdi-l19-vivado-p7-fig1.png]]

## Perché importa

Dal periodo di clock al margine di setup e hold, fino alla misura del ritardo di un addizionatore.

## Connessioni

- [[domini-clock]] — argomento precedente.
- [[setup-hold]] — argomento successivo.
- [[vivado-timing-lezione]] — contesto della lezione.

## Fonti · [[VIVADO_Timing analysis.pdf#page=6|p. 6]]–[[VIVADO_Timing analysis.pdf#page=7|7]]

- [[vivado-timing-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
