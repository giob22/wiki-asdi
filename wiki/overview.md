# Overview — Architettura dei Sistemi Digitali

LM Ingegneria Informatica, UNINA, a.a. 2026-27, Proff. Nicola Mazzocca e Alessandra De Benedictis; esame: elaborato di gruppo, esercizio di progetto in aula (VHDL e simulazione), prova orale

## Obiettivi e programma · [[1-Introduzione al corso ASDi.pdf#page=2|p. 2]]–[[1-Introduzione al corso ASDi.pdf#page=9|9]]

**Obiettivi.** Dal punto di vista metodologico: progetto di sistemi digitali di complessità crescente, dai circuiti combinatori e sequenziali più semplici alle macchine ottenute per composizione ed estensione di circuiti noti, fino alle fasi di progetto di un processore. Dal punto di vista tecnologico: simulazione e sintesi delle architetture progettate, descritte con un linguaggio di descrizione dell'hardware (HDL), con ambienti di sviluppo commerciali e sintesi su dispositivi programmabili.

**Temi principali** (programma):
1. Studio del VHDL come linguaggio: principali costrutti e livelli di astrazione (dataflow, strutturale, comportamentale, RTL)
2. Progetto di macchine combinatorie e sequenziali; recap delle macchine «notevoli» e loro composizione per creare sistemi complessi
3. Analisi dell'architettura dei dispositivi FPGA target e uso del VHDL secondo le coding guidelines del produttore
4. Progetto di architetture per la comunicazione tra entità e studio dei protocolli di comunicazione
5. Progetto di sistemi digitali fatti di più componenti governati da una logica di controllo complessa
6. Uso di un IDE professionale per editing, simulazione e sintesi; realizzazione di sistemi digitali su board di sviluppo con FPGA

