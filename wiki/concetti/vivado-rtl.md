---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["VIVADO_System-level design flow.pdf#page=1", "VIVADO_System-level design flow.pdf#page=2", "VIVADO_System-level design flow.pdf#page=3", "VIVADO_System-level design flow.pdf#page=4"]
---

# Inserimento e analisi del progetto RTL

## Definizione · [[VIVADO_System-level design flow.pdf#page=1|p. 1]]–[[VIVADO_System-level design flow.pdf#page=4|4]]

Creare il progetto e riconoscere i componenti.

## Spiegazione · [[VIVADO_System-level design flow.pdf#page=1|p. 1]]–[[VIVADO_System-level design flow.pdf#page=4|4]]

Per sintetizzare su Artix-7 il corso usa AMD Vivado, con Documentation Navigator (DocNav) come guida. La fase di ingresso può comprendere integrazione di IP, sintesi da C/C++ o Simulink e sviluppo per Linux embedded. Qui si segue il ramo **RTL Development**.

1. In **File → Project → New → RTL Project** crea il progetto che organizza i sorgenti VHDL e i risultati intermedi.
2. Descrivi come cambiano i dati tra registri attraverso porte, mux, addizionatori e moltiplicatori. I Language Template propongono costrutti adatti alla sintesi anche per memorie e registri.
3. In **RTL Analysis** esplora la rete logica. Nello schema RTL segui operandi, selezioni e destinazione dei risultati prima della mappatura sulla tecnologia.

![[asdi-l18-vivado-p3-fig1.png]]

## Perché importa

Come leggere gli schemi RTL e tecnologico e seguire sintesi, placement e routing.

## Connessioni

- [[vivado-sintesi]] — argomento successivo.
- [[vivado-flusso-lezione]] — contesto della lezione.

## Fonti · [[VIVADO_System-level design flow.pdf#page=1|p. 1]]–[[VIVADO_System-level design flow.pdf#page=4|4]]

- [[vivado-flusso-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
