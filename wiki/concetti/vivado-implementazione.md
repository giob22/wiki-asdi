---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["VIVADO_System-level design flow.pdf#page=7"]
---

# Implementazione e programmazione

## Definizione · [[VIVADO_System-level design flow.pdf#page=7|p. 7]]

Sequenza delle operazioni sul dispositivo target.

## Spiegazione · [[VIVADO_System-level design flow.pdf#page=7|p. 7]]

1. **Opt Design** ottimizza la mappatura della rete.
2. **Power Opt Design** può ridurre i consumi tramite clock gating intelligente, anche dopo il placement.
3. **Place Design** assegna ogni cella a un sito fisico considerando percorsi critici, lunghezze e congestione.
4. **Phy Opt** può intervenire sui percorsi a slack negativo, anche dopo il routing.
5. **Route Design** collega le celle posizionate rispettando i vincoli temporali. Si riesaminano le violazioni e si ripete l'ottimizzazione dove necessario.
6. **Write Bitstream** produce il file con cui programmare la FPGA.

## Perché importa

Come leggere gli schemi RTL e tecnologico e seguire sintesi, placement e routing.

## Connessioni

- [[vivado-sintesi]] — argomento precedente.
- [[vivado-flusso-lezione]] — contesto della lezione.

## Fonti · [[VIVADO_System-level design flow.pdf#page=7|p. 7]]

- [[vivado-flusso-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