**Esame:** elaborato di gruppo (esercizi di progetto svolti durante il corso e discussi all'esame), esercizio di progetto in aula (progetto + implementazione VHDL + simulazione), prova orale.

**Materiale:** slide dei docenti, documentazione ufficiale del produttore dell'IDE e degli FPGA, progetti VHDL completi di esempio; board di sviluppo con FPGA distribuite ai gruppi tra ottobre e novembre; esercitazioni in aula.

Elenco lezioni → [[lezioni]] · Testo di studio → [[corso-completo]]

## Argomenti coperti nel wiki

| Area | Pagine | Stato |
|---|---|---|
| VHDL: elementi del linguaggio (L1) | [[elementi-lessicali-vhdl]], [[oggetti-vhdl]], [[tipi-vhdl]], [[std-logic]], [[signed-unsigned]], [[array-vhdl]], [[record-vhdl]], [[alias-vhdl]], [[subtype-vhdl]], [[attributi-vhdl]], [[operatori-vhdl]] | completo |
| VHDL: stile dataflow (L2) | [[descrizione-dataflow]], [[assegnazione-concorrente]], [[assegnazione-condizionata]], [[assegnazione-selezionata]] | completo |
| VHDL: stile strutturale (L3) | [[descrizione-strutturale]], [[entity-architecture]], [[port-vhdl]], [[generics-vhdl]], [[component-binding]], [[istanziazione-componenti]], [[generate-vhdl]], [[testbench]] | completo |
| VHDL: simulazione e ritardi (L4) | [[simulazione-tempo-quantizzato]], [[simulazione-ad-eventi]], [[delta-cycle]], [[modello-tempificazione-vhdl]], [[ritardi-inertial-transport]] | completo |
| VHDL: stile comportamentale (L5) | [[descrizione-comportamentale]], [[process-vhdl]], [[wait-e-sensitivity-list]], [[variabili-e-segnali]], [[assegnazione-sequenziale]], [[istruzioni-sequenziali]], [[assert-vhdl]] | completo |
| L6 · Introduzione al progetto digitale | [[introduzione-progetto-digitale-lezione]] | testo e figure, revisione in corso |
| L7 · Progetto di macchine combinatorie | [[macchine-combinatorie-lezione]] | testo e figure, revisione in corso |
| L8 · Progetto di macchine sequenziali | [[macchine-sequenziali-lezione]] | testo e figure, revisione in corso |
| L9 · Progetto di contatori | [[progetto-contatori-lezione]] | testo e figure, revisione in corso |
| L10 · Macchine aritmetiche — programma 6 CFU | [[macchine-aritmetiche-lezione]] | testo e figure, revisione in corso |
| L11 · Macchine aritmetiche — integrazioni 9 CFU | [[macchine-aritmetiche-9cfu-lezione]] | testo e figure, revisione in corso |
| L12 · Protocolli di comunicazione | [[protocolli-comunicazione-lezione]] | testo e figure, revisione in corso |
| L13 · Interfaccia seriale UART e USART | [[interfaccia-seriale-lezione]] | testo e figure, revisione in corso |
| L14 · Controllo cablato e microprogrammato | [[controllo-cablato-microprogrammato-lezione]] | testo e figure, revisione in corso |
| L15 · Microarchitettura MIC-1 e IJVM | [[mic1-ijvm-lezione]] | testo e figure, revisione in corso |
| L16 · Reti di interconnessione e Omega network | [[reti-omega-lezione]] | testo e figure, revisione in corso |
| L17 · FPGA e architettura AMD Artix-7 | [[fpga-artix-7-lezione]] | testo e figure, revisione in corso |
| L18 · Vivado — dal progetto RTL al bitstream | [[vivado-flusso-lezione]] | testo e figure, revisione in corso |
| L19 · Vivado — vincoli e analisi temporale | [[vivado-timing-lezione]] | testo e figure, revisione in corso |

## Filo logico

Le Lezioni 1–5 (cartella `raw/vhdl/`) costruiscono il **VHDL come linguaggio**. La Lezione 1 dà il vocabolario: oggetti (costanti, variabili, segnali), tipi (soprattutto `std_logic` e `signed`/`unsigned`), tipi composti, attributi e operatori. Le Lezioni 2, 3 e 5 presentano i tre **stili di descrizione**, cioè i livelli di astrazione citati nell'introduzione al corso: **dataflow** (assegnazioni concorrenti: equazioni), **strutturale** (entity/architecture, component, port map, generate: schema elettrico, con il testbench per la verifica) e **comportamentale** (process e istruzioni sequenziali: algoritmo). La Lezione 4 spiega **come il simulatore esegue** tutto questo: simulazione ad eventi, transazioni ed eventi, delta cycle, ritardi inertial e transport. È la chiave per capire la differenza fra segnali e variabili nei process (Lezione 5) e le forme d'onda che si vedono in simulazione (glitch della porta complessa nella Lezione 3, attributi dei segnali nella Lezione 1).

Dalla L6 alla L9 si passa dalla specifica alle reti combinatorie e poi alle macchine con memoria. La L10 applica questi strumenti al calcolo aritmetico. La L11 raccoglie separatamente il materiale della versione 9 CFU. La sua presenza tra i file non conferma che sia richiesto per il proprio esame.

Le L12–13 seguono il dato fra sistemi, dalle conferme di ricezione al frame seriale. Le L14–15 spiegano come il controllo coordina le operazioni fino all'esecuzione di IADD. La L16 sposta l'attenzione sui percorsi fra più nodi. Le L17–19 seguono la realizzazione fisica, dalla LUT al report temporale.

## Copertura delle fonti

I 20 file PDF corrispondono a 19 documenti distinti. Le copie del flusso di progetto Vivado in teoria e vhdl sono identiche e confluiscono nella L18. Per i riferimenti puntuali apri [[lezioni]], per il percorso continuo [[corso-completo]]. La copertura delle pagine indica dove cercare ciascun argomento. La verifica integrale di tutti i listati e delle figure è ancora in corso.

Il manuale della Nexys Video è indicato da un collegamento in raw/vhdl/ManualeNexysVideoDigilent.url. Non è incluso nei 19 documenti. Le linee guida complete del produttore e i progetti di laboratorio non sono trattati come fonti autonome.
