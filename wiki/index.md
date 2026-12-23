# Index — Architettura dei Sistemi Digitali

Catalogo di tutte le pagine del wiki. Formato: `- [[pagina]] — cosa contiene (importanza d'esame)`.
Si aggiorna a ogni ingest; i concetti si raggruppano per area del corso in grassetto.

## Overview
- [[overview]] — panoramica del corso, programma, copertura
- [[lezioni]] — elenco lezioni con gli argomenti in ordine di PDF
- [[avanzamento-studio]] — check-list del programma: da fare / studiato / consolidato
- [[corso-completo]] — il corso in un unico file schematico, nell'ordine delle slide (solo contenuto dei PDF; è la sorgente del sito di studio; PDF di studio con `output/crea_pdf.py`)

## Concetti

**Il VHDL come linguaggio**
- [[elementi-lessicali-vhdl]] — regole lessicali, bit string, identificatori (bassa)
- [[oggetti-vhdl]] — costanti, variabili, segnali (alta)
- [[tipi-vhdl]] — tipizzazione forte, interi con range, enumerazioni (alta)
- [[std-logic]] — `bit`, `std_logic` a 9 valori, `std_logic_vector` (alta)
- [[signed-unsigned]] — tipi numerici di `numeric_std`, conversioni e casting (alta)
- [[array-vhdl]] — array, slice, aggregati, ROM, tabelle di verità (alta)
- [[record-vhdl]] — record, formato di un'istruzione (media)
- [[alias-vhdl]] — alias (bassa)
- [[subtype-vhdl]] — subtype e compatibilità con il tipo base (media)
- [[attributi-vhdl]] — attributi di tipi, array e segnali; eventi e transazioni (alta)
- [[operatori-vhdl]] — classi di operatori, shift, confronti (media)

**Stili di descrizione: dataflow**
- [[descrizione-dataflow]] — lo stile dataflow e le sue assegnazioni (alta)
- [[assegnazione-concorrente]] — attivazione, concorrenza, target (alta)
- [[assegnazione-condizionata]] — `WHEN … ELSE` con priorità (alta)
- [[assegnazione-selezionata]] — `WITH … SELECT`, casi esclusivi (alta)

**Stili di descrizione: strutturale**
- [[descrizione-strutturale]] — gerarchia di moduli e composizione (alta)
- [[entity-architecture]] — interfaccia e implementazione di un modulo (alta)
- [[port-vhdl]] — port e modi `IN`/`OUT`/`BUFFER`/`INOUT` (alta)
- [[generics-vhdl]] — parametri dei moduli e loro priorità (alta)
- [[component-binding]] — component e scelta dell'architecture (media)
- [[istanziazione-componenti]] — `PORT MAP` e `GENERIC MAP` (alta)
- [[generate-vhdl]] — istanze ripetute con `FOR`/`IF GENERATE` (alta)
- [[testbench]] — verifica in simulazione, stimoli, worst/best case (alta)

**Simulazione e tempificazione**
- [[simulazione-tempo-quantizzato]] — passo fisso e netlist tabulare (media)
- [[simulazione-ad-eventi]] — simulatori event driven (alta)
- [[delta-cycle]] — ritardo nullo e cicli di simulazione (alta)
- [[modello-tempificazione-vhdl]] — transazioni ed eventi (alta)
- [[ritardi-inertial-transport]] — i due modelli di ritardo (alta)

**Stili di descrizione: comportamentale**
- [[descrizione-comportamentale]] — lo stile behavioral (alta)
- [[process-vhdl]] — struttura e ciclo di vita del process (alta)
- [[wait-e-sensitivity-list]] — attivazione e sospensione (alta)
- [[variabili-e-segnali]] — tempificazione di `:=` e `<=` nei process (alta)
- [[assegnazione-sequenziale]] — effetto alla sospensione, vale l'ultima (alta)
- [[istruzioni-sequenziali]] — `IF`, `CASE`, `FOR`, `WHILE` (alta)
- [[assert-vhdl]] — verifiche in simulazione (media)

## Entità

