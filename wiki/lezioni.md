# Lezioni — Architettura dei Sistemi Digitali

Elenco delle lezioni con gli argomenti del wiki. Per ogni lezione c'è **un punto per ogni pagina del wiki**, con una sintesi di cosa contiene e le pagine PDF da cui viene. I punti seguono l'ordine in cui l'argomento compare per la prima volta nel PDF.
Regola: 1 PDF = 1 lezione, salvo diversa indicazione (lezioni con più PDF vengono unite su richiesta).
Il testo di studio schematico di tutte le lezioni è [[corso-completo]], che è anche la sorgente del sito di studio; i PDF delle lezioni si creano con `output/crea_pdf.py` (cartella `output/pdf/`).

<!-- Formato di ogni lezione:

## Lezione N — Titolo
**PDF:** [[file.pdf]] (pp. 1–N) · **Fonte:** [[pagina-fonte]]

1. [[pagina]] — cosa contiene ([[file.pdf#page=2|p. 2]]–[[file.pdf#page=5|5]]).
2. ...

Esercizi collegati: [[...]]

---
-->

## Lezione 1 — VHDL: principali elementi sintattici
**PDF:** [[1-Principali elementi sintattici VHDL.pdf]] (pp. 1–39) · **Fonte:** [[elementi-sintattici-vhdl-lezione]]

1. [[elementi-lessicali-vhdl]] — case insensitivity, formato libero, commenti, numeri, caratteri, stringhe, bit string (86 in B/O/X), identificatori ([[1-Principali elementi sintattici VHDL.pdf#page=2|p. 2]]–[[1-Principali elementi sintattici VHDL.pdf#page=5|5]]).
2. [[oggetti-vhdl]] — costanti, variabili, segnali: dove si usano e a cosa servono ([[1-Principali elementi sintattici VHDL.pdf#page=6|p. 6]]–[[1-Principali elementi sintattici VHDL.pdf#page=7|7]]).
3. [[tipi-vhdl]] — tipizzazione forte, tipi scalari e composti, interi con range (5 bit per −10…15), enumerazioni ([[1-Principali elementi sintattici VHDL.pdf#page=8|p. 8]], [[1-Principali elementi sintattici VHDL.pdf#page=10|p. 10]], [[1-Principali elementi sintattici VHDL.pdf#page=13|p. 13]]).
4. [[std-logic]] — `bit` e `std_logic` a 9 valori, `std_logic_vector` ([[1-Principali elementi sintattici VHDL.pdf#page=9|p. 9]]).
5. [[signed-unsigned]] — peso numerico dei bit, tipi misti in somma/sottrazione, funzioni di conversione e casting ([[1-Principali elementi sintattici VHDL.pdf#page=11|p. 11]]–[[1-Principali elementi sintattici VHDL.pdf#page=12|12]]).
6. [[array-vhdl]] — array constrained/unconstrained, slice, aggregati, ROM 16×4, tabella di verità di una NAND a 4 valori ([[1-Principali elementi sintattici VHDL.pdf#page=14|p. 14]]–[[1-Principali elementi sintattici VHDL.pdf#page=18|18]]).
7. [[record-vhdl]] — record, formato di un'istruzione ([[1-Principali elementi sintattici VHDL.pdf#page=19|p. 19]]–[[1-Principali elementi sintattici VHDL.pdf#page=21|21]]).
8. [[alias-vhdl]] — alias di una slice e dei flag di un registro di stato ([[1-Principali elementi sintattici VHDL.pdf#page=22|p. 22]]).
9. [[subtype-vhdl]] — subtype, `natural`/`positive`, compatibilità subtype/nuovo tipo ([[1-Principali elementi sintattici VHDL.pdf#page=23|p. 23]]–[[1-Principali elementi sintattici VHDL.pdf#page=24|24]]).
10. [[attributi-vhdl]] — attributi di range, tipi enumerativi, array e segnali; forme d'onda; flip-flop sul fronte di discesa ([[1-Principali elementi sintattici VHDL.pdf#page=25|p. 25]]–[[1-Principali elementi sintattici VHDL.pdf#page=32|32]]).
11. [[operatori-vhdl]] — classi e priorità, esempi di aritmetica, shift, confronti, logica ([[1-Principali elementi sintattici VHDL.pdf#page=33|p. 33]]–[[1-Principali elementi sintattici VHDL.pdf#page=39|39]]).
12. [[vhdl]], [[ieee-std-logic-1164]], [[ieee-numeric-std]] — il linguaggio e i package IEEE ([[1-Principali elementi sintattici VHDL.pdf#page=9|p. 9]], [[1-Principali elementi sintattici VHDL.pdf#page=11|p. 11]]–[[1-Principali elementi sintattici VHDL.pdf#page=12|12]]).

---

## Lezione 2 — VHDL: descrizione Dataflow
**PDF:** [[2-Descrizione Dataflow.pdf]] (pp. 1–12) · **Fonte:** [[descrizione-dataflow-lezione]]

1. [[descrizione-dataflow]] — lo stile dataflow, espressioni e operatori, le tre assegnazioni concorrenti ([[2-Descrizione Dataflow.pdf#page=1|p. 1]]–[[2-Descrizione Dataflow.pdf#page=3|3]]).
2. [[operatori-vhdl]] — priorità, tipi degli operandi, word gate, overloading (aggiornata) ([[2-Descrizione Dataflow.pdf#page=2|p. 2]]–[[2-Descrizione Dataflow.pdf#page=3|3]]).
3. [[assegnazione-concorrente]] — attivazione, concorrenza nell'architecture, target, tre tipi ([[2-Descrizione Dataflow.pdf#page=4|p. 4]]–[[2-Descrizione Dataflow.pdf#page=5|5]]).
4. [[half-adder]] — assegnazione incondizionata ([[2-Descrizione Dataflow.pdf#page=6|p. 6]]).
5. [[assegnazione-condizionata]] — `WHEN … ELSE`, priorità, process equivalente con `IF` ([[2-Descrizione Dataflow.pdf#page=7|p. 7]]–[[2-Descrizione Dataflow.pdf#page=9|9]]).
6. [[buffer-tristate]], [[multiplexer]] — buffer tristate e mux 2:1 con abilitazione tristate e ritardi ([[2-Descrizione Dataflow.pdf#page=8|p. 8]]).
7. [[assegnazione-selezionata]] — `WITH … SELECT`, casi esaustivi ed esclusivi, process equivalente con `CASE`, confronto ([[2-Descrizione Dataflow.pdf#page=10|p. 10]]–[[2-Descrizione Dataflow.pdf#page=12|12]]).

---

## Lezione 3 — VHDL: descrizione strutturale
**PDF:** [[3-Descrizione Strutturale.pdf]] (pp. 1–31) · **Fonte:** [[descrizione-strutturale-lezione]]

1. [[descrizione-strutturale]] — gerarchia di moduli, top-level, significato hardware dell'istanziazione ([[3-Descrizione Strutturale.pdf#page=1|p. 1]]–[[3-Descrizione Strutturale.pdf#page=2|2]], [[3-Descrizione Strutturale.pdf#page=4|p. 4]]).
2. [[entity-architecture]] — entity come parte formale, più architecture, parte dichiarativa e corpo ([[3-Descrizione Strutturale.pdf#page=2|p. 2]]–[[3-Descrizione Strutturale.pdf#page=5|5]], [[3-Descrizione Strutturale.pdf#page=10|p. 10]]–[[3-Descrizione Strutturale.pdf#page=13|13]], [[3-Descrizione Strutturale.pdf#page=18|p. 18]]).
3. [[port-vhdl]] — nome, tipo, modo; `IN`, `OUT`, `BUFFER`, `INOUT` ([[3-Descrizione Strutturale.pdf#page=6|p. 6]]–[[3-Descrizione Strutturale.pdf#page=7|7]]).
4. [[generics-vhdl]] — parametri, priorità dei valori, ROM parametrica ([[3-Descrizione Strutturale.pdf#page=8|p. 8]]–[[3-Descrizione Strutturale.pdf#page=9|9]], [[3-Descrizione Strutturale.pdf#page=21|p. 21]]).
5. [[component-binding]] — component come prototipo, configuration specification ([[3-Descrizione Strutturale.pdf#page=14|p. 14]]–[[3-Descrizione Strutturale.pdf#page=17|17]]).
6. [[istanziazione-componenti]] — `PORT MAP`/`GENERIC MAP` posizionali e nominali, esempi ([[3-Descrizione Strutturale.pdf#page=19|p. 19]]–[[3-Descrizione Strutturale.pdf#page=22|22]]).
7. [[assegnazione-concorrente]] — transazioni schedulate, porta AOI, due architecture con tempi diversi (aggiornata) ([[3-Descrizione Strutturale.pdf#page=23|p. 23]]–[[3-Descrizione Strutturale.pdf#page=25|25]]).
8. [[porta-aoi]], [[rom]] — esempi della lezione ([[3-Descrizione Strutturale.pdf#page=9|p. 9]], [[3-Descrizione Strutturale.pdf#page=23|p. 23]]).
9. [[generate-vhdl]] — `FOR`/`IF GENERATE`, 8 porte AND ([[3-Descrizione Strutturale.pdf#page=26|p. 26]]–[[3-Descrizione Strutturale.pdf#page=27|27]]).
10. [[nibble-comparator]], [[testbench]] — testbench del nibble comparator, stimoli, tabella delle uscite ([[3-Descrizione Strutturale.pdf#page=27|p. 27]]–[[3-Descrizione Strutturale.pdf#page=31|31]]).

---

## Lezione 4 — VHDL: tecniche di simulazione e ritardi
**PDF:** [[4-Tecniche di simulazione e ritardi.pdf]] (pp. 1–16) · **Fonte:** [[tecniche-di-simulazione-lezione]]

1. [[simulazione-tempo-quantizzato]] — passo fisso, netlist tabulare, esempio 0-delay (XOR), pro e contro ([[4-Tecniche di simulazione e ritardi.pdf#page=1|p. 1]]–[[4-Tecniche di simulazione e ritardi.pdf#page=4|4]]).
2. [[simulazione-ad-eventi]] — valutazione sugli eventi, propagazione con ritardi di 12 ns, linked list ([[4-Tecniche di simulazione e ritardi.pdf#page=5|p. 5]]–[[4-Tecniche di simulazione e ritardi.pdf#page=7|7]]).
3. [[delta-cycle]] — ritardo nullo, tempo $x_1T + x_2\delta$, esempio a tre segnali, oscillazione a tempo fermo ([[4-Tecniche di simulazione e ritardi.pdf#page=8|p. 8]]–[[4-Tecniche di simulazione e ritardi.pdf#page=10|10]]).
4. [[modello-tempificazione-vhdl]] — transazione (value, time), evento, catena di transazioni della porta complessa ([[4-Tecniche di simulazione e ritardi.pdf#page=11|p. 11]]–[[4-Tecniche di simulazione e ritardi.pdf#page=14|14]]).
5. [[ritardi-inertial-transport]] — reti RC, filtraggio degli impulsi brevi, confronto in figura; default del VHDL ([[4-Tecniche di simulazione e ritardi.pdf#page=15|p. 15]]–[[4-Tecniche di simulazione e ritardi.pdf#page=16|16]]).

---

## Lezione 5 — VHDL: descrizione comportamentale
**PDF:** [[5-Descrizione Comportamentale.pdf]] (pp. 1–27) · **Fonte:** [[descrizione-comportamentale-lezione]]

1. [[descrizione-comportamentale]] — stile behavioral, process come statement concorrente, equivalenza con le assegnazioni concorrenti ([[5-Descrizione Comportamentale.pdf#page=1|p. 1]]–[[5-Descrizione Comportamentale.pdf#page=2|2]], [[5-Descrizione Comportamentale.pdf#page=15|p. 15]]).
2. [[process-vhdl]] — struttura, process body, inizializzazione, visibilità e comunicazione ([[5-Descrizione Comportamentale.pdf#page=2|p. 2]]–[[5-Descrizione Comportamentale.pdf#page=5|5]], [[5-Descrizione Comportamentale.pdf#page=10|p. 10]]).
3. [[wait-e-sensitivity-list]] — due template alternativi, forme del `WAIT`, equivalenza con `WAIT ON` ([[5-Descrizione Comportamentale.pdf#page=6|p. 6]]–[[5-Descrizione Comportamentale.pdf#page=9|9]]).
4. [[variabili-e-segnali]] — `:=` immediata contro `<=` schedulata, esempi `s_temp`/`v_temp`, `tmp`, `x_sig` ([[5-Descrizione Comportamentale.pdf#page=11|p. 11]]–[[5-Descrizione Comportamentale.pdf#page=14|14]], [[5-Descrizione Comportamentale.pdf#page=19|p. 19]]).
5. [[assegnazione-sequenziale]] — effetto alla sospensione, vale l'ultima, riattivazione, tempi delle assegnazioni ([[5-Descrizione Comportamentale.pdf#page=15|p. 15]]–[[5-Descrizione Comportamentale.pdf#page=18|18]]).
6. [[istruzioni-sequenziali]] — `IF`, `CASE`, `FOR`, `WHILE`, `EXIT`/`NEXT` ([[5-Descrizione Comportamentale.pdf#page=20|p. 20]]–[[5-Descrizione Comportamentale.pdf#page=26|26]]).
7. [[porta-xor]] — XOR a 3 ingressi con `CASE`, XOR a N bit con `FOR LOOP` ([[5-Descrizione Comportamentale.pdf#page=23|p. 23]], [[5-Descrizione Comportamentale.pdf#page=25|p. 25]]).
8. [[assert-vhdl]] — `ASSERT … REPORT … SEVERITY` ([[5-Descrizione Comportamentale.pdf#page=27|p. 27]]).

---

## Lezione 6 — Introduzione al progetto digitale
**PDF:** [[1-Introduzione al corso ASDi.pdf]] (pp. 1–10) · **Fonte:** [[introduzione-progetto-digitale-lezione]]

1. [[metodologia-progetto-digitale]] — Progettare circuiti progressivamente più complessi tenendo conto della tecnologia target ([[1-Introduzione al corso ASDi.pdf#page=1|p. 1]]–[[1-Introduzione al corso ASDi.pdf#page=3|3]]).
2. [[asic-e-fpga]] — Confrontare realizzazione dedicata e riconfigurabile ([[1-Introduzione al corso ASDi.pdf#page=4|p. 4]]).
3. [[livelli-astrazione-hdl]] — Distinguere VHDL dataflow, strutturale, comportamentale e RTL ([[1-Introduzione al corso ASDi.pdf#page=5|p. 5]]–[[1-Introduzione al corso ASDi.pdf#page=7|7]]).
4. [[programma-e-esame-asdi]] — Inquadrare teoria, strumenti, materiale e tre prove ([[1-Introduzione al corso ASDi.pdf#page=8|p. 8]]–[[1-Introduzione al corso ASDi.pdf#page=10|10]]).

---

## Lezione 7 — Progetto di macchine combinatorie
**PDF:** [[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf]] (pp. 1–18) · **Fonte:** [[macchine-combinatorie-lezione]]

1. [[progetto-reti-combinatorie]] — Dalla specifica al circuito mediante tabella, forma canonica e ottimizzazione ([[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=1|p. 1]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=4|4]]).
2. [[multiplexer-4-1-composizione]] — Derivare la selezione a due bit e la struttura a tre mux 2:1 ([[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=5|p. 5]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=6|6]]).
3. [[mux-vhdl-stili]] — Distinguere interfaccia, equazione concorrente, WHEN ELSE, WITH SELECT e process ([[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=7|p. 7]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=13|13]]).
4. [[mux-strutturale-gerarchia]] — Dichiarazioni component, signal e port map del mux 4:1 ([[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=14|p. 14]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=15|15]]).
5. [[testbench-mux]] — Istanziare il DUT, applicare stimoli, attendere e verificare con assert ([[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=16|p. 16]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=18|18]]).

---

## Lezione 8 — Progetto di macchine sequenziali
**PDF:** [[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf]] (pp. 1–15) · **Fonte:** [[macchine-sequenziali-lezione]]

1. [[automi-e-stato]] — Formalizzare stato, transizione e uscita secondo Mealy/Moore ([[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=1|p. 1]]–[[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=4|4]]).
2. [[modello-huffman]] — Separare combinatorio di prossimo stato/uscita e memoria retroazionata ([[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=5|p. 5]]–[[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=9|9]]).
3. [[fsm-vhdl-process]] — Distinguere calcolo combinatorio immediato di prossimo stato e registrazione sul fronte ([[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=10|p. 10]]–[[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=13|13]]).
4. [[codifica-stati-fsm]] — Introdurre inizializzazione, reset e codifiche one-hot, gray, compact e user ([[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=14|p. 14]]–[[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=15|15]]).

---

## Lezione 9 — Progetto di contatori
**PDF:** [[4-Progetto di contatori.pdf]] (pp. 1–13) · **Fonte:** [[progetto-contatori-lezione]]

1. [[contatori-modulo-e-sintesi]] — Definire contatore mod-N e condizioni di commutazione dei flip-flop JK ([[4-Progetto di contatori.pdf#page=1|p. 1]]–[[4-Progetto di contatori.pdf#page=5|5]]).
2. [[contatori-paralleli-e-ripple]] — Confrontare clock comune e ripple asincrono e motivare il fronte di discesa ([[4-Progetto di contatori.pdf#page=6|p. 6]]–[[4-Progetto di contatori.pdf#page=9|9]]).
3. [[contatori-modulo-ridotto]] — Distinguere reset sincroni e asincroni e selezionare la soglia per mod-N ([[4-Progetto di contatori.pdf#page=10|p. 10]]–[[4-Progetto di contatori.pdf#page=11|11]]).
4. [[contatori-incremento-variabile]] — Usare sommatore, mux e registro con feedback; scegliere reset sincrono o asincrono ([[4-Progetto di contatori.pdf#page=12|p. 12]]–[[4-Progetto di contatori.pdf#page=13|13]]).

---

## Lezione 10 — Macchine aritmetiche — programma 6 CFU
**PDF:** [[5-Macchine aritmetiche_6CFU_v2.pdf]] (pp. 1–84) · **Fonte:** [[macchine-aritmetiche-lezione]]

1. [[progetto-unita-aritmetiche]] — Scegliere tra parallelismo spaziale, temporale, e riuso di risorse ([[5-Macchine aritmetiche_6CFU_v2.pdf#page=1|p. 1]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=5|5]]).
2. [[sommatori-mezzo-e-intero]] — Derivare somma e riporto di due o tre bit ([[5-Macchine aritmetiche_6CFU_v2.pdf#page=6|p. 6]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=10|10]]).
3. [[ripple-carry-e-sottrattore]] — Propagare il carry e unificare addizione/sottrazione mediante complemento a due ([[5-Macchine aritmetiche_6CFU_v2.pdf#page=11|p. 11]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=19|19]]).
4. [[carry-look-ahead]] — Valutare i riporti in parallelo tramite generate e propagate ([[5-Macchine aritmetiche_6CFU_v2.pdf#page=20|p. 20]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=25|25]]).
5. [[carry-select]] — Ridurre la profondità di carry anticipando entrambi i casi ([[5-Macchine aritmetiche_6CFU_v2.pdf#page=26|p. 26]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=28|28]]).
6. [[carry-save]] — Sommare più operandi senza propagare carry a ogni somma parziale ([[5-Macchine aritmetiche_6CFU_v2.pdf#page=29|p. 29]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=35|35]]).
7. [[prodotti-parziali]] — Derivare larghezza del prodotto e peso dei bit parziali ([[5-Macchine aritmetiche_6CFU_v2.pdf#page=36|p. 36]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=43|43]]).
8. [[moltiplicatori-righe-diagonali]] — Confrontare percorsi critici e regolarità ([[5-Macchine aritmetiche_6CFU_v2.pdf#page=44|p. 44]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=52|52]]).
9. [[moltiplicatore-mac]] — Realizzare prodotto e accumulo in una cella ripetitiva ([[5-Macchine aritmetiche_6CFU_v2.pdf#page=53|p. 53]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=57|57]]).
10. [[moltiplicazione-per-colonne]] — Ridurre la matrice di bit a due righe prima dell'addizionatore finale ([[5-Macchine aritmetiche_6CFU_v2.pdf#page=58|p. 58]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=66|66]]).
11. [[moltiplicatore-sequenziale-unsigned]] — Derivare l'algoritmo add/shift e i registri concatenati A e Q ([[5-Macchine aritmetiche_6CFU_v2.pdf#page=67|p. 67]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=71|71]]).
12. [[robertson-complemento-due]] — Trattare i pesi del complemento a due e il passo finale di sottrazione ([[5-Macchine aritmetiche_6CFU_v2.pdf#page=72|p. 72]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=79|79]]).
13. [[booth-moltiplicatore]] — Ricodificare coppie adiacenti e sostituire sequenze di 1 con differenze ([[5-Macchine aritmetiche_6CFU_v2.pdf#page=80|p. 80]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=84|84]]).

---

## Lezione 11 — Macchine aritmetiche — integrazioni 9 CFU
**PDF:** [[5-Macchine aritmetiche_9CFU.pdf]] (pp. 1–108) · **Fonte:** [[macchine-aritmetiche-9cfu-lezione]]

1. [[aritmetica-nove-cfu-richiami]] — Ricondurre gli argomenti comuni a RCA, CLA, carry-select e carry-save ([[5-Macchine aritmetiche_9CFU.pdf#page=1|p. 1]]–[[5-Macchine aritmetiche_9CFU.pdf#page=35|35]]).
2. [[sommatore-bit-seriale]] — Riutilizzare un solo full adder nel tempo ([[5-Macchine aritmetiche_9CFU.pdf#page=36|p. 36]]–[[5-Macchine aritmetiche_9CFU.pdf#page=39|39]]).
3. [[moltiplicatori-nove-cfu-richiami]] — Richiamare matrice dei prodotti parziali e somma per righe e diagonali ([[5-Macchine aritmetiche_9CFU.pdf#page=40|p. 40]]–[[5-Macchine aritmetiche_9CFU.pdf#page=62|62]]).
4. [[contatori-paralleli-per-colonne]] — Confrontare propagazione colonna per colonna e riduzione a livelli ([[5-Macchine aritmetiche_9CFU.pdf#page=63|p. 63]]–[[5-Macchine aritmetiche_9CFU.pdf#page=69|69]]).
5. [[moltiplicatori-signed-richiami]] — Ricondurre i circuiti a celle MAC, Robertson e Booth alle definizioni precedenti ([[5-Macchine aritmetiche_9CFU.pdf#page=70|p. 70]]–[[5-Macchine aritmetiche_9CFU.pdf#page=92|92]]).
6. [[divisione-binaria-manuale]] — Calcolare quoziente e resto dai bit più significativi ([[5-Macchine aritmetiche_9CFU.pdf#page=93|p. 93]]–[[5-Macchine aritmetiche_9CFU.pdf#page=100|100]]).
7. [[restoring-non-restoring]] — Fondere confronto e sottrazione orientando il passo successivo con il segno ([[5-Macchine aritmetiche_9CFU.pdf#page=101|p. 101]]–[[5-Macchine aritmetiche_9CFU.pdf#page=108|108]]).

---

## Lezione 12 — Protocolli di comunicazione
**PDF:** [[6-Protocolli di comunicazione.pdf]] (pp. 1–9) · **Fonte:** [[protocolli-comunicazione-lezione]]

1. [[modelli-protocolli]] — Distinguere validazione del dato tramite tempo condiviso o eventi ([[6-Protocolli di comunicazione.pdf#page=1|p. 1]]–[[6-Protocolli di comunicazione.pdf#page=4|4]]).
2. [[protocolli-handshake]] — Spiegare differenza fra consenso alla richiesta e completamento dell'operazione ([[6-Protocolli di comunicazione.pdf#page=5|p. 5]]–[[6-Protocolli di comunicazione.pdf#page=7|7]]).
3. [[handshake-temporizzazione]] — Seguire data_ready e accepted e prevenire perdite di eventi ([[6-Protocolli di comunicazione.pdf#page=8|p. 8]]–[[6-Protocolli di comunicazione.pdf#page=9|9]]).

---

## Lezione 13 — Interfaccia seriale UART e USART
**PDF:** [[7-Interfaccia seriale.pdf]] (pp. 1–16) · **Fonte:** [[interfaccia-seriale-lezione]]

1. [[uart-frame]] — Definire duplex, baud rate e framing asincrono ([[7-Interfaccia seriale.pdf#page=1|p. 1]]–[[7-Interfaccia seriale.pdf#page=5|5]]).
2. [[uart-campionamento-errori]] — Ricostruire il campionamento a centro bit e distinguere le condizioni di errore ([[7-Interfaccia seriale.pdf#page=6|p. 6]]–[[7-Interfaccia seriale.pdf#page=8|8]]).
3. [[rs232-e-ttl]] — Distinguere il controller UART dalla specifica elettrica e dal cablaggio ([[7-Interfaccia seriale.pdf#page=9|p. 9]]–[[7-Interfaccia seriale.pdf#page=12|12]]).
4. [[uart-architettura]] — Descrivere PISO/SIPO, contatori di bit e baud, stati e segnalazione ([[7-Interfaccia seriale.pdf#page=13|p. 13]]–[[7-Interfaccia seriale.pdf#page=15|15]]).
5. [[usart-sincrona]] — Spiegare differenze di clock e overhead fra UART e USART ([[7-Interfaccia seriale.pdf#page=16|p. 16]]).

---

## Lezione 14 — Controllo cablato e microprogrammato
**PDF:** [[7-Controllo cablato e microprogrammato.pdf]] (pp. 1–18) · **Fonte:** [[controllo-cablato-microprogrammato-lezione]]

1. [[controllo-cablato-datapath]] — Usare una FSM per comandare registri, mux e ALU ([[7-Controllo cablato e microprogrammato.pdf#page=1|p. 1]]–[[7-Controllo cablato e microprogrammato.pdf#page=5|5]]).
2. [[controllo-microprogrammato-mod]] — Costruire ROM, sequenza microPC e salto condizionato ([[7-Controllo cablato e microprogrammato.pdf#page=6|p. 6]]–[[7-Controllo cablato e microprogrammato.pdf#page=8|8]]).
3. [[cpu-controllo-isa]] — Confrontare sequencer cablato e micro-routine per ogni istruzione ISA ([[7-Controllo cablato e microprogrammato.pdf#page=9|p. 9]]–[[7-Controllo cablato e microprogrammato.pdf#page=12|12]]).
4. [[cpu-microfasi-add]] — Eseguire fetch, operand fetch, addizione e scrittura del risultato ([[7-Controllo cablato e microprogrammato.pdf#page=13|p. 13]]–[[7-Controllo cablato e microprogrammato.pdf#page=14|14]]).
5. [[control-store-e-bit-oring]] — Organizzare microistruzioni, salti e codifica compatta ([[7-Controllo cablato e microprogrammato.pdf#page=15|p. 15]]–[[7-Controllo cablato e microprogrammato.pdf#page=18|18]]).

---

## Lezione 15 — Microarchitettura MIC-1 e IJVM
**PDF:** [[8-Il livello microarchitetturale - MIC1.pdf]] (pp. 1–22) · **Fonte:** [[mic1-ijvm-lezione]]

1. [[ijvm-memoria-stack]] — Comprendere costanti, frame locali, operand stack e area metodi ([[8-Il livello microarchitetturale - MIC1.pdf#page=1|p. 1]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=6|6]]).
2. [[ijvm-invoke-return]] — Seguire OBJREF, nuovo LV, link pointer, salvataggio e ripristino ([[8-Il livello microarchitetturale - MIC1.pdf#page=7|p. 7]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=10|10]]).
3. [[mic1-datapath-alu]] — Distinguere bus B, H, C, ALU, shifter e i registri ([[8-Il livello microarchitetturale - MIC1.pdf#page=11|p. 11]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=14|14]]).
4. [[mic1-control-word]] — Spiegare codifica della CW, MPC e salti su condizione/opcode ([[8-Il livello microarchitetturale - MIC1.pdf#page=15|p. 15]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=18|18]]).
5. [[mic1-tempificazione-e-iadd]] — Seguire propagazione, aggiornamento al fronte e microistruzioni legali ([[8-Il livello microarchitetturale - MIC1.pdf#page=19|p. 19]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=22|22]]).

---

## Lezione 16 — Reti di interconnessione e Omega network
**PDF:** [[8-Reti di interconnessione e Omega network.pdf]] (pp. 1–15) · **Fonte:** [[reti-omega-lezione]]

1. [[crossbar-e-reti-multistadio]] — Confrontare risorse, latenza e scalabilità ([[8-Reti di interconnessione e Omega network.pdf#page=1|p. 1]]–[[8-Reti di interconnessione e Omega network.pdf#page=5|5]]).
2. [[omega-perfect-shuffle]] — Determinare il numero di stadi e gli accoppiamenti ([[8-Reti di interconnessione e Omega network.pdf#page=6|p. 6]]–[[8-Reti di interconnessione e Omega network.pdf#page=8|8]]).
3. [[omega-instradamento-conflitti]] — Seguire le scelte MSB-first e riconoscere connessioni bloccate ([[8-Reti di interconnessione e Omega network.pdf#page=9|p. 9]]–[[8-Reti di interconnessione e Omega network.pdf#page=13|13]]).
4. [[store-forward-wormhole]] — Confrontare buffering, latenza e quattro gestioni dei conflitti ([[8-Reti di interconnessione e Omega network.pdf#page=14|p. 14]]–[[8-Reti di interconnessione e Omega network.pdf#page=15|15]]).

---

## Lezione 17 — FPGA e architettura AMD Artix-7
**PDF:** [[Overview FPGA_Xilinx.pdf]] (pp. 1–17) · **Fonte:** [[fpga-artix-7-lezione]]

1. [[risorse-artix]] — Blocchi configurabili e collegamenti programmabili ([[Overview FPGA_Xilinx.pdf#page=1|p. 1]]–[[Overview FPGA_Xilinx.pdf#page=6|6]]).
2. [[slice-lut]] — Come comporre una selezione 16 a 1 ([[Overview FPGA_Xilinx.pdf#page=7|p. 7]]–[[Overview FPGA_Xilinx.pdf#page=10|10]]).
3. [[memoria-fpga]] — Organizzazione e capacità della memoria ([[Overview FPGA_Xilinx.pdf#page=11|p. 11]]–[[Overview FPGA_Xilinx.pdf#page=13|13]]).
4. [[clock-configurazione]] — Come il bitstream determina il circuito ([[Overview FPGA_Xilinx.pdf#page=14|p. 14]]–[[Overview FPGA_Xilinx.pdf#page=17|17]]).

---

## Lezione 18 — Vivado — dal progetto RTL al bitstream
**PDF:** [[VIVADO_System-level design flow.pdf]] (pp. 1–7) · **Fonte:** [[vivado-flusso-lezione]]

1. [[vivado-rtl]] — Creare il progetto e riconoscere i componenti ([[VIVADO_System-level design flow.pdf#page=1|p. 1]]–[[VIVADO_System-level design flow.pdf#page=4|4]]).
2. [[vivado-sintesi]] — Passare dalla descrizione RTL alla netlist tecnologica ([[VIVADO_System-level design flow.pdf#page=5|p. 5]]–[[VIVADO_System-level design flow.pdf#page=6|6]]).
3. [[vivado-implementazione]] — Sequenza delle operazioni sul dispositivo target ([[VIVADO_System-level design flow.pdf#page=7|p. 7]]).

---

## Lezione 19 — Vivado — vincoli e analisi temporale
**PDF:** [[VIVADO_Timing analysis.pdf]] (pp. 1–14) · **Fonte:** [[vivado-timing-lezione]]

1. [[domini-clock]] — Distinguere clock primario, virtuale e generato ([[VIVADO_Timing analysis.pdf#page=1|p. 1]]–[[VIVADO_Timing analysis.pdf#page=5|5]]).
2. [[clock-xdc]] — Vincolare il pin E3 e separare i percorsi interni dagli I/O ([[VIVADO_Timing analysis.pdf#page=6|p. 6]]–[[VIVADO_Timing analysis.pdf#page=7|7]]).
3. [[setup-hold]] — Calcolo del margine sul percorso da registro a registro ([[VIVADO_Timing analysis.pdf#page=8|p. 8]]).
4. [[report-timing]] — Interpretare lo slack dopo il routing ([[VIVADO_Timing analysis.pdf#page=9|p. 9]]–[[VIVADO_Timing analysis.pdf#page=11|11]]).
5. [[timing-adder]] — Inserire registri ai due lati del sommatore ([[VIVADO_Timing analysis.pdf#page=12|p. 12]]–[[VIVADO_Timing analysis.pdf#page=14|14]]).

---