- [[vhdl]] — il linguaggio: definizione, livelli di astrazione, VHDL e Verilog (standard)
- [[ieee-std-logic-1164]] — package di `std_logic` (standard)
- [[ieee-numeric-std]] — package di `signed`/`unsigned` e conversioni (standard)
- [[half-adder]] — semisommatore in dataflow (dispositivo)
- [[buffer-tristate]] — buffer con uscita in alta impedenza (dispositivo)
- [[multiplexer]] — mux 2:1 con abilitazione tristate (dispositivo)
- [[porta-aoi]] — porta complessa AND-OR-INVERT (dispositivo)
- [[rom]] — ROM 16×4 e ROM parametrica (dispositivo)
- [[nibble-comparator]] — comparatore di nibble, DUT del testbench (dispositivo)
- [[porta-xor]] — XOR a 2, 3 e N ingressi (dispositivo)

## Fonti

- [[elementi-sintattici-vhdl-lezione]] — Lezione 1: VHDL, principali elementi sintattici (39 pagine)
- [[descrizione-dataflow-lezione]] — Lezione 2: VHDL, descrizione dataflow (12 pagine)
- [[descrizione-strutturale-lezione]] — Lezione 3: VHDL, descrizione strutturale (31 pagine)
- [[tecniche-di-simulazione-lezione]] — Lezione 4: tecniche di simulazione e ritardi (16 pagine)
- [[descrizione-comportamentale-lezione]] — Lezione 5: VHDL, descrizione comportamentale (27 pagine)

- [[introduzione-progetto-digitale-lezione]] — Lezione 6, Introduzione al progetto digitale
- [[macchine-combinatorie-lezione]] — Lezione 7, Progetto di macchine combinatorie
- [[macchine-sequenziali-lezione]] — Lezione 8, Progetto di macchine sequenziali
- [[progetto-contatori-lezione]] — Lezione 9, Progetto di contatori
- [[macchine-aritmetiche-lezione]] — Lezione 10, Macchine aritmetiche — programma 6 CFU
- [[macchine-aritmetiche-9cfu-lezione]] — Lezione 11, Macchine aritmetiche — integrazioni 9 CFU
- [[protocolli-comunicazione-lezione]] — Lezione 12, Protocolli di comunicazione
- [[interfaccia-seriale-lezione]] — Lezione 13, Interfaccia seriale UART e USART
- [[controllo-cablato-microprogrammato-lezione]] — Lezione 14, Controllo cablato e microprogrammato
- [[mic1-ijvm-lezione]] — Lezione 15, Microarchitettura MIC-1 e IJVM
- [[reti-omega-lezione]] — Lezione 16, Reti di interconnessione e Omega network
- [[fpga-artix-7-lezione]] — Lezione 17, FPGA e architettura AMD Artix-7
- [[vivado-flusso-lezione]] — Lezione 18, Vivado — dal progetto RTL al bitstream
- [[vivado-timing-lezione]] — Lezione 19, Vivado — vincoli e analisi temporale

## Esercizi

_Nessun esercizio ancora._

## Laboratorio

_Nessuna pagina ancora._

## Esame

_Generato con l'operazione ESAME._

## Lezione 6 — Introduzione al progetto digitale

- [[introduzione-progetto-digitale-lezione]] — fonte (10 pagine)
- [[metodologia-progetto-digitale]] — Progettare circuiti progressivamente più complessi tenendo conto della tecnologia target
- [[asic-e-fpga]] — Confrontare realizzazione dedicata e riconfigurabile
- [[livelli-astrazione-hdl]] — Distinguere VHDL dataflow, strutturale, comportamentale e RTL
- [[programma-e-esame-asdi]] — Inquadrare teoria, strumenti, materiale e tre prove

## Lezione 7 — Progetto di macchine combinatorie

- [[macchine-combinatorie-lezione]] — fonte (18 pagine)
- [[progetto-reti-combinatorie]] — Dalla specifica al circuito mediante tabella, forma canonica e ottimizzazione
- [[multiplexer-4-1-composizione]] — Derivare la selezione a due bit e la struttura a tre mux 2:1
- [[mux-vhdl-stili]] — Distinguere interfaccia, equazione concorrente, WHEN ELSE, WITH SELECT e process
- [[mux-strutturale-gerarchia]] — Dichiarazioni component, signal e port map del mux 4:1
- [[testbench-mux]] — Istanziare il DUT, applicare stimoli, attendere e verificare con assert

## Lezione 8 — Progetto di macchine sequenziali

- [[macchine-sequenziali-lezione]] — fonte (15 pagine)
- [[automi-e-stato]] — Formalizzare stato, transizione e uscita secondo Mealy/Moore
- [[modello-huffman]] — Separare combinatorio di prossimo stato/uscita e memoria retroazionata
- [[fsm-vhdl-process]] — Distinguere calcolo combinatorio immediato di prossimo stato e registrazione sul fronte
- [[codifica-stati-fsm]] — Introdurre inizializzazione, reset e codifiche one-hot, gray, compact e user

## Lezione 9 — Progetto di contatori

- [[progetto-contatori-lezione]] — fonte (13 pagine)
- [[contatori-modulo-e-sintesi]] — Definire contatore mod-N e condizioni di commutazione dei flip-flop JK
- [[contatori-paralleli-e-ripple]] — Confrontare clock comune e ripple asincrono e motivare il fronte di discesa
- [[contatori-modulo-ridotto]] — Distinguere reset sincroni e asincroni e selezionare la soglia per mod-N
- [[contatori-incremento-variabile]] — Usare sommatore, mux e registro con feedback; scegliere reset sincrono o asincrono

## Lezione 10 — Macchine aritmetiche — programma 6 CFU

- [[macchine-aritmetiche-lezione]] — fonte (84 pagine)
- [[progetto-unita-aritmetiche]] — Scegliere tra parallelismo spaziale, temporale, e riuso di risorse
- [[sommatori-mezzo-e-intero]] — Derivare somma e riporto di due o tre bit
- [[ripple-carry-e-sottrattore]] — Propagare il carry e unificare addizione/sottrazione mediante complemento a due
- [[carry-look-ahead]] — Valutare i riporti in parallelo tramite generate e propagate
- [[carry-select]] — Ridurre la profondità di carry anticipando entrambi i casi
- [[carry-save]] — Sommare più operandi senza propagare carry a ogni somma parziale
- [[prodotti-parziali]] — Derivare larghezza del prodotto e peso dei bit parziali
- [[moltiplicatori-righe-diagonali]] — Confrontare percorsi critici e regolarità
- [[moltiplicatore-mac]] — Realizzare prodotto e accumulo in una cella ripetitiva
- [[moltiplicazione-per-colonne]] — Ridurre la matrice di bit a due righe prima dell'addizionatore finale
- [[moltiplicatore-sequenziale-unsigned]] — Derivare l'algoritmo add/shift e i registri concatenati A e Q
- [[robertson-complemento-due]] — Trattare i pesi del complemento a due e il passo finale di sottrazione
- [[booth-moltiplicatore]] — Ricodificare coppie adiacenti e sostituire sequenze di 1 con differenze

## Lezione 11 — Macchine aritmetiche — integrazioni 9 CFU

- [[macchine-aritmetiche-9cfu-lezione]] — fonte (108 pagine)
- [[aritmetica-nove-cfu-richiami]] — Ricondurre gli argomenti comuni a RCA, CLA, carry-select e carry-save
- [[sommatore-bit-seriale]] — Riutilizzare un solo full adder nel tempo
- [[moltiplicatori-nove-cfu-richiami]] — Richiamare matrice dei prodotti parziali e somma per righe e diagonali
- [[contatori-paralleli-per-colonne]] — Confrontare propagazione colonna per colonna e riduzione a livelli
- [[moltiplicatori-signed-richiami]] — Ricondurre i circuiti a celle MAC, Robertson e Booth alle definizioni precedenti
- [[divisione-binaria-manuale]] — Calcolare quoziente e resto dai bit più significativi
- [[restoring-non-restoring]] — Fondere confronto e sottrazione orientando il passo successivo con il segno

## Lezione 12 — Protocolli di comunicazione

- [[protocolli-comunicazione-lezione]] — fonte (9 pagine)
- [[modelli-protocolli]] — Distinguere validazione del dato tramite tempo condiviso o eventi
- [[protocolli-handshake]] — Spiegare differenza fra consenso alla richiesta e completamento dell'operazione
- [[handshake-temporizzazione]] — Seguire data_ready e accepted e prevenire perdite di eventi

## Lezione 13 — Interfaccia seriale UART e USART

- [[interfaccia-seriale-lezione]] — fonte (16 pagine)
- [[uart-frame]] — Definire duplex, baud rate e framing asincrono
- [[uart-campionamento-errori]] — Ricostruire il campionamento a centro bit e distinguere le condizioni di errore
- [[rs232-e-ttl]] — Distinguere il controller UART dalla specifica elettrica e dal cablaggio
- [[uart-architettura]] — Descrivere PISO/SIPO, contatori di bit e baud, stati e segnalazione
- [[usart-sincrona]] — Spiegare differenze di clock e overhead fra UART e USART

## Lezione 14 — Controllo cablato e microprogrammato

- [[controllo-cablato-microprogrammato-lezione]] — fonte (18 pagine)
- [[controllo-cablato-datapath]] — Usare una FSM per comandare registri, mux e ALU
- [[controllo-microprogrammato-mod]] — Costruire ROM, sequenza microPC e salto condizionato
- [[cpu-controllo-isa]] — Confrontare sequencer cablato e micro-routine per ogni istruzione ISA
- [[cpu-microfasi-add]] — Eseguire fetch, operand fetch, addizione e scrittura del risultato
- [[control-store-e-bit-oring]] — Organizzare microistruzioni, salti e codifica compatta

## Lezione 15 — Microarchitettura MIC-1 e IJVM

- [[mic1-ijvm-lezione]] — fonte (22 pagine)
- [[ijvm-memoria-stack]] — Comprendere costanti, frame locali, operand stack e area metodi
- [[ijvm-invoke-return]] — Seguire OBJREF, nuovo LV, link pointer, salvataggio e ripristino
- [[mic1-datapath-alu]] — Distinguere bus B, H, C, ALU, shifter e i registri
- [[mic1-control-word]] — Spiegare codifica della CW, MPC e salti su condizione/opcode
- [[mic1-tempificazione-e-iadd]] — Seguire propagazione, aggiornamento al fronte e microistruzioni legali

## Lezione 16 — Reti di interconnessione e Omega network

- [[reti-omega-lezione]] — fonte (15 pagine)
- [[crossbar-e-reti-multistadio]] — Confrontare risorse, latenza e scalabilità
- [[omega-perfect-shuffle]] — Determinare il numero di stadi e gli accoppiamenti
- [[omega-instradamento-conflitti]] — Seguire le scelte MSB-first e riconoscere connessioni bloccate
- [[store-forward-wormhole]] — Confrontare buffering, latenza e quattro gestioni dei conflitti

## Lezione 17 — FPGA e architettura AMD Artix-7

- [[fpga-artix-7-lezione]] — fonte (17 pagine)
- [[risorse-artix]] — Blocchi configurabili e collegamenti programmabili
- [[slice-lut]] — Come comporre una selezione 16 a 1
- [[memoria-fpga]] — Organizzazione e capacità della memoria
- [[clock-configurazione]] — Come il bitstream determina il circuito

## Lezione 18 — Vivado — dal progetto RTL al bitstream

- [[vivado-flusso-lezione]] — fonte (7 pagine)
- [[vivado-rtl]] — Creare il progetto e riconoscere i componenti
- [[vivado-sintesi]] — Passare dalla descrizione RTL alla netlist tecnologica
- [[vivado-implementazione]] — Sequenza delle operazioni sul dispositivo target

## Lezione 19 — Vivado — vincoli e analisi temporale

- [[vivado-timing-lezione]] — fonte (14 pagine)
- [[domini-clock]] — Distinguere clock primario, virtuale e generato
- [[clock-xdc]] — Vincolare il pin E3 e separare i percorsi interni dagli I/O
- [[setup-hold]] — Calcolo del margine sul percorso da registro a registro
- [[report-timing]] — Interpretare lo slack dopo il routing
- [[timing-adder]] — Inserire registri ai due lati del sommatore
