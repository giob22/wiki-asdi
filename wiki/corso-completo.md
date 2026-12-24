# Architettura dei Sistemi Digitali — corso completo

Testo unico di studio del corso (LM Ingegneria Informatica, UNINA, a.a. 2026-27, Proff. Nicola Mazzocca e Alessandra De Benedictis; esame: elaborato di gruppo, esercizio di progetto in aula (VHDL e simulazione), prova orale). Contiene **solo ciò che sta nei PDF del corso**, nell'ordine delle slide: definizioni, formule, esempi, figure e le dimostrazioni svolte a mano dal docente. I passaggi che le slide saltano sono ricostruiti in una riga dove servono a seguire il discorso; le derivazioni estese, i grafici aggiuntivi e gli esercizi stanno nelle pagine concetto ed esercizio, richiamate in fondo a ogni lezione («Approfondimenti nel wiki»).

**Come leggerlo.** Il riferimento al PDF compare solo nel titolo di ogni sezione (`p. N` apre la pagina). Le equazioni numerate sono quelle delle slide di ciascuna lezione. Il PDF di una lezione si genera con `python output/crea_pdf.py N` (file in `output/pdf/`); il sito di studio si genera da questo file con `python output/crea_sito.py`.

## Indice

| # | Lezione | PDF sorgente |
|---|---|---|
| 1 | [[#Lezione 1 — VHDL: principali elementi sintattici\|VHDL: principali elementi sintattici]] | 1-Principali elementi sintattici VHDL.pdf |
| 2 | [[#Lezione 2 — VHDL: descrizione Dataflow\|VHDL: descrizione Dataflow]] | 2-Descrizione Dataflow.pdf |
| 3 | [[#Lezione 3 — VHDL: descrizione strutturale\|VHDL: descrizione strutturale]] | 3-Descrizione Strutturale.pdf |
| 4 | [[#Lezione 4 — VHDL: tecniche di simulazione e ritardi\|VHDL: tecniche di simulazione e ritardi]] | 4-Tecniche di simulazione e ritardi.pdf |
| 5 | [[#Lezione 5 — VHDL: descrizione comportamentale\|VHDL: descrizione comportamentale]] | 5-Descrizione Comportamentale.pdf |
| 6 | [[#Lezione 6 — Introduzione al progetto digitale\|Introduzione al progetto digitale]] | 1-Introduzione al corso ASDi.pdf |
| 7 | [[#Lezione 7 — Progetto di macchine combinatorie\|Progetto di macchine combinatorie]] | 2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf |
| 8 | [[#Lezione 8 — Progetto di macchine sequenziali\|Progetto di macchine sequenziali]] | 3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf |
| 9 | [[#Lezione 9 — Progetto di contatori\|Progetto di contatori]] | 4-Progetto di contatori.pdf |
| 10 | [[#Lezione 10 — Macchine aritmetiche — programma 6 CFU\|Macchine aritmetiche — programma 6 CFU]] | 5-Macchine aritmetiche_6CFU_v2.pdf |
| 11 | [[#Lezione 11 — Macchine aritmetiche — integrazioni 9 CFU\|Macchine aritmetiche — integrazioni 9 CFU]] | 5-Macchine aritmetiche_9CFU.pdf |
| 12 | [[#Lezione 12 — Protocolli di comunicazione\|Protocolli di comunicazione]] | 6-Protocolli di comunicazione.pdf |
| 13 | [[#Lezione 13 — Interfaccia seriale UART e USART\|Interfaccia seriale UART e USART]] | 7-Interfaccia seriale.pdf |
| 14 | [[#Lezione 14 — Controllo cablato e microprogrammato\|Controllo cablato e microprogrammato]] | 7-Controllo cablato e microprogrammato.pdf |
| 15 | [[#Lezione 15 — Microarchitettura MIC-1 e IJVM\|Microarchitettura MIC-1 e IJVM]] | 8-Il livello microarchitetturale - MIC1.pdf |
| 16 | [[#Lezione 16 — Reti di interconnessione e Omega network\|Reti di interconnessione e Omega network]] | 8-Reti di interconnessione e Omega network.pdf |
| 17 | [[#Lezione 17 — FPGA e architettura AMD Artix-7\|FPGA e architettura AMD Artix-7]] | Overview FPGA_Xilinx.pdf |
| 18 | [[#Lezione 18 — Vivado — dal progetto RTL al bitstream\|Vivado — dal progetto RTL al bitstream]] | VIVADO_System-level design flow.pdf |
| 19 | [[#Lezione 19 — Vivado — vincoli e analisi temporale\|Vivado — vincoli e analisi temporale]] | VIVADO_Timing analysis.pdf |

<!-- Ogni lezione è una sezione «## Lezione N — titolo» (trattino lungo): diventa la pagina lezione-N.html del sito.

## Lezione N — Titolo

*Fonte: file.pdf (N pagine, slide + appunti a mano alle p. ...).*

### Primo argomento · [[file.pdf#page=2|p. 2]], [[file.pdf#page=3|3]]

- Definizione...

$$y(t) = x(t) \ast h(t) \tag{1}$$

![[file-p3-descrizione.png]]
*Didascalia della figura.*

*Approfondimenti nel wiki: [[concetto-a]], [[concetto-b]]*
-->

## Lezione 1 — VHDL: principali elementi sintattici

*Fonte: 1-Principali elementi sintattici VHDL.pdf, 39 pagine (slide «Il VHDL come linguaggio», v1.0).*

### Roadmap · [[1-Principali elementi sintattici VHDL.pdf#page=1|p. 1]]

Elementi lessicali, identificatori, oggetti (costanti, segnali, variabili), tipi (interi, physical, floating, enumerazione, …), array e record, aliasing, subtype, attributi, operatori.

### Elementi lessicali · [[1-Principali elementi sintattici VHDL.pdf#page=2|p. 2]]–[[1-Principali elementi sintattici VHDL.pdf#page=4|4]]

- Il VHDL **non è case sensitive** (a differenza del C), né per gli identificatori né per le parole chiave: `ingresso = INGRESSO = INgrESso`, `Architecture = aRCHITECTURE = aRcHiTeCtURe`.
- **Formato libero**: un'istruzione può essere spezzata su più righe; spazi, tabulazioni e ritorni a capo sono trattati allo stesso modo.
- **Commenti**: iniziano in un punto qualsiasi della riga con due trattini consecutivi e finiscono a fine riga; il simulatore li ignora del tutto.

```vhdl
-- io sono un commento e vengo ignorato!
```

- **Numeri**: interi (`integer`) o reali (`real`).

```vhdl
0    1    987E6        -- numeri interi
0.0  0.5  2.71E-9      -- numeri reali
```

- **Caratteri**: caratteri ASCII tra apici: `'A'  'a'  '"'  ' '`.
- **Stringhe**: array di caratteri tra doppi apici; per mettere `"` dentro una stringa si scrive `""`.

```vhdl
"Io sono una stringa"                       -- stringa
"Io sono la stringa ""stringa"" e voi? "    -- è la sequenza: Io sono la stringa "stringa" e voi?
```

- **Bit string**: notazione binaria, ottale o esadecimale; gli underscore `_` separano le cifre in gruppi e il simulatore li ignora. Il numero 86 si può scrivere:
  - `B"1010110"` — stringa di 7 bit;
  - `O"126"` — 3 cifre ottali (9 bit);
  - `X"56"` — 2 cifre esadecimali (8 bit).
- Il numero di bit su cui è rappresentato 86 è diverso nei tre casi.

### Identificatori · [[1-Principali elementi sintattici VHDL.pdf#page=5|p. 5]]

- Sono nomi definiti dal programmatore per identificare oggetti VHDL, ad es. `overflow`, `signal_1`.
- Non si possono usare le parole riservate (`BEGIN`, `COMPONENT`, `ARCHITECTURE`, …); nelle slide le parole chiave sono in maiuscolo, anche se il VHDL non è case sensitive.
- Un identificatore lecito inizia con una lettera ed è composto da lettere, cifre e underscore `_` **non consecutivi**.
- Gli underscore sono significativi: `questo_segnale` non è `questosegnale`.

### Oggetti: costanti, variabili, segnali · [[1-Principali elementi sintattici VHDL.pdf#page=6|p. 6]]–[[1-Principali elementi sintattici VHDL.pdf#page=7|7]]

- Un **oggetto** è un'entità VHDL con un nome (identificatore unico), un tipo e un valore che appartiene all'insieme dei valori leciti del tipo.
- Tre classi di oggetti:
  1. **Costante** (`CONSTANT`): inizializzata con un valore alla definizione, non più modificabile.
  2. **Variabile** (`VARIABLE`): il valore può cambiare dopo la definizione; si usa **solo nei corpi sequenziali** (`process`). Appena definita deve avere un valore, assegnato esplicitamente (un valore del tipo o un'espressione) o implicitamente (default fissato dallo standard).
  3. **Segnale** (`SIGNAL`): connette moduli fra loro; lecito **solo nei corpi concorrenti** (`architecture`). Anche un segnale ha un valore iniziale, esplicito o implicito.

```vhdl
CONSTANT delay : Time := 5 ns;
```

| Classe | Scopo |
|---|---|
| costanti | parametri fissi di un design |
| variabili | informazione temporanea o stato nei process |
| segnali | collegamenti hardware |

### Tipi · [[1-Principali elementi sintattici VHDL.pdf#page=8|p. 8]]

- Il VHDL è **fortemente tipizzato** (strongly typed).
- Offre diversi tipi base e permette di definire tipi propri, scalari o compositi.
- Tipi scalari: ad es. `Boolean`, `Character`, `Bit`, `Real`. Tipi composti: **array** e **record**.

#### bit e std_logic · [[1-Principali elementi sintattici VHDL.pdf#page=9|p. 9]]

- `bit` ha due valori, `'0'` e `'1'`; `bit_vector` è un array di bit.
- Nei sistemi digitali servono anche stati diversi da alto e basso (alta impedenza, sconosciuto): perciò si usano `std_logic` e `std_logic_vector` al posto di `bit` e `bit_vector`.

| Valore | Significato |
|---|---|
| `'U'` | uninitialized |
| `'X'` | unknown |
| `'0'` | low |
| `'1'` | high |
| `'Z'` | high impedance |
| `'W'` | weak unknown |
| `'L'` | weak low |
| `'H'` | weak high |
| `'-'` | don't care |

```vhdl
SIGNAL s1 : std_logic;
SIGNAL s2 : std_logic_vector(7 DOWNTO 0);   -- segnale composto da 8 "fili"
```

- `STD_LOGIC` e `STD_LOGIC_VECTOR` sono definiti nella libreria `IEEE.std_logic_1164` e sono **obbligatori nei design sintetizzabili**.

#### Interi · [[1-Principali elementi sintattici VHDL.pdf#page=10|p. 10]]

- Un tipo intero è un intervallo di interi entro un range specifico.
- Il tipo predefinito `integer` sta nella libreria standard (`std`); il suo intervallo dipende dall'implementazione, ma lo standard richiede che includa almeno da −2147483647 a +2147483647 (almeno 32 bit).

```vhdl
SIGNAL myint : integer;
myint <= 5;
```

- Per ridurre i bit con cui è implementato un integer si specifica il range: a `myint` vengono assegnati i bit necessari a rappresentare i numeri da −10 a 15, cioè **5 bit**.

```vhdl
SIGNAL myint : integer range -10 TO 15;
```

- `integer` ha due sottotipi: `positive` (da 1) e `natural` (da 0).

#### signed e unsigned · [[1-Principali elementi sintattici VHDL.pdf#page=11|p. 11]]

- I bit di uno `std_logic_vector` hanno tutti lo stesso "peso"; per dare un'interpretazione numerica (ogni bit pesa secondo la sua posizione) si usano i tipi `signed` e `unsigned`.
- Sono definiti nel package `numeric_std`; per usarli si importa anche `std_logic_1164`, perché `numeric_std` lo usa.

```vhdl
library ieee;
use ieee.std_logic_1164.all;
use ieee.numeric_std.all;
-- ....
signal sig  : signed(2 downto 0);
signal sig1 : unsigned(2 downto 0);
-- ....
sig  <= "101";   -- sig  = -3
sig1 <= "101";   -- sig1 = 5
```

> ⚠️ Contraddizione: la slide scrive «sig1 <= "101" (sig=5)»; il valore 5 è quello di `sig1`, non di `sig`.

- Nelle operazioni di somma e sottrazione si possono «mescolare» i tipi:

| Operazione | Operando sinistro | Operando destro | Risultato |
|---|---|---|---|
| `+` e `-` | unsigned | unsigned | unsigned |
| | unsigned | natural | unsigned |
| | natural | unsigned | unsigned |
| | signed | signed | signed |
| | signed | integer | signed |
| | integer | signed | signed |
| | unsigned | std_logic | unsigned |
| | std_logic | unsigned | unsigned |
| | signed | std_logic | signed |
| | std_logic | signed | signed |

#### Conversioni e casting fra tipi · [[1-Principali elementi sintattici VHDL.pdf#page=12|p. 12]]

- `numeric_std` definisce **funzioni** per convertire signed/unsigned in integer e viceversa: `to_integer`, `to_signed`, `to_unsigned`.
- signed/unsigned e `std_logic_vector` si convertono l'uno nell'altro con un **type casting**.

![[vhdl-1-p12-conversioni-tra-tipi.png]]
*A sinistra le funzioni di `numeric_std` (`to_signed(i,size)`, `to_unsigned(i,size)`, `to_integer(s)`, `to_integer(u)`), a destra i type casting (`signed(slv)`, `unsigned(slv)`, `std_logic_vector(s)`, `std_logic_vector(u)`).*

#### Tipo enumerazione · [[1-Principali elementi sintattici VHDL.pdf#page=13|p. 13]]

- È un insieme ordinato di identificatori, tutti distinti; lo stesso identificatore può comparire in tipi enumerazione diversi.
- `TYPE stato IS ('q0', 'q1', 'q2', 'q3')` definisce un nuovo tipo di logica multivalore: `stato` è l'identificatore del tipo, `'q0'`, `'q1'`, `'q2'`, `'q3'` sono gli elementi (definiti per enumerazione), `'q0'` è il valore di default.

> ⚠️ Contraddizione: tra apici può stare un solo carattere (`'0'`, `'Z'`); con nomi di più caratteri gli elementi si scrivono senza apici: `TYPE stato IS (q0, q1, q2, q3);`.

### Array · [[1-Principali elementi sintattici VHDL.pdf#page=14|p. 14]]–[[1-Principali elementi sintattici VHDL.pdf#page=15|15]]

- Un array è una collezione di elementi indicizzati, tutti dello stesso tipo; è un tipo fondamentale del VHDL.
- Può essere monodimensionale (vettore) o multidimensionale.

```vhdl
TYPE myArrayT IS ARRAY (7 DOWNTO 0) of std_logic;
TYPE myType   IS ARRAY (1 to 4, 1 to 4) of bit;
```

- **Constrained**: i limiti degli indici sono fissati nel tipo. **Unconstrained**: i limiti si fissano quando si dichiara un oggetto di quel tipo.

```vhdl
TYPE Vector IS ARRAY(7 DOWNTO 0) of std_logic;          -- constrained
SIGNAL v : Vector;
TYPE VectorT IS ARRAY (INTEGER range <>) of std_logic;  -- unconstrained
SIGNAL v : VectorT (5 downto -5);
```

> ⚠️ Contraddizione: nella slide è scritto `ARAY`; la parola chiave è `ARRAY`.

- Un elemento si indica con nome e indici: `a(1)`, `b(1, 1)`. Una **slice** di elementi contigui di un array monodimensionale si indica con un range: `a(8 TO 15)` è un vettore di 8 elementi di `a`.
- Si assegna un oggetto di tipo `c` con la notazione **posizionale** o con l'**associazione per nome** (l'ordine non conta); le due si possono mescolare, con `others` per tutti gli elementi non specificati.

```vhdl
TYPE c IS ARRAY (1 TO 4) of bit;

segnale_c <= ('1','0','1','1');                          -- posizionale
segnale_c <= (1 => '1', 3 => '1', 4 => '1', 2 => '0');   -- per nome
segnale_c <= (1 => '1', 2 => '0', 3 => '1', 4 => '1');
segnale_c <= ('1', 2 => '0', OTHERS => '1');             -- mista, con others
```

#### Esempio: una ROM · [[1-Principali elementi sintattici VHDL.pdf#page=16|p. 16]]

```vhdl
library ieee;
use ieee.std_logic_1164.all;
use ieee.numeric_std.all;
entity ROM is
    port(
        address : in  std_logic_vector(3 downto 0);
        dout    : out std_logic_vector(3 downto 0)
    );
end entity ROM;
architecture RTL of ROM is
    type MEMORY_16_4 is array (0 to 15) of std_logic_vector(3 downto 0);
    constant ROM_16_4 : MEMORY_16_4 := (
        x"0", x"1", x"2", x"3", x"4", x"5", x"6", x"7",
        x"8", x"9", x"a", x"b", x"c", x"d", x"e", x"f"
    );
begin
    main : process(address)
    begin
        dout <= ROM_16_4(to_integer(unsigned(address)));
    end process main;
end architecture RTL;
```

- L'indice dell'array deve essere un intero tra 0 e 15; `address` è uno `std_logic_vector`, quindi va prima convertito (casting) in `unsigned` e poi in intero.

#### Slice, assegnazioni e concatenazione · [[1-Principali elementi sintattici VHDL.pdf#page=17|p. 17]]

```vhdl
TYPE qit IS ('0', '1', 'Z', 'X');
TYPE qit_nibble IS ARRAY (3 DOWNTO 0) OF qit;
TYPE qit_byte   IS ARRAY (7 DOWNTO 0) OF qit;
TYPE qit_word   IS ARRAY (15 DOWNTO 0) OF qit;
TYPE qit_4by8   IS ARRAY (3 DOWNTO 0, 0 TO 7) OF qit;
TYPE qit_nibble_by_8 IS ARRAY (0 TO 7) OF qit_nibble;
SIGNAL sq1  : qit;
SIGNAL sq4  : qit_nibble;
SIGNAL sq8  : qit_byte;
SIGNAL sq16 : qit_word;
SIGNAL sq_4_8 : qit_4by8;
SIGNAL sq_nibble_8 : qit_nibble_by_8;

sq8 <= sq16(11 DOWNTO 4);                    -- estrae una slice di 8 bit da sq16
sq16(15 DOWNTO 12) <= sq4;                   -- assegna una slice di 4 bit di sq16
sq1 <= sq_4_8(0, 7);                         -- estrae un bit da sq_4_8
sq4 <= sq_nibble_8(2);                       -- assegna il 3° nibble di sq_nibble_8 a sq4
sq8 <= sq8(0) & sq8(7 DOWNTO 1);             -- shift a destra di sq8
sq4 <= sq8(2) & sq8(3) & sq8(4) & sq8(5);    -- concatenazione di alcuni bit di sq8 in un nibble
```

#### Array indicizzato da un tipo discreto: tabella di verità · [[1-Principali elementi sintattici VHDL.pdf#page=18|p. 18]]

- Un tipo discreto (ad es. `qit`) può fare da indice di un array; qui una costante implementa la tabella di verità di una NAND a logica `qit`.

```vhdl
TYPE qit IS ('0', '1', 'Z', 'X');
TYPE qit_2d IS ARRAY (qit, qit) OF qit;
ENTITY nand2_q IS
  PORT (i1, i2 : IN qit; o1 : OUT qit);
END nand2_q;
--
ARCHITECTURE average_delay OF nand2_q IS
  CONSTANT qit_nand2_table : qit_2d := (
  --  '0'  '1'  'Z'  'X'
    ('1', '1', '1', '1'),   -- '0'
    ('1', '0', '0', 'X'),   -- '1'
    ('1', '0', '0', 'X'),   -- 'Z'
    ('1', 'X', 'X', 'X'));  -- 'X'
BEGIN
  o1 <= qit_nand2_table (i1, i2) AFTER 5ns;
END average_delay;
```

### Record · [[1-Principali elementi sintattici VHDL.pdf#page=19|p. 19]]–[[1-Principali elementi sintattici VHDL.pdf#page=21|21]]

- Un record è una collezione di elementi anche di tipo diverso; ci si riferisce a un elemento con il suo identificatore (`oggetto.campo`). Come per gli array, si usa la notazione posizionale o l'associazione per nome.

```vhdl
TYPE a_new_record_type IS RECORD
  id1, id2      : type_1;
  id3           : array_type_2;
  id4, id5, id6 : record_type_3;
END RECORD;

VARIABLE example_1 : a_new_record_type;
-- ...
instr_1.id1 := elem_type_1;
instr_1.id2 := elem_type_1;
instr_1.id3 := elem_array_type_2;
```

- Un record è utile, ad es., per rappresentare il formato e la codifica di un'istruzione di un processore:

```vhdl
TYPE opcode IS (sta, lda, add, sub, and, nop, jmp, jsr);
TYPE mode IS RANGE 0 TO 3
TYPE address IS BIT_VECTOR (10 DOWNTO 0);
TYPE instruction_format IS RECORD
  opc : opcode;
  mde : mode;
  adr : address;
END RECORD;

SIGNAL instr : instruction_format := (nop, 0, "00000000000");
instr.opc <= lda;
instr.mde <= 2;
instr.adr <= "00011110000";
instr <= (lda, 2, "00011110000");
```

- Una costante di tipo record si scrive con i valori degli elementi tra parentesi, nell'ordine della definizione del record.
- Un segnale di tipo record si assegna un elemento alla volta oppure tutto insieme.

> ⚠️ Contraddizione: il codice delle slide ha alcuni refusi: la variabile è dichiarata come `example_1` ma usata come `instr_1`; `and` è una parola riservata e non può essere un valore del tipo `opcode`; manca il `;` dopo `RANGE 0 TO 3`; un tipo array si dichiara con `ARRAY (10 DOWNTO 0) OF BIT` (oppure come `SUBTYPE address IS BIT_VECTOR (10 DOWNTO 0)`).

### Aliasing · [[1-Principali elementi sintattici VHDL.pdf#page=22|p. 22]]

- La dichiarazione `alias` dà un nome alternativo a un oggetto o a una sua parte, per riferirvisi più comodamente; è solo un renaming e non definisce un nuovo oggetto.

```vhdl
VARIABLE instr : BIT_VECTOR(31 DOWNTO 0);
ALIAS op_code : BIT_VECTOR(7 DOWNTO 0) IS instr(31 DOWNTO 24);   -- gli 8 bit più significativi di instr
```

- Uso tipico: nomi simbolici per i bit di un registro di stato.

```vhdl
ALIAS c_flag : BIT IS flag_register(3);
ALIAS v_flag : BIT IS flag_register(2);
ALIAS n_flag : BIT IS flag_register(1);
ALIAS z_flag : BIT IS flag_register(0);
```

### Subtype · [[1-Principali elementi sintattici VHDL.pdf#page=23|p. 23]]–[[1-Principali elementi sintattici VHDL.pdf#page=24|24]]

1. Un subtype usa un sottoinsieme dei valori di un tipo:

```vhdl
SUBTYPE digits IS character RANGE '0' to '9';
```
2. Un subtype rende constrained un array unconstrained, fissando i limiti degli indici:

```vhdl
SUBTYPE id   IS string(1 TO 20);
SUBTYPE word IS bit_vector(31 DOWNTO 0);
```

- Subtype numerici predefiniti:

```vhdl
SUBTYPE natural  IS integer RANGE 0 TO highest_integer;
SUBTYPE positive IS integer RANGE 1 TO highest_integer;
```

Un subtype rimane compatibile con BIT_VECTOR. La dichiarazione TYPE crea invece un tipo distinto.

```vhdl
SUBTYPE compatible_nibble_bits IS BIT_VECTOR (3 DOWNTO 0);
TYPE nibble_bits IS ARRAY (3 DOWNTO 0) OF BIT;
```

### Attributi · [[1-Principali elementi sintattici VHDL.pdf#page=25|p. 25]]

- Molti oggetti VHDL (tipi enumerativi e discreti, tipi array, segnali, …) possono avere informazioni aggiuntive associate tramite **attributi**.
- Esistono molti attributi predefiniti per tipi, array e segnali; altri li può definire l'utente (raramente).
- Per descrivere i sistemi gli attributi si usano poco; utili `'event` e `'stable`. Un'applicazione molto utile è dare **direttive al sintetizzatore** (rimuovi la gerarchia, tratta come black box, …).
- Il Navabi tratta in dettaglio gli attributi dei tipi scalari, discreti, degli array e dei segnali.
- Si accede a un attributo con l'apice `'` (tick): `obj'attr` è l'attributo `attr` dell'oggetto `obj`.

#### Attributi dei range · [[1-Principali elementi sintattici VHDL.pdf#page=26|p. 26]]

```vhdl
T'left    -- limite sinistro di T
T'right   -- limite destro di T
T'low     -- limite inferiore di T (l'elemento "minore")
T'high    -- limite superiore di T

TYPE T1 IS RANGE(0 to 10);      -- ascending range
T'left = T'low = 0;
T'right = T'high = 10;

TYPE T2 IS RANGE(10 downto 0);  -- descending range
T'left = T'high = 10;
T'right = T'low = 0;
```

> ⚠️ Contraddizione: nella slide il commento di `T'left` dice «l'elemento definito più a destra» e quello di `T'right` «analogamente a sinistra»: è il contrario (`'left` è il limite scritto a sinistra nella dichiarazione). La riga `T'left = T'high = = 10` ha un `=` di troppo.

#### Attributi di un tipo enumerativo · [[1-Principali elementi sintattici VHDL.pdf#page=27|p. 27]]

```vhdl
TYPE qit IS ('0', '1', 'Z', 'X');
SUBTYPE tit IS qit RANGE '0' TO 'Z';
```

| Attributo | Descrizione | Esempio | Risultato |
|---|---|---|---|
| `'BASE` | tipo base | `tit'BASE` | `qit` |
| `'LEFT` | limite sinistro del tipo o subtype | `tit'LEFT` / `qit'LEFT` | `'0'` / `'0'` |
| `'RIGHT` | limite destro del tipo o subtype | `tit'RIGHT` / `qit'RIGHT` | `'Z'` / `'X'` |
| `'HIGH` | limite superiore del tipo o subtype | `INTEGER'HIGH` / `tit'HIGH` | grande / `'Z'` |
| `'LOW` | limite inferiore del tipo o subtype | `POSITIVE'LOW` / `qit'LOW` | `1` / `'0'` |
| `'POS(V)` | posizione del valore V nel tipo base | `qit'POS('Z')` / `tit'POS('X')` | `2` / `3` |
| `'VAL(P)` | valore alla posizione P nel tipo base | `qit'VAL(3)` / `tit'VAL(3)` | `'X'` / `'X'` |
| `'SUCC(V)` | valore dopo V nel tipo base | `tit'SUCC('Z')` | `'X'` |
| `'PRED(V)` | valore prima di V nel tipo base | `tit'PRED('1')` | `'0'` |
| `'LEFTOF(V)` | valore a sinistra di V nel tipo base | `tit'LEFTOF('1')` / `tit'LEFTOF('0')` | `'0'` / errore |
| `'RIGHTOF(V)` | valore a destra di V nel tipo base | `tit'RIGHTOF('1')` / `tit'RIGHTOF('Z')` | `'Z'` / `'X'` |

#### Attributi degli array · [[1-Principali elementi sintattici VHDL.pdf#page=28|p. 28]]

```vhdl
TYPE qit_4by8 IS ARRAY (3 DOWNTO 0, 0 TO 7) OF qit;
SIGNAL sq_4_8 : qit_4by8;
```

| Attributo | Descrizione | Esempio | Risultato |
|---|---|---|---|
| `'LEFT` | limite sinistro | `sq_4_8'LEFT(1)` | 3 |
| `'RIGHT` | limite destro | `sq_4_8'RIGHT` / `sq_4_8'RIGHT(2)` | 0 / 7 |
| `'HIGH` | limite superiore | `sq_4_8'HIGH(2)` | 7 |
| `'LOW` | limite inferiore | `sq_4_8'LOW(2)` | 0 |
| `'RANGE` | range | `sq_4_8'RANGE(2)` / `sq_4_8'RANGE(1)` | `0 TO 7` / `3 DOWNTO 0` |
| `'REVERSE_RANGE` | range rovesciato | `sq_4_8'REVERSE_RANGE(2)` / `sq_4_8'REVERSE_RANGE(1)` | `7 DOWNTO 0` / `0 TO 3` |
| `'LENGTH` | lunghezza | `sq_4_8'LENGTH` | 4 |

Il numero tra parentesi è la dimensione dell'array (senza numero si intende la prima). Nella slide `'LOW(2)` è scritto `'LOWS(2)`.

#### Attributi dei segnali · [[1-Principali elementi sintattici VHDL.pdf#page=29|p. 29]]–[[1-Principali elementi sintattici VHDL.pdf#page=31|31]]

```vhdl
SIGNAL s1 : BIT;
```

Nella colonna T/E: **EV** = basato sugli eventi, **TR** = basato sulle transazioni; «Kind» dice se l'attributo è un segnale o un valore.

| Attributo | T/E | Esempio | Kind | Tipo | Descrizione |
|---|---|---|---|---|---|
| `'DELAYED` | – | `s1'DELAYED(5 NS)` | SIGNAL | come s1 | copia di s1 ritardata di 5 ns; senza parametro o con 0, ritardata di un delta. Equivale a un ritardo TRANSPORT di s1 |
| `'STABLE` | EV | `s1'STABLE(5 NS)` | SIGNAL | BOOLEAN | TRUE se s1 non è cambiato negli ultimi 5 ns; senza parametro o con 0, TRUE se s1 non è cambiato nel tempo di simulazione corrente |
| `'EVENT` | EV | `s1'EVENT` | valore | BOOLEAN | TRUE per il ciclo di simulazione (delta) in cui s1 cambia |
| `'LAST_EVENT` | EV | `s1'LAST_EVENT` | valore | TIME | tempo trascorso dall'ultimo cambio di valore di s1; 0 se `s1'EVENT` è TRUE |
| `'LAST_VALUE` | EV | `s1'LAST_VALUE` | valore | come s1 | valore di s1 prima dell'evento più recente |
| `'QUIET` | TR | `s1'QUIET(5 NS)` | SIGNAL | BOOLEAN | TRUE se su s1 non c'è stata nessuna transazione negli ultimi 5 ns; senza parametro o con 0, nel ciclo di simulazione corrente |
| `'ACTIVE` | TR | `s1'ACTIVE` | valore | BOOLEAN | TRUE per il ciclo di simulazione in cui s1 ha avuto una transazione |
| `'LAST_ACTIVE` | TR | `s1'LAST_ACTIVE` | valore | TIME | tempo trascorso dall'ultima transazione su s1; 0 se `s1'ACTIVE` è TRUE |
| `'TRANSACTION` | TR | `s1'TRANSACTION` | SIGNAL | BIT | segnale che commuta a ogni transazione su s1 |

![[vhdl-1-p31-attributi-segnale-forme-d-onda.png]]
*Un esempio con un segnale: transazioni su s1 a 15, 30, 45 e 60 ns (riquadri grigi), di cui solo quelle a 30 ns (0→1) e 45 ns (1→0) cambiano il valore, cioè sono eventi. Sotto, l'andamento di ciascun attributo.*

#### Esempio: fronte di discesa del clock · [[1-Principali elementi sintattici VHDL.pdf#page=32|p. 32]]

- Uso tipico degli attributi dei segnali: riconoscere il fronte attivo di un clock. Flip-flop D attivo sul fronte di discesa:

```vhdl
ENTITY brief_d_flip_flop IS
  PORT (d, c : IN BIT; q : OUT BIT);
END brief_d_flip_flop;
--
ARCHITECTURE falling_edge OF brief_d_flip_flop IS
  SIGNAL tmp : BIT;
BEGIN
  tmp <= d WHEN (c = '0' AND NOT c'STABLE) ELSE tmp;
  q <= tmp AFTER 8 NS;
END falling_edge;
```

### Operatori · [[1-Principali elementi sintattici VHDL.pdf#page=33|p. 33]]

Classi di operatori, in ordine di priorità (le parentesi cambiano l'ordine):

| Classe | Operatori |
|---|---|
| vari | `**` `abs` `not` |
| moltiplicativi | `*` `/` `mod` `rem` |
| di segno | `+` `-` |
| di addizione | `+` `-` `&` |
| di shift | `sll` `srl` `sla` `sra` `rol` `ror` |
| relazionali | `=` `/=` `<` `<=` `>` `>=` |
| logici | `and` `or` `nand` `nor` `xor` `xnor` |

#### Operatori vari e moltiplicativi · [[1-Principali elementi sintattici VHDL.pdf#page=34|p. 34]]–[[1-Principali elementi sintattici VHDL.pdf#page=35|35]]

- `**` esponenziazione, `ABS` valore assoluto; `*` moltiplicazione, `/` divisione, `mod` modulo, `rem` resto.

```vhdl
VARIABLE A,B,C : Integer;
A := 2; B := 8;
C := A ** B;      -- C = 2 ** 8 = 256
A := 4; B := -2;
C := A ** B;      -- C = 4 ** (-2) = 1 / (4**2) = 0.0625
A := -14;
C := ABS (A);     -- C = 14

VARIABLE X,Y,Z : Real;
A := 2; B := 8;
C := A * B;       -- C = 2 * 8 = 16
X := 4; Y := -8;
Z := X / Y;       -- Z = 4 / (-8) = -0.5
A := 9; B := 7;
C := A MOD B;     -- C = 9 mod 7 = 2
```

> ⚠️ Contraddizione: con `C` di tipo `Integer` il risultato 0.0625 non è rappresentabile: per gli interi l'esponente deve essere non negativo; il valore 0.0625 si ottiene con una base reale (`4.0 ** (-2)`). Allo stesso modo, con `X` e `Y` di tipo `Real` si scrive `X := 4.0; Y := -8.0;`.

#### Operatori di addizione · [[1-Principali elementi sintattici VHDL.pdf#page=36|p. 36]]

- `+` addizione, `-` sottrazione, `&` concatenamento.

```vhdl
VARIABLE A,B,C : Integer;
A := 2; B := 8;
C := A + B;       -- C = 2 + 8 = 10

SIGNAL sq4 : std_logic_vector(3 DOWNTO 0);
SIGNAL sq8 : std_logic_vector(7 DOWNTO 0);
sq4 <= sq8(2) & sq8(3) & sq8(4) & sq8(5);
```

#### Operatori di shift · [[1-Principali elementi sintattici VHDL.pdf#page=37|p. 37]]

- `sll` shift left logical, `srl` shift right logical, `sla` shift left arithmetic, `sra` shift right arithmetic, `rol` rotate left logical, `ror` rotate right logical.

```vhdl
variable A, C : BIT_VECTOR(3 downto 0);
A := ('1','0','1','1');
C := A sll 1;     -- ('0','1','1','0')
C := A sll 3;     -- ('1','0','0','0')
C := A sla 1;     -- ('0','1','1','1')
C := A sla 3;     -- ('1','1','1','1')
C := A rol 1;     -- ('0','1','1','1')
C := A rol 2;     -- ('1','1','0','1')
```

> ⚠️ Contraddizione: `1011 rol 2` dà `1110`, non `1101` (`1101` è `1011 ror 1`).

#### Operatori relazionali · [[1-Principali elementi sintattici VHDL.pdf#page=38|p. 38]]

- `=` uguaglianza, `/=` diseguaglianza, `<` minore, `<=` minore o uguale, `>` maggiore, `>=` maggiore o uguale.

```vhdl
variable A : REAL := 100.0;
variable B : BIT_VECTOR(7 downto 0) := ('0','0','0','0','0','0','0','0');
variable C, D : BIT_VECTOR(1 to 0);
A /= 342.54                                   -- True
A = 100.0                                     -- True
B /= ('1','0','0','0','0','0','0','0')        -- True
C = D                                         -- True
A > 42.54                                     -- True
A >= 100.0                                    -- True
B < ('1','0','0','0','0','0','0','0')         -- True
C <= B                                        -- True
```

#### Operatori logici · [[1-Principali elementi sintattici VHDL.pdf#page=39|p. 39]]

- `and`, `or`, `nand`, `nor`, `xor`, `xnor`, `not`.

```vhdl
variable A, B, C, D, Y : BIT := '1';
Y := (A AND (B XNOR C)) NOR D;
```

*Approfondimenti nel wiki: [[elementi-lessicali-vhdl]], [[oggetti-vhdl]], [[tipi-vhdl]], [[std-logic]], [[signed-unsigned]], [[array-vhdl]], [[record-vhdl]], [[alias-vhdl]], [[subtype-vhdl]], [[attributi-vhdl]], [[operatori-vhdl]]*

## Lezione 2 — VHDL: descrizione Dataflow

*Fonte: 2-Descrizione Dataflow.pdf, 12 pagine (slide «VHDL Dataflow», v1.2).*

### Roadmap · [[2-Descrizione Dataflow.pdf#page=1|p. 1]]

Come si descrive in VHDL la struttura di un sistema digitale con una descrizione di tipo **data-flow**: espressioni e operatori, assegnazione concorrente, assegnazione condizionata, assegnazione selezionata, esempi.

> ⚠️ Contraddizione: nell'outline della slide «assegnazione concorrente» compare due volte; la quarta voce è l'assegnazione selezionata.

### Espressioni e operatori · [[2-Descrizione Dataflow.pdf#page=2|p. 2]]–[[2-Descrizione Dataflow.pdf#page=3|3]]

- A un segnale, a una variabile o a una costante si può associare il risultato di un'**espressione** che coinvolge altri valori; **non si possono mischiare segnali e variabili**.
- Un'espressione combina operandi (valori di segnali, costanti, variabili) tramite operatori, come negli altri linguaggi di programmazione.
- Operatori predefiniti in ordine di priorità decrescente (le parentesi cambiano l'ordine di valutazione):

| Priorità | Operatori |
|---|---|
| più alta | `**` `abs` `not` |
| | `*` `/` `mod` `rem` |
| | `+` `-` (segno) |
| | `+` `-` `&` |
| | `=` `/=` `<` `<=` `>` `>=` |
| più bassa | `and` `or` `nand` `nor` `xor` |

- **Relazionali** (`=`, `/=` diverso, `<`, `<=`, `>`, `>=`): si applicano a elementi dello **stesso tipo** e producono un `boolean`.
- **Aritmetici** (`**` elevamento a potenza, `abs`, `*`, `/`, `mod`, `rem` resto, `+`, `-`): solo sui tipi numerici (integer, floating point, physical); danno un valore dello stesso tipo (oppure overflow e underflow).
- **Logici** (`and`, `or`, `nand`, `nor`, `xor`, `not`): su `bit`, `std_logic` e `boolean`, ma anche su `bit_vector` e `std_logic_vector` (**word gate**).
- `&` concatena più oggetti ottenendo un array.
- L'utente può definire nuovi operatori e fare **overloading** di quelli esistenti.

### Assegnazione concorrente · [[2-Descrizione Dataflow.pdf#page=4|p. 4]]–[[2-Descrizione Dataflow.pdf#page=5|5]]

- Le assegnazioni di segnale **concorrenti** stanno nel corpo di un'`architecture`; quelle nel corpo di un `process` si chiamano **sequenziali**.
- Un'assegnazione concorrente si **attiva ogni volta che varia uno dei segnali da cui dipende** il segnale assegnato:

```vhdl
S <= NOT ((A XOR B) AND C);
```

- Nel corpo di un'architecture sono **concorrenti fra loro**: tutte le assegnazioni di segnale (incondizionate, condizionate, selezionate), tutte le istanziazioni di blocchi, tutti i process.
- Il **target** di un'assegnazione può essere un segnale semplice, un segnale indicizzato (`a(5)`), una slice (`a(5 downto 0)`) o un segnale aggregato (`a(5) & a(2)`). Il simbolo di assegnazione fra segnali è `<=`.

```vhdl
S <= A XOR B;
S(0) <= A(0) XOR B(0);
S(3 downto 0) <= A(3 downto 0) XOR B(3 downto 0);
S(1) & S(0) <= A(1 downto 0) XOR B(1 downto 0);
```

> ⚠️ Contraddizione: la concatenazione `S(1) & S(0)` non può fare da target; un target aggregato si scrive come aggregato: `(S(1), S(0)) <= A(1 downto 0) XOR B(1 downto 0);`.

- Tre tipi di assegnazioni concorrenti fra segnali:
  1. **incondizionata**: la waveform assegnata al segnale è fissa;
  2. **condizionata**: la waveform è scelta con un costrutto if-then-else;
  3. **selezionata**: la waveform è scelta con un costrutto di tipo case.

### Assegnazione incondizionata · [[2-Descrizione Dataflow.pdf#page=6|p. 6]]

Un'espressione che coinvolge diverse forme d'onda è semplicemente assegnata a un segnale. Esempio, un half adder:

```vhdl
ARCHITECTURE dataflow OF HalfAdder IS
BEGIN
  Sum   <= A XOR B;
  Carry <= A AND B;
END ARCHITECTURE dataflow;
```

### Assegnazione condizionata · [[2-Descrizione Dataflow.pdf#page=7|p. 7]]–[[2-Descrizione Dataflow.pdf#page=9|9]]

```vhdl
segnale <= waveform_1 WHEN condizione_1 ELSE
           waveform_2 WHEN condizione_2 ELSE
           ...
           waveform_(n-1) WHEN condizione_(n-2) ELSE
           waveform_n;
```

- Sceglie la waveform da assegnare al segnale target (fra `waveform_1` … `waveform_n`) a seconda di quale condizione booleana è verificata.
- Le condizioni possono **sovrapporsi**: in tal caso l'**ordine di valutazione** (dalla prima fino all'`ELSE` finale) è decisivo.
- Deve terminare con un `ELSE` senza condizione.

> ⚠️ Contraddizione: con `n` waveform le condizioni sono `n-1`, quindi l'ultima è `condizione_(n-1)`, non `condizione_(n-2)`.

**Buffer tristate** con segnale di abilitazione `Enable`: quando `Enable` è alto `BufOut` prende `BufIn`, altrimenti il valore tristate `'Z'`.

```vhdl
ARCHITECTURE dataflow OF TriStateBuffer IS
BEGIN
  BufOut <= BufIn WHEN Enable = '1
            ELSE 'Z';
END ARCHITECTURE dataflow;
```

> ⚠️ Contraddizione: nella slide manca l'apice di chiusura: la condizione è `Enable = '1'`.

**Multiplexer 2 a 1 su un bit con abilitazione tristate**: è un mux con ingresso di selezione `sel`, la cui uscita è l'ingresso di una tristate controllata da `en`; l'esempio contiene anche i ritardi di propagazione `Tpd`.

```vhdl
mux_out <= 'Z'  AFTER Tpd WHEN en = '0' ELSE
           in_0 AFTER Tpd WHEN sel = '0' ELSE
           in_1 AFTER Tpd;
```

- Un'assegnazione condizionata è un'**abbreviazione di un process** con assegnazioni di segnali sotto condizioni `IF … THEN`; `[sensitivity_list]` è l'insieme dei segnali da cui dipendono le clausole:

```vhdl
PROCESS
  IF condition_1 THEN
    segnale <= waveform_1;
  ELSIF condition_2 THEN
    segnale <= waveform_2;
  ELSIF ...
  ELSE
    segnale <= waveform_n;
  WAIT [sensitivity_list];
END PROCESS;
```

> ⚠️ Contraddizione: nel process della slide manca `END IF;` prima del `WAIT`.

### Assegnazione selezionata · [[2-Descrizione Dataflow.pdf#page=10|p. 10]]–[[2-Descrizione Dataflow.pdf#page=11|11]]

```vhdl
WITH segnale_di_selezione SELECT
  segnale <= waveform_1 WHEN caso_1,
             waveform_2 WHEN caso_2,
             ...
             waveform_n WHEN caso_n;
```

- Sceglie la waveform da assegnare al segnale target a seconda del **valore** (`caso_1` … `caso_n`) assunto dal segnale di selezione.
- I casi devono essere **esaustivi** (a meno di usare un caso `OTHERS`) e **mutuamente esclusivi** (non possono sovrapporsi).
- È un'abbreviazione di un process con le assegnazioni in un costrutto `CASE`; la sensitivity list del `WAIT` contiene tutti i segnali usati nelle forme d'onda e nell'espressione del segnale di selezione:

```vhdl
PROCESS
  CASE segnale_di_selezione IS
    WHEN caso_1 => s <= waveform_1;
    WHEN caso_2 => s <= waveform_2;
    ...
    WHEN caso_n => s <= waveform_n;
  END CASE;
  WAIT [ sensitivity_list ];
END PROCESS;
```

> ⚠️ Contraddizione: la slide scrive «una assegnazione condizionata è un'abbreviazione per un processo … CASE»: si tratta dell'assegnazione **selezionata**. Nel process equivalente il target `s` è il `segnale` dell'assegnazione.

### Confronto fra assegnazioni · [[2-Descrizione Dataflow.pdf#page=12|p. 12]]

| | Condizionata (`WHEN … ELSE`) | Selezionata (`WITH … SELECT`) |
|---|---|---|
| casi | non mutuamente esclusivi | mutuamente esclusivi |
| valutazione | sequenziale: la prima condizione vera determina l'assegnazione | nessun ordine di scansione, confronti «in parallelo» |

- Se tutti i casi di un'assegnazione condizionata sono mutuamente esclusivi, il costrutto è equivalente a un'assegnazione selezionata.

*Approfondimenti nel wiki: [[descrizione-dataflow]], [[assegnazione-concorrente]], [[assegnazione-condizionata]], [[assegnazione-selezionata]], [[operatori-vhdl]], [[half-adder]], [[buffer-tristate]], [[multiplexer]]*

## Lezione 3 — VHDL: descrizione strutturale

*Fonte: 3-Descrizione Strutturale.pdf, 31 pagine (slide «VHDL Strutturale», v1.1).*

### Roadmap · [[3-Descrizione Strutturale.pdf#page=1|p. 1]]

Descrizione di un design digitale: entity e architecture, binding di architecture ed entity, istanziazione di componenti, parametrizzazione del design con i generics, assegnazione concorrente, costrutti generate.

### Entity e architecture · [[3-Descrizione Strutturale.pdf#page=2|p. 2]]

- Un sistema digitale si progetta come un insieme di **moduli organizzati gerarchicamente in un albero**: un modulo più esterno (**top-level module**, la radice) istanzia e collega altri moduli, che a loro volta ne istanziano altri, fino a moduli «elementari» (atomici).
- Ogni modulo (design entity, design module) ha un insieme di terminali di I/O (**ports**) che formano la sua interfaccia con il mondo.
- In VHDL un modulo può essere usato come **componente** o come **top-level module** del design.
- Ogni modulo è descritto da due parti:
  - una **entity**: l'interfaccia del modulo (segnali di ingresso/uscita e altri parametri, i generics);
  - una **architecture**: il funzionamento del sistema, cioè il legame fra i pin di ingresso e di uscita.

### Entity · [[3-Descrizione Strutturale.pdf#page=3|p. 3]]–[[3-Descrizione Strutturale.pdf#page=5|5]]

- La dichiarazione di entity dichiara gli «oggetti» (segnali di I/O ed eventuali generics) usabili nell'implementazione:
  - specifica il componente in termini dei suoi **port**: nome, tipo e direzione (**mode**);
  - può specificare **costanti** (i generics) che controllano struttura e comportamento dell'entity.

```vhdl
ENTITY component_name
  dichiarazione del nome, del tipo e del modo di tutti i porti
  (opzionale) dichiarazione del nome, del tipo e del valore dei generics
END component_name;
```

- La dichiarazione di entity è la **parte formale**: specifica tipi e modi dei port (e dei generics). I segnali effettivamente collegati (e il valore attuale dei generics) si specificano **all'istanziazione**: lì si stabilisce la corrispondenza fra port e segnali, e i segnali sono i **parametri effettivi**.
- Dentro l'architecture si usano i nomi dei port per riferirsi ai segnali che verranno collegati.
- **Significato hardware**: istanziare un modulo e specificarne i collegamenti equivale a usare un componente (ad es. un integrato della serie 74) e collegarne i piedini con dei fili (segnali), collegando così più componenti fra loro.

```vhdl
ENTITY nome_entita IS
  PORT (
    nome_segnale_1 : modo_segnale_1 tipo_segnale_1;
    nome_segnale_2 : modo_segnale_2 tipo_segnale_2;
    ...
    nome_segnale_N : modo_segnale_N tipo_segnale_N;
    nome_generic_1 : tipo_generic_1 [:= valore_generic_1];
    ...
    nome_generic_M : tipo_generic_M [:= valore_generic_M] );
END nome_entita;

ENTITY nome_entita IS
  PORT (
    nome_segnale_1 : modo_segnale_1 tipo_segnale_1;
    nome_segnale_2 : modo_segnale_2 tipo_segnale_2;
    ...
    nome_segnale_N : modo_segnale_N tipo_segnale_N;
  );
END nome_entita;
```

- Il nome dell'entity è `nome_entita`; per ogni port i = 1…N: `nome_segnale_i` è il nome dell'i-esimo segnale, `modo_i` il modo di interazione con l'esterno (`IN`, `OUT`, `INOUT`, `BUFFER`), `tipo_segnale_i` il tipo, cioè l'insieme dei valori che il segnale può assumere in ogni istante (analogo al tipo di una variabile software).

> ⚠️ Contraddizione: nel primo schema i generics compaiono dentro `PORT (…)`: vanno dichiarati in una clausola `GENERIC (…);` separata, prima di `PORT` (come nell'esempio della ROM). Nel secondo schema l'ultimo port non deve terminare con `;` prima della `)`.

### Port · [[3-Descrizione Strutturale.pdf#page=6|p. 6]]–[[3-Descrizione Strutturale.pdf#page=7|7]]

- Ogni port ha un **nome**, un **tipo** e un **modo**.
- Il tipo è l'insieme di valori che qualunque segnale connesso al port può assumere: se un port è `std_logic`, tutti i segnali collegati devono essere `std_logic`.
- A un port si possono collegare **solo segnali**, di tipo compatibile con quello del port (il VHDL è strong-typed).
- Il **modo** fissa la direzione in cui i dati passano fra modulo e mondo esterno. Quattro modi:
  - **IN**: il port è solo un ingresso; il circuito che lo pilota (driver) è esterno all'entità;
  - **OUT**: il port è un'uscita e il driver è interno; il valore di un pin `OUT` **non può essere letto** dentro l'entità;
  - **BUFFER**: port di uscita il cui valore **può anche essere letto** dentro l'entità;
  - **INOUT**: il segnale si usa sia come ingresso sia come uscita (ad es. un bus dati bidirezionale).
- È consigliabile usare `inout` solo nella top-level entity e **non usare** il modo `buffer`.

```vhdl
ENTITY nome_entita IS PORT (
  A : IN bit;
  B : IN bit_vector(0 to 3);
  Z : OUT bit );
```

![[vhdl-3-p7-modi-dei-port.png]]
*I modi dei port: con `out` il valore riletto all'interno passa da un segnale interno (`W_OUTPUT`); con `buffer` si rilegge direttamente l'uscita (`OUTPUT`); `inout` (`BIDIR`) è un terminale bidirezionale.*

### Generics · [[3-Descrizione Strutturale.pdf#page=8|p. 8]]–[[3-Descrizione Strutturale.pdf#page=9|9]]

- I generics si specificano nell'interfaccia di un'entity e **parametrizzano la descrizione**: rispetto al numero di bit di ingressi e uscite, esplicitando caratteristiche del timing (tempi di propagazione, …), definendo parametri fisici del modulo (capacità dei nodi di ingresso o uscita, dipendenza dalla temperatura, …).
- Il valore di un generic va specificato in almeno uno di questi modi:
  1. come **valore di default** nella dichiarazione di entity (sempre raccomandato, per assicurare che il componente sia sintetizzabile e simulabile);
  2. nella **dichiarazione del component**;
  3. nell'**istanziazione del component**.
- Se se ne usano più d'uno vale quello a **priorità maggiore**: il caso 3 sovrascrive gli altri, e così via.
- Come generics si possono usare solo quantità **costanti** (classe constant) o **espressioni statiche** (che coinvolgono solo costanti).
- Esempio: una **ROM** come classe di entity che differiscono nei parametri della struttura; due generics fissano i bit del data bus e dell'address bus, e la ROM memorizza $2^{depth}$ word di `width` bit.

```vhdl
ENTITY rom IS
  GENERIC( width : positive := 32;
           depth : positive := 4);
  PORT(
    enable  : IN std_logic;
    address : IN std_logic_vector(depth-1 downto 0);
    data    : OUT std_logic_vector(width-1 downto 0) );
END rom;
```

- Se non c'è un valore di default, i valori effettivi vanno dati nella dichiarazione o nell'istanziazione: alla fine i generics **devono essere risolti**.

### Architecture · [[3-Descrizione Strutturale.pdf#page=10|p. 10]]–[[3-Descrizione Strutturale.pdf#page=12|12]]

- L'interfaccia definisce come il modulo interagisce con il mondo esterno; un'architecture descrive **una particolare implementazione** del modulo.
- Per una stessa interfaccia possono esistere **più architecture**: ognuna descrive lo stesso modulo da punti di vista (livelli di astrazione) o livelli di dettaglio diversi; all'istanziazione bisogna allora scegliere il **binding**.
- Un'architecture ha due parti: una **parte dichiarativa**, dove si definiscono gli oggetti usati nella descrizione (tipi, segnali, costanti, component, …), e un **corpo** (architecture body), la descrizione vera e propria, che usa i segnali e i generics dell'interfaccia e gli oggetti dichiarati.

```vhdl
ARCHITECTURE identifier OF entity_name IS
  dichiarazioni iniziali                          -- parte dichiarativa
BEGIN
  Specifica del componente in funzione degli
  ingressi, dei parametri fisici e degli altri parametri.   -- architecture body
END identifier;

ARCHITECTURE nome_architettura OF nome_entita IS
  dichiarazioni dei tipi usati
  definizione delle costanti
  dichiarazioni dei segnali interni al modulo
  definizione di funzioni o procedure
  dichiarazioni dei componenti
  specificazione della configurazione dei componenti (binding)
BEGIN
  statement concorrente
  ...
  statement concorrente
END nome_architettura;
```

#### Parte dichiarativa: tipi, segnali e costanti · [[3-Descrizione Strutturale.pdf#page=13|p. 13]]

```vhdl
TYPE nome_tipo : definizione_tipo;                           -- dichiarazione di tipo
CONSTANT nome_costante : tipo_costante := valore_costante;   -- dichiarazione di costante
SIGNAL nome_segnale : tipo_segnale [:= valore_iniziale];      -- dichiarazione di segnali
```

- Tutte le dichiarazioni sono **locali al modulo**.
- Tipi e costanti rendono la descrizione più leggibile e manutenibile.
- I segnali «istanziano» dei **fili** che collegano fra loro i blocchi logici dell'architecture body, comunque siano descritti (assegnazioni, istanziazione di blocchi, process, …).

```vhdl
TYPE std_ulogic IS ( U , X , 0 , -- indefinito, pi  driver, 0 logico,
     1 , Z , W , L , H , - );    -- 1 logico, weak X, 0, 1, don t care
CONSTANT t_clock : time := 10ns;
SIGNAL in0 : std_ulogic :=  1 ;
SIGANL in1 : bit;
```

> ⚠️ Contraddizione: nel codice della slide mancano gli apici (`'U', 'X', '0', …`, `:= '1'`), la dichiarazione di tipo si scrive `TYPE nome_tipo IS definizione_tipo;` e `SIGANL` sta per `SIGNAL`. Il commento «pi driver» è «più driver»: `'X'` indica un conflitto fra più driver.

#### Parte dichiarativa: component e binding · [[3-Descrizione Strutturale.pdf#page=14|p. 14]]

- Le **dichiarazioni di componenti** definiscono le interfacce delle design entity usate; le **specificazioni di configurazione** fissano, per ogni istanza di un component, quale architecture usare.
- La dichiarazione di un component è simile alla definizione di un'entity: stesse informazioni per i segnali (nome, modo, tipo) e per i generics (nome, tipo, valore).

```vhdl
COMPONENT nome_componente PORT (dichiarazione dei porti)
  GENERIC (dichiarazione dei generics);                  -- dichiarazioni di componenti
FOR ALL | elenco di label : nome_componente
  USE ENTITY nome_libreria.nome_entity(nome_architecture);   -- specificazione della configurazione

COMPONENT n1 PORT (i1: IN BIT;
                   o1: OUT BIT);
END COMPONENT;
FOR ALL : n1 USE ENTITY WORK.inv (single_delay);
```

### Binding · [[3-Descrizione Strutturale.pdf#page=15|p. 15]]–[[3-Descrizione Strutturale.pdf#page=17|17]]

- Un'architecture può usare entità descritte separatamente e disponibili nella libreria corrente (`work`) o in altre librerie (design libraries).
- L'architecture deve dichiarare un **component**: un «prototipo» del blocco da istanziare, un **blocco virtuale**, che prima di essere istanziato va mappato su un blocco specifico per definirne il comportamento ingresso-uscita.
- La component declaration specifica i port (ed eventualmente i generics), ma **non** quale architecture body verrà istanziato.
- Nella parte dichiarativa (prima di `BEGIN`) ci sono la **component declaration** (interfaccia del componente da istanziare) e la **configuration specification** (il binding: quale architecture si usa nelle varie istanze; poco usata).
- Nella statement part (dopo `BEGIN`) ci sono le **istanziazioni** dei componenti (il binding si può fare anche lì).

```vhdl
ARCHITECTURE nome_architettura OF nome_entita IS
  dichiarazioni di componenti
  binding dei component con le architectures
BEGIN
  statement concorrente
  instanziazione dei componenti
END nome_architettura;

ARCHITECTURE nome_architettura OF nome_entita IS
  COMPONENT n1 PORT (i1: IN BIT; o1: OUT BIT); END COMPONENT;
  COMPONENT n2 PORT (i1, i2: IN BIT; o1: OUT BIT); END COMPONENT;
  FOR ALL : n1 USE ENTITY WORK.inv (single_delay);
  FOR ALL : n2 USE ENTITY WORK.nand2 (single_delay);
BEGIN
```

### Architecture body · [[3-Descrizione Strutturale.pdf#page=18|p. 18]]

- Il corpo dell'architecture è composto da **statement concorrenti** (istanziazione di un componente, assegnazione di un segnale, definizione di un process, …).
- Nel corpo i port si usano come segnali, rispettandone il modo: un `IN` si può solo leggere, un `OUT` si può solo scrivere. Un segnale è **scritto** se sta a sinistra di un'assegnazione.

### Istanziazione di un componente · [[3-Descrizione Strutturale.pdf#page=19|p. 19]]–[[3-Descrizione Strutturale.pdf#page=22|22]]

- L'istanziazione è uno **statement concorrente**, sempre «attivo»: quando c'è un evento su un port di ingresso, il componente si attiva e reagisce secondo il suo comportamento I/O, generando eventi sulle uscite.
- Segnali e costanti si assegnano a port e generics **ordinatamente** secondo la definizione (**associazione posizionale**) o con un'**associazione esplicita per nome** (**nominale**).
- Ogni istanza richiede una **label** diversa: la label è il nome del blocco logico e distingue le istanze della stessa entity.
- Con l'associazione nominale l'ordine è ininfluente; con quella posizionale bisogna rispettare l'ordine di dichiarazione dei port.

```vhdl
nome_label: nome_componente
  PORT MAP (segnale_1, segnale_2, ..., segnale_N)
  GENERIC MAP (valore_1, valore_2, ..., valore_M);            -- istanziazione con assegnazione posizionale

nome_label: nome_componente
  PORT MAP (nome_segnale_1 => segnale_1, ..., nome_segnale_N => segnale_N)
  GENERIC MAP (nome_generic_1 := valore_1, ..., nome_generic_M := valore_M);   -- istanziazione con assegnazione nominale
```

> ⚠️ Contraddizione: `GENERIC MAP` va scritto **prima** di `PORT MAP` (come nell'esempio della ROM qui sotto) e l'associazione per nome usa `=>` anche nel `GENERIC MAP`, non `:=`. Lo stesso vale per la component declaration, dove `GENERIC (…)` precede `PORT (…)`.

#### Esempio con generics · [[3-Descrizione Strutturale.pdf#page=21|p. 21]]

```vhdl
COMPONENT rom
  GENERIC (width : positive := 8;
           depth : positive := 4);
  PORT (
    enable  : IN std_logic;
    address : IN std_logic_vector(depth-1 downto 0);
    data    : OUT std_logic_vector(width-1 downto 0) );
END COMPONENT;

rom_0 : rom GENERIC MAP (16, 4) PORT MAP ( );                       -- rom di 16 word di 16 bit
rom_1 : rom PORT MAP ( );                                           -- rom di 16 word di 8 bit
rom_2 : rom GENERIC MAP (depth => 5, width => 32) PORT MAP ( );     -- rom di 32 word di 32 bit
```

- In `rom_0` il valore 16 sovrascrive `width = 8` della dichiarazione del component, che a sua volta aveva sovrascritto il default `width = 32` dell'entity.

#### Altri esempi di istanziazione · [[3-Descrizione Strutturale.pdf#page=22|p. 22]]

```vhdl
COMPONENT n1 PORT (i1: IN BIT; o1: OUT BIT); END COMPONENT;
COMPONENT n2 PORT (i1, i2: IN BIT; o1: OUT BIT); END COMPONENT;
FOR ALL : n1 USE ENTITY WORK.inv(single_delay);
FOR ALL : n2 USE ENTITY WORK.nand2 (single_delay);
BEGIN
  g0 : n1 PORT MAP (a, im1);                          -- associazione posizionale
  g1 : n1 PORT MAP (i1 => b, o1 => im2);              -- nominale nello stesso ordine
  g2 : n2 PORT MAP (o1 => im3, i2 => im2, i1 => a);   -- nominale in ordine diverso
  g3 : n2 PORT MAP (a, gt, im4);                      -- associazione posizionale
```

### Assegnazione di un segnale · [[3-Descrizione Strutturale.pdf#page=23|p. 23]]–[[3-Descrizione Strutturale.pdf#page=25|25]]

- Come l'istanziazione, anche un'assegnazione di segnale è uno statement concorrente, sempre «attivo». Quando c'è un evento su uno dei segnali a destra:
  1. si calcola il valore del segnale a sinistra secondo l'espressione;
  2. si **schedula una transazione** sul segnale di uscita secondo il timing dell'assegnazione.

```vhdl
-- Descrizione Data-Flow di una porta complessa AOI
LIBRARY ieee;
USE ieee.std_logic_1164.ALL;
ENTITY AOI IS PORT (
  i1 : IN std_logic;
  i2 : IN std_logic;
  i3 : IN std_logic;
  O1 : OUT std_logic );
--
ARCHITECTURE dataflow OF AOI IS
BEGIN
  o1 <= NOT(i1 AND i2 OR i3) AFTER 3ns;
END dataflow;
```

> ⚠️ Contraddizione: manca `END AOI;` alla fine dell'entity, e `i1 AND i2 OR i3` va scritto con le parentesi, `(i1 AND i2) OR i3`: in VHDL operatori logici diversi non si mescolano senza parentesi.

- Qual è la differenza fra le due architetture seguenti?

```vhdl
ENTITY porta_complessa IS
  PORT ( a, b, c : IN std_logic;
         z : OUT std_logic);
END porta_complessa ;
--
ARCHITECTURE concurrent OF porta_complessa IS
  SIGNAL w, x, y : std_logic ;
BEGIN
  w <= NOT a AFTER 12 NS;
  x <= a AND b AFTER 12 NS;
  y <= c AND w AFTER 12 NS;
  z <= x OR y AFTER 12 NS;
END concurrent;
---
ARCHITECTURE single_assignment OF porta_complessa IS
BEGIN
  z <= (a AND b) or (c AND (NOT a)) AFTER 36 NS;
END single_assignment;
```

- Le due architetture hanno lo **stesso comportamento funzionale** (la stessa funzione booleana) ma **tempificazioni diverse**: una variazione di `c` produce un'(eventuale) variazione di `z` dopo **24 ns** nella prima architettura e dopo **36 ns** nella seconda.

![[vhdl-3-p25-porta-complessa-forme-d-onda.png]]
*Architettura `concurrent`: `a` scende a 0 ns con `b = c = 1`; `w` sale e `x` scende a 12 ns, `y` sale a 24 ns; `z` scende a 24 ns e torna alto a 36 ns.*

### Costrutti iterativi: generate · [[3-Descrizione Strutturale.pdf#page=26|p. 26]]–[[3-Descrizione Strutturale.pdf#page=27|27]]

- Spesso un blocco logico è composto da un solo blocco più semplice istanziato molte volte (un sommatore carry-ripple, una porta logica che opera su word, …). Il costrutto **generate** istanzia iterativamente un insieme di blocchi, con un `FOR` o con un `IF`:

```vhdl
label : FOR identifier IN range GENERATE
  concurrent_statements;
END GENERATE [label];

label : IF (boolean_expression) GENERATE
  concurrent_statements;
END GENERATE [label];
```

- In un generate si può includere **qualsiasi statement concorrente**. Non si possono usare `ELSE` o `ELSIF` con il generate prima del VHDL 2008.
- Un **nibble comparator** segnala se il numero rappresentato da una stringa `a` di 4 bit (nibble) è maggiore, minore o uguale a quello rappresentato da una stringa `b`. Interfaccia (nel PDF, sotto il riquadro del codice):

```vhdl
LIBRARY ieee;
USE ieee.std_logic_1164.ALL;
ENTITY nibble_comparator IS
  PORT ( a, b : IN std_logic_vector(3 DOWNTO 0);    -- a and b data inputs
         gt, eq, lt : IN std_logic;                 -- previous greater, equal, less than
         a_gt_b,                                    -- a > b
         a_eq_b,                                    -- a = b
         a_lt_b : OUT std_logic);                   -- a < b
END nibble_comparator;
```

- Esempio di `FOR … GENERATE`: 8 porte AND, una per bit.

```vhdl
ARCHITECTURE test OF test IS
  COMPONENT and02 PORT(
    a0 : IN std_logic;
    a1 : IN std_logic;
    y  : OUT std_logic);
  END COMPONENT and02;
BEGIN
  G1 : FOR n IN 7 DOWNTO 0 GENERATE
    and_gate:and02 PORT MAP( a0 => sig1(n), a1 => sig2(n), y => z(n));
  END GENERATE G1;
END test;
```

![[vhdl-3-p27-for-generate-and.png]]
*Le 8 istanze di `and02` generate dal ciclo: il bit n di `sig1` e di `sig2` entra nella n-esima porta, la cui uscita va nel bit n del bus d'uscita (chiamato `z` nel codice e `sig3` nella figura).*

### Testbench · [[3-Descrizione Strutturale.pdf#page=28|p. 28]]–[[3-Descrizione Strutturale.pdf#page=31|31]]

- Per verificare funzionamento e tempificazione di un progetto VHDL si usano i **testbench**. Un testbench è una design unit che:
  - dichiara e istanzia il blocco da testare (**design under test, DUT**);
  - applica una sequenza opportuna di **stimoli**;
  - **verifica** che le uscite siano corrette secondo le specifiche.
- È un'entità **senza ingressi né uscite**, perché nessun altro blocco la istanzia.
- Il testbench più semplice applica la sequenza degli ingressi senza verificarne l'esattezza: le uscite le controlla l'utente.

![[vhdl-3-p28-testbench-nibble-comparator.png]]
*Il testbench `test_bench (input_output)`: generatori di forme d'onda su `a(3:0)` e `b(3:0)`, ingressi di cascata `gt`, `eq`, `lt` fissati, uscite `a_gt_b`, `a_eq_b`, `a_lt_b` osservate.*

```vhdl
LIBRARY ieee;
USE ieee.std_logic_1164.ALL;
--
ENTITY nibble_comparator_tb IS
END nibble_comparator;
--
ARCHITECTURE input_output OF nibble_comparator_test_bench IS
  COMPONENT comp4 PORT (a, b : IN std_logic_vector (3 DOWNTO 0);
    a_gt_b, a_eq_b, a_lt_b : IN std_logic;
    a_gt_b_out, a_eq_b_out, a_lt_b_out : OUT std_logic);
  END COMPONENT;
  FOR a1 : comp4 USE ENTITY WORK.nibble_comparator(iterative);
  SIGNAL a, b : std_logic_vector (3 DOWNTO 0);
  SIGNAL eql, lss, gtr, gnd : std_logic;
  SIGNAL vdd : std_logic := '1';
BEGIN
  -- istanziazione del DUT
  a1: comp4 PORT MAP (a, b, gnd, vdd, gnd, gtr, eql, lss);
  -- applicazione dei segnali su a2
  a2: a <= "0000",                 -- a = b (steady state)
           "1111" AFTER 0500 NS,   -- a > b (worst case)
           "1110" AFTER 1500 NS,   -- a < b (worst case)
           "1110" AFTER 2500 NS,   -- a > b (need bit 1 info)
           "1010" AFTER 3500 NS,   -- a < b (need bit 2 info)
           "0000" AFTER 4000 NS,   -- a < b (steady state, prepare for next)
           "1111" AFTER 4500 NS,   -- a = b (worst case)
           "0000" AFTER 5000 NS,   -- a < b (need bit 3 only, best case)
           "0000" AFTER 5500 NS,   -- a = b (worst case)
           "1111" AFTER 6000 NS;   -- a > b (need bit 3 only, best case)
  -- applicazione dei segnali su a3
  a3 : b <= "0000",                -- a = b (steady state)
            "1110" AFTER 0500 NS,  -- a > b (worst case)
            "1111" AFTER 1500 NS,  -- a < b (worst case)
            "1100" AFTER 2500 NS,  -- a > b (need bit 1 info)
            "1100" AFTER 3500 NS,  -- a < b (need bit 2 info)
            "1111" AFTER 4000 NS,  -- a < b (steady state, prepare for next)
            "1111" AFTER 4500 NS,  -- a = b (worst case)
            "1111" AFTER 5000 NS,  -- a < b (need bit 3 only, best case)
            0000" AFTER 5500 NS,   -- a = b (worst case)
            0000" AFTER 6000 NS;   -- a > b (need bit 3 only, best case)
END input_output;
```

> ⚠️ Contraddizione: i nomi non tornano (`ENTITY nibble_comparator_tb` chiusa da `END nibble_comparator`, architecture di `nibble_comparator_test_bench`); nelle ultime due righe di `b` manca il doppio apice iniziale. `gnd` è uno `std_logic` senza valore iniziale, quindi in simulazione vale `'U'` e non `'0'`: va dichiarato `SIGNAL gnd : std_logic := '0';`.

| TIME (ns) | a(3:0) | b(3:0) | gtr | eql | lss |
|---|---|---|---|---|---|
| 0 | "0000" | "0000" | '0' | '0' | '0' |
| 5 | … | … | … | '1' | … |
| 500 | "1111" | "1110" | … | … | … |
| 544 | … | … | '1' | … | … |
| 548 | … | … | … | '0' | … |
| 1500 | "1110" | "1111" | … | … | … |
| 1544 | … | … | '0' | … | … |
| 1548 | … | … | … | … | '1' |
| 2500 | … | "1100" | … | … | … |
| 2533 | … | … | … | … | '0' |
| 2537 | … | … | '1' | … | … |
| 3500 | "1010" | … | … | … | … |
| 3522 | … | … | '0' | … | … |
| 3526 | … | … | … | … | '1' |
| 4000 | "0000" | "1111" | … | … | … |
| 4500 | "1111" | … | … | … | … |
| 4544 | … | … | … | '1' | … |
| 4548 | … | … | … | … | '0' |
| 5000 | "0000" | … | … | … | … |
| 5011 | … | … | … | '0' | … |
| 5015 | … | … | … | … | '1' |
| 5500 | … | "0000" | … | … | … |
| 5544 | … | … | … | … | '0' |
| 5548 | … | … | … | '1' | … |
| 6000 | "1111" | … | … | … | … |

- Nella tabella i puntini indicano che un segnale ha lo stesso valore dell'istante precedente.
- Dall'istante 0 fino a 5 ns non c'è attività e tutti gli ingressi sono bassi; da lì in poi, a intervalli regolari, si applicano nuovi test pattern.
- Agli istanti 500 e 1500 ns ci sono i **worst case** (propagazione attraverso tutti gli stadi): 48 ns.
- Agli istanti 5000 e 6000 ns ci sono i **best case** (decide l'ultimo stadio): 15 ns.
- Si testano le varie condizioni scambiando l'ingresso `a` con `b`, per sollecitare tutto il modulo.

> ⚠️ Contraddizione: il testo della slide indica gli istanti come «5 ns, 15 ns, 50 ns, 60 ns» e i pattern «ogni 10 ns», mentre tabella e codice usano 500, 1500, 5000, 6000 ns con pattern ogni 500–1000 ns; qui si seguono la tabella e il codice.

*Approfondimenti nel wiki: [[descrizione-strutturale]], [[entity-architecture]], [[port-vhdl]], [[generics-vhdl]], [[component-binding]], [[istanziazione-componenti]], [[generate-vhdl]], [[testbench]], [[assegnazione-concorrente]], [[porta-aoi]], [[rom]], [[nibble-comparator]]*

## Lezione 4 — VHDL: tecniche di simulazione e ritardi

*Fonte: 4-Tecniche di simulazione e ritardi.pdf, 16 pagine (slide «Tecniche di simulazione»).*

### Tecniche di simulazione dell'hardware · [[4-Tecniche di simulazione e ritardi.pdf#page=1|p. 1]]

- La simulazione dell'hardware è **imprescindibile** nel ciclo di sviluppo dei sistemi digitali; per circuiti complessi deve essere **efficiente**.
- **Simulazione a tempo quantizzato**: il tempo procede per incrementi di ampiezza **prefissata** (passo di quantizzazione); è incapace di adattarsi alla dinamica del sistema.
- **Simulazione ad eventi**: il tempo procede per incrementi di ampiezza **variabile** (si calcola la propagazione solo quando un nodo varia); permette di seguire la dinamica del sistema.
- Ottimizzazioni: determinazione dello **scope** di una variazione (per entrambe le tecniche); passo di quantizzazione variabile per le tecniche a tempo quantizzato (ad es. Spice).

### Simulazione a tempo quantizzato · [[4-Tecniche di simulazione e ritardi.pdf#page=2|p. 2]]–[[4-Tecniche di simulazione e ritardi.pdf#page=4|4]]

Esempio nel caso **0-delay** (si considera solo il comportamento, non la tempificazione del circuito):

![[vhdl-4-p2-circuito-netlist.png]]
*Il circuito dell'esempio: buffer d'ingresso 1 (a) e 2 (b), invertitori 3 e 4, AND 5 e 6, OR 7 con uscita z.*

| Gate | Function | Input1 | Input2 | Output Value |
|---|---|---|---|---|
| 1 | Buffer | A | - | 0 |
| 2 | Buffer | B | - | 0 |
| 3 | Not | 2 | - | 1 |
| 4 | Not | 1 | - | 1 |
| 5 | And | 3 | 1 | 0 |
| 6 | And | 4 | 2 | 0 |
| 7 | Or | 5 | 6 | 0 |

- Lo **stato del circuito** è la tensione a ogni nodo.
- Il **circuito** è una **netlist in forma tabulare**: gli ingressi delle gate sono gli identificativi delle porte che le pilotano; lo stato è un'altra colonna (output value); l'ordine delle righe è un modo di ispezionare il grafo del circuito che rispetta la dipendenza funzionale delle porte.
- Il simulatore si attiva a intervalli fissi $T_{SAMPLE}$ e aggiorna lo stato (i valori della tabella): campiona gli ingressi e calcola il potenziale di ogni nodo secondo le gate e le loro interconnessioni, ispezionando la tabella.

![[vhdl-4-p3-ingressi-campionati.png]]
*Gli ingressi dell'esempio: `a` sale a t = 2 e scende a t = 6, `b` sale a t = 5.*

| Gate | Function | Input1 | Input2 | T = 0 | T = 2 | T = 5 |
|---|---|---|---|---|---|---|
| 1 | Buffer | A | - | 0 | 1 | 1 |
| 2 | Buffer | B | - | 0 | 0 | 1 |
| 3 | Not | 2 | - | 1 | 1 | 0 |
| 4 | Not | 1 | - | 1 | 0 | 0 |
| 5 | And | 3 | 1 | 0 | 1 | 0 |
| 6 | And | 4 | 2 | 0 | 0 | 0 |
| 7 | Or | 5 | 6 | 0 | 1 | 0 |

- **Principio**: il tempo procede per incrementi di ampiezza prefissata.
- **Vantaggi**: (abbastanza) semplice da implementare senza ritardi (simulazione puramente funzionale); può simulare anche variazioni continue (discretizzate) dei potenziali (ad es. Spice).
- **Svantaggi**: incapace di adattarsi alla dinamica del sistema; difficile gestire i tempi di propagazione delle porte; il passo dovrebbe essere minore delle costanti di tempo del circuito, quindi cresce l'onere computazionale.
- **Ottimizzazioni**: scope della variazione del potenziale di un nodo; passo variabile, che si adatta all'evoluzione del circuito.

### Simulazione ad eventi · [[4-Tecniche di simulazione e ritardi.pdf#page=5|p. 5]]–[[4-Tecniche di simulazione e ritardi.pdf#page=7|7]]

- **Principio**: il circuito si valuta solo quando si verifica un **evento**, cioè un cambiamento del potenziale di un nodo; senza eventi la rete non evolve ed è stabile.
- **Vantaggi**: simulazione veloce dei circuiti digitali; i simulatori VHDL sono **ad eventi** (event driven).
- **Svantaggi**: più difficile da implementare.
- Esempio: tutte le porte hanno lo stesso ritardo (12 ns); le variazioni di un nodo si propagano lungo il circuito. La commutazione di `a` 1→0 a 0 ns provoca, tramite la NOT `g1`, una commutazione di `w` 0→1 a 12 ns, che provoca una commutazione 0→1 a 24 ns su `y`, …

![[vhdl-4-p6-simulazione-ad-eventi.png]]
*In alto il circuito (g1 NOT, g2 e g3 AND, g4 OR), al centro le forme d'onda ai nodi con le frecce di causa-effetto, in basso gli intervalli in cui ciascuna porta «reagisce».*

- La rappresentazione del circuito per la simulazione ad eventi si basa su una **linked list**.

![[vhdl-4-p7-linked-list.png]]
*Ogni gate è un elemento della lista con i campi In1, In2 (puntatori alle gate che la pilotano), Fnc (funzione: Inp, NOT, AND, OR) e Out (valore d'uscita).*

### Delta cycle · [[4-Tecniche di simulazione e ritardi.pdf#page=8|p. 8]]–[[4-Tecniche di simulazione e ritardi.pdf#page=10|10]]

- Le due forme equivalenti hanno ritardo zero.

```vhdl
w <= NOT a;
-- oppure
w <= NOT a AFTER 0 ns;
```

- La transazione è schedulata per lo stesso istante dell'assegnazione, ma il simulatore la esegue nel **ciclo di simulazione successivo**, il **delta cycle** successivo.
- Il tempo di simulazione ha la forma $x_1 T + x_2 \delta$, dove $T$ è un tempo (ns, ms, s) e $\delta$ (delta) è un ciclo di simulazione che **non corrisponde a tempo reale**: una transazione con tempo zero scade un delta dopo essere stata posta sul segnale.
- Il delta serve solo per lo scheduling: un miliardo di delta non fanno un femtosecondo.

**Esempio di assegnazioni senza ritardo:**

```vhdl
ARCHITECTURE concurrent OF es_delta IS
  SIGNAL a, b, c : BIT := '0';
BEGIN
  a <= '1';
  b <= NOT a;
  c <= NOT b;
END concurrent;
```

- Inizializzazione: tutti i segnali a 0.
- All'inizio il circuito si valuta e si schedulano `a: 0→1`, `b: 0→1`, `c: 0→1` al tempo $0\,\text{ns} + 1\delta$.
- Si rivaluta e si schedulano `b: 1→0`, `c: 1→0` a $0\,\text{ns} + 2\delta$.
- Si rivaluta e si schedula `c: 0→1` a $0\,\text{ns} + 3\delta$.
- La simulazione termina perché non ci sono più eventi; il tempo resta fermo a 0 ns.

| ps | delta | a | b | c |
|---|---|---|---|---|
| 0 | +0 | 0 | 0 | 0 |
| 0 | +1 | 1 | 1 | 1 |
| 0 | +2 | 1 | 0 | 0 |
| 0 | +3 | 1 | 0 | 1 |

![[vhdl-4-p9-delta-cycles.png]]
*Le transazioni nei delta 1δ, 2δ, 3δ, tutte al tempo 0 ns.*

**Un «paradosso»:**

```vhdl
ARCHITECTURE concurrent OF timing_demo IS
  SIGNAL x, y : BIT := '0';
BEGIN
  x <= y;
  y <= NOT x;
END concurrent;
```

- `x` e `y` **oscillano indefinitamente** (si generano continuamente eventi) senza che il tempo reale della simulazione avanzi.

### Il modello di tempificazione VHDL · [[4-Tecniche di simulazione e ritardi.pdf#page=11|p. 11]]–[[4-Tecniche di simulazione e ritardi.pdf#page=14|14]]

- Il VHDL rappresenta oggetti (moduli, assegnazioni di segnali, process, …) che evolvono **contemporaneamente** (concorrentemente): l'ordine con cui si scrivono assegnazioni e istanziazioni è del tutto indifferente.

```vhdl
ENTITY example IS
  PORT (a, b, c : IN BIT ; z : OUT BIT);
END example;
--
ARCHITECTURE concurrent OF example IS
  SIGNAL w, x, y : BIT;
BEGIN
  w <= NOT a AFTER 12 NS;
  x <= a AND b AFTER 12 NS;
  y <= c AND w AFTER 12 NS;
  z <= x OR y AFTER 12 NS;
END concurrent;
```

- Un'assegnazione aggiunge una **transazione** sul segnale target (ad es. `x <= a AND b AFTER 12 NS;`, `w <= NOT a;`).
- Una transazione è una coppia **(value, time)**: `value` è il valore che verrà assegnato, calcolato nell'istante in cui si genera la transazione; `time` dice dopo quanto tempo il valore sarà assegnato.
- Un'assegnazione non sempre cambia il valore del segnale: si parla di **evento** quando lo cambia, altrimenti di semplice **transazione**.
- Esempio: se `a` passa da 1 a 0 a 0 s, `w <= NOT a AFTER 12 NS;` genera la transazione **(1, 12 ns)**; 12 ns dopo l'istante 0 su `w` avviene l'evento 0→1.
- Con la descrizione data-flow di sopra e una commutazione di `a` 1→0 a 0 (con `b` sempre alto), la tempificazione dei segnali è:

![[vhdl-4-p14-forme-d-onda.png]]
*`w` e `x` commutano a 12 ns, `y` e `z` a 24 ns, `z` di nuovo a 36 ns.*

### Ritardi inertial e transport · [[4-Tecniche di simulazione e ritardi.pdf#page=15|p. 15]]–[[4-Tecniche di simulazione e ritardi.pdf#page=16|16]]

- Per i parametri parassiti, le interconnessioni dei circuiti reali si possono schematizzare come **reti RC**, che filtrano gli impulsi troppo brevi rispetto alla costante di tempo RC.

![[vhdl-4-p15-rete-rc.png]]
*Una rete RC: modello di un'interconnessione.*

- In VHDL questo si modella con i ritardi **inerziali** (inertial delays): ritardano ma **non propagano tutti gli impulsi** (0→1→0, 1→0→1), solo quelli che durano più di una soglia. Definiscono sia il **ritardo di propagazione** sia la **minima durata** di un segnale sotto la quale il segnale non si propaga.
- I ritardi **transport** propagano **sempre** le transazioni, indipendentemente dalla distanza temporale fra due transazioni successive.
- Tipicamente i ritardi inertial sono poco usati in VHDL; un ritardo senza la parola chiave `INERTIAL` è di tipo `TRANSPORT`.

> ⚠️ Contraddizione: per lo standard VHDL (IEEE 1076) vale il contrario: un'assegnazione con `AFTER` e senza parola chiave usa il ritardo **inerziale**; `TRANSPORT` va scritto esplicitamente. `x <= a AFTER 5 NS;` equivale quindi a `x <= INERTIAL a AFTER 5 NS;`.

```vhdl
ARCHITECTURE delay OF example IS
  SIGNAL target1, target2, waveform : BIT;
BEGIN
  waveform <=                                  -- forma d onda in figura
  target1 <= INERTIAL waveform AFTER 5 NS;     -- inertial delay
  target2 <= TRANSPORT waveform AFTER 5 NS;    -- transport delay
END delay;
```

![[vhdl-4-p16-inertial-transport.png]]
*`waveform` ha impulsi più lunghi (>5) e più corti (<5) di 5 ns. `target2` (transport) li riproduce tutti con 5 ns di ritardo; `target1` (inertial) scarta quelli più corti di 5 ns. La riga «Difference» evidenzia gli intervalli in cui i due segnali differiscono.*

*Approfondimenti nel wiki: [[simulazione-tempo-quantizzato]], [[simulazione-ad-eventi]], [[delta-cycle]], [[modello-tempificazione-vhdl]], [[ritardi-inertial-transport]], [[assegnazione-concorrente]]*

## Lezione 5 — VHDL: descrizione comportamentale

*Fonte: 5-Descrizione Comportamentale.pdf, 27 pagine (slide «VHDL Comportamentale», v1.1).*

### Roadmap · [[5-Descrizione Comportamentale.pdf#page=1|p. 1]]

Come si descrive un sistema digitale in VHDL con descrizioni di tipo **comportamentale** (behavioral): process, wait statements e sensitivity list, variabili, assegnazione sequenziale, istruzioni sequenziali, assert.

### Process · [[5-Descrizione Comportamentale.pdf#page=2|p. 2]]–[[5-Descrizione Comportamentale.pdf#page=4|4]]

- Il **process** è l'istruzione fondamentale delle descrizioni comportamentali. Rappresenta una porzione del progetto descritta dal punto di vista **algoritmico**: conta il comportamento (cosa fa), non l'implementazione (come lo fa).
- Un process:
  - è uno **statement concorrente** (come un'assegnazione o un'istanziazione) che si usa nell'architecture body e reagisce «contemporaneamente» agli altri statement concorrenti;
  - contiene **solo istruzioni sequenziali** (assegnazioni sequenziali, if-then-else, case, …);
  - è un insieme di statement sequenziali che, considerato come un unico statement, è concorrente con gli altri.

```vhdl
label: PROCESS (segnale_1, ..., segnale_n);
  dichiarazioni di tipi;
  dichiarazioni di costanti;
  dichiarazioni di variabili;
  dichiarazioni di procedure e functions;
BEGIN
  istruzione sequenziale_1;
  ...
  istruzione sequenziale_N;
END PROCESS label;
```

- La **label** (opzionale) identifica il process durante la simulazione.
- Tre parti: (1) una **sensitivity list** (opzionale) con gli eventi trigger; (2) una **parte dichiarativa** (tipi, sottotipi, costanti, variabili, procedure e function, a visibilità locale); (3) un **process body**, il comportamento, cioè le istruzioni eseguite in sequenza fra `BEGIN` ed `END PROCESS`.
- Nel process body l'ordine di esecuzione è quello in cui le istruzioni compaiono. Sono leciti **solo statement sequenziali**: l'assegnazione di segnale `<=` è lecita (dentro un process è considerata sequenziale); le assegnazioni selezionate e condizionate si possono usare in un process solo con il VHDL 2008.

> ⚠️ Contraddizione: nello schema della slide la sensitivity list è seguita da `;`: si scrive `label: PROCESS (segnale_1, …, segnale_n)` senza punto e virgola.

### Timing: inizializzazione ed esecuzione · [[5-Descrizione Comportamentale.pdf#page=5|p. 5]]–[[5-Descrizione Comportamentale.pdf#page=6|6]]

- **Inizializzazione** (al tempo $0 + 0\delta$): ai segnali si assegnano i valori iniziali (espliciti o di default del tipo); si eseguono **tutti** i process finché tutti non si sospendono; si eseguono anche le assegnazioni concorrenti `<=` (equivalenti a process), il cui risultato si avrà nei delta successivi.
- Dopo l'inizializzazione la simulazione è **pilotata dagli eventi**.
- Ogni esecuzione successiva di un process è innescata da eventi indicati esplicitamente. Un process esegue tutte le istruzioni sequenziali e poi **riparte dall'inizio**, come in un loop infinito.
- Due template di process, **alternativi** (non si possono usare insieme una sensitivity list e un `WAIT` nello stesso process):
  - **con sensitivity list**: (ri)attivato da un evento su un segnale della lista, sospeso quando arriva alla fine;
  - **con istruzioni WAIT**: eseguito al tempo 0, si sospende quando incontra un `WAIT` e riprende quando la condizione del `WAIT` (se prevista) è verificata.

```vhdl
PROCESS (segnale_1, ..., segnale_n)        PROCESS
  dichiarazioni                              dichiarazioni
BEGIN                                      BEGIN
  process body                               ...
END PROCESS;                                 WAIT ...;
                                             ...
                                           END PROCESS;
```

### Wait statements · [[5-Descrizione Comportamentale.pdf#page=7|p. 7]]–[[5-Descrizione Comportamentale.pdf#page=8|8]]

- Il loop infinito di un process con `WAIT` può essere **sospeso** (suspended) da un'istruzione `WAIT` e **riavviato** (resumed) quando si verifica una condizione opportuna.
- `WAIT` è un'istruzione sequenziale: compare solo nel process body. Forme:

```vhdl
WAIT FOR waiting_time;
WAIT ON waiting_sensitivity_list;
WAIT UNTIL waiting_condition;
WAIT;
```

```vhdl
WAIT FOR 4ns;                          -- sospende il processo per 4ns
WAIT ON s1, s2, clk;                   -- aspetta un evento su uno dei segnali s1, s2, clk
WAIT UNTIL (clk'EVENT and clk= '1');   -- aspetta il fronte 0->1 del segnale clk
WAIT;                                  -- "forever"
```

Nella slide gli apici di `clk'EVENT` e `'1'` non sono visibili; qui sono ripristinati.

### Sensitivity list · [[5-Descrizione Comportamentale.pdf#page=9|p. 9]]

- Una dichiarazione di process può contenere una **sensitivity list**: gli identificativi dei segnali a cui il process «reagisce».
  - Un evento su questi segnali attiva il process sospeso, che si esegue fino alla fine e si sospende fino al prossimo evento su un segnale della lista.
  - I process con sensitivity list sono comunque eseguiti **una volta in fase di inizializzazione**.
- Una sensitivity list equivale a un'istruzione `WAIT ON sensitivity list;` **alla fine** del process:

```vhdl
PROCESS (segnale_1, ..., segnale_n)        PROCESS
  dichiarazioni                              dichiarazioni
BEGIN                                      BEGIN
  process body                               process body
END PROCESS;                                 WAIT ON (segnale_1, ..., segnale_n);
                                           END PROCESS;
```

### Interazione con l'esterno · [[5-Descrizione Comportamentale.pdf#page=10|p. 10]]

- **Visibilità**: un process vede tutti gli oggetti definiti nella sua architettura (tipi, sottotipi, costanti, segnali, procedure, functions, …): il suo scope è quello dell'architettura che lo contiene. Le dichiarazioni interne al process sono locali.
- **Comunicazione**: un process comunica con l'esterno (e con altri process) **solo tramite i segnali** che vede, assegna e legge. Non si possono condividere variabili fra process; non si possono dichiarare segnali dentro un process.

### Variabili · [[5-Descrizione Comportamentale.pdf#page=11|p. 11]]–[[5-Descrizione Comportamentale.pdf#page=12|12]]

- Le variabili rappresentano lo **stato** del sottosistema descritto dal process o **risultati intermedi** dell'elaborazione.
- Ogni variabile ha una dichiarazione (tipo, valore di inizializzazione):

```vhdl
VARIABLE nome_variabile : tipo;
```
- Si assegna con `:=` (analogo a `<=` per i segnali).
- Segnale e variabile sono oggetti completamente diversi per la **tempificazione**:
  - un'assegnazione di segnale `<=` comporta la **schedulazione** di un evento (al più un delta dopo) e non è mai immediata;
  - un'assegnazione di variabile `:=` non schedula nessun evento ed è **immediata**.

```vhdl
process(A)
begin
  s_temp <= A + 1;
  Y_sig <= s_temp + 1;
end process;
```

```vhdl
process(A)
  variable v_temp : integer;
begin
  v_temp := A + 1;
  Y_var <= v_temp + 1;
end process;
```

- Nel primo processo: `Y_sig <= s_temp + 1` usa il **vecchio** valore di `s_temp`; poiché il process ha solo `A` nella sensitivity list, si sospende e `Y_sig` non assume mai il valore desiderato.
- Nel secondo processo: `Y_var <= v_temp + 1` usa il **nuovo** valore di `v_temp`, aggiornato immediatamente.

### Schedulazione degli eventi con segnali e variabili · [[5-Descrizione Comportamentale.pdf#page=13|p. 13]]–[[5-Descrizione Comportamentale.pdf#page=14|14]]

```vhdl
SIGNAL tmp: std_logic;
PROCESS (x)
BEGIN
  tmp <= x;
  y <= NOT tmp;
END PROCESS;
```

Con `x = 1`, `tmp = 1`, `y = 0` e un evento `x: 1→0` all'istante T:
- all'istante T il process si attiva e si schedula `tmp: 1→0` a $T + \delta$;
- nello stesso istante T si incontra `y <= NOT tmp`, ma `tmp` non è ancora aggiornato: si schedula `y: 0→0` a $T + \delta$ (nessuna variazione su `y`);
- il process arriva a `END PROCESS` e si sospende, e le assegnazioni vengono eseguite. In pratica il process si esegue nell'istante T.

```vhdl
SIGNAL in : std_logic;
PROCESS (in)
  VARIABLE tmp, out : std_logic;
BEGIN
  tmp := in;
  out := NOT tmp;
END PROCESS;
```

Per lo stesso evento `in: 1→0` a T:
- il process si attiva a T; `tmp := in` è eseguita istantaneamente, quindi `tmp` vale 0 all'istante T;
- `out := NOT tmp` trova `tmp` già a 0, quindi `out` vale 1 all'istante T.

> ⚠️ Contraddizione: `in` e `out` sono parole riservate del VHDL e non possono essere nomi di segnali o variabili; nel codice vanno rinominate (ad es. `ingr`, `uscita`).

### Assegnazione di un segnale · [[5-Descrizione Comportamentale.pdf#page=15|p. 15]]

I due frammenti sono equivalenti: l'assegnazione è **concorrente** a sinistra e **sequenziale** nel process a destra.

```vhdl
ARCHITECTURE ...                 ARCHITECTURE ...
BEGIN                            BEGIN
  a <= b;                          PROCESS (b)
  c <= d;                          BEGIN
END                                  a <= b;
                                   END PROCESS;
                                   c <= d;
                                 END
```

- A sinistra: un evento su `b` comporta un'assegnazione e un evento su `a`.
- A destra: `b` è la sensitivity list del process; il process si esegue una volta per ogni evento su `b` e poi si sospende fino al prossimo evento su `b`.

### Assegnazione sequenziale · [[5-Descrizione Comportamentale.pdf#page=16|p. 16]]

- Un'assegnazione di segnale dentro un process (**assegnazione sequenziale**) **ha effetto quando il process si sospende**.
- Se nello stesso process ci sono più assegnazioni allo stesso segnale, **solo l'ultima è valida**:

```vhdl
SIGNAL A, B, Y : integer;
PROCESS (A, B)
BEGIN
  Y <= A * B;
  Y <= B;
END PROCESS;
```

- Se un process assegna un segnale che compare nella sua sensitivity list, un evento su quel segnale può **riattivare** il process:

```vhdl
SIGNAL A, B, C, X, Y, Z : integer;
PROCESS (A, B, C)
BEGIN
  X <= A + 1;
  Y <= A * B;
  Z <= C + X;
  B <= Z * C;
END PROCESS;
```

### Tempificazione di un'assegnazione sequenziale · [[5-Descrizione Comportamentale.pdf#page=17|p. 17]]–[[5-Descrizione Comportamentale.pdf#page=19|19]]

```vhdl
ARCHITECTURE sequentiality_demo OF process_example IS
BEGIN
  PROCESS (a,b)
  BEGIN
    x <= a;
    y <= b;
  END PROCESS;
END process_example ;
```

- Eseguendo il process all'istante T: prima si schedula su `x` l'assegnazione di `a` (a $T + \delta$), poi su `y` quella di `b` (a $T + \delta$). Le assegnazioni sono incontrate nello stesso istante T e schedulate entrambe a $T + \delta$, ma in sequenza; `x` e `y` ricevono i valori **nello stesso istante** $T + \delta$.

```vhdl
ARCHITECTURE sequentiality_demo OF process_example IS
BEGIN
  PROCESS
  BEGIN
    x <= a AFTER 10 NS;
    y <= b AFTER 6 NS;
  END PROCESS;
END process_example ;
```

- Anche qui gli eventi su `x` e `y` sono schedulati contemporaneamente, ma i segnali commutano in istanti diversi: `y` riceve `b` **4 ns prima** che `x` riceva `a`.

> ⚠️ Contraddizione: questo process non ha né sensitivity list né `WAIT`, quindi in simulazione si ripete all'infinito al tempo 0 senza mai sospendersi; serve almeno un `WAIT` (ad es. `WAIT ON a, b;` in fondo). Le architecture terminano con `END process_example` invece di `END sequentiality_demo`.

- La tempificazione delle assegnazioni di segnale nei process va tenuta bene a mente: il significato può essere diverso da quello che si intuirebbe con la semantica di un linguaggio come il C.

```vhdl
ARCHITECTURE sequentiality_demo OF process_example IS
  SIGNAL x_sig : BIT := '0';
BEGIN
  PROCESS
  BEGIN
    x_sig <= '1';
    IF x_sig = '1' THEN
      istruzione_1
    ELSE
      istruzione_2
    END IF;
  END PROCESS;
END process_example ;
```

- L'evento '1' su `x_sig` dovuto a `x_sig <= '1'` è schedulato un $\delta$ **dopo** la valutazione della condizione dell'`IF`: se all'attivazione del process `x_sig = 0`, si prende il ramo 2. L'`IF` non risente dell'assegnazione precedente.
- Con una **variabile** al posto del segnale il comportamento sarebbe analogo al C (si eseguirebbe l'istruzione_1).

### Istruzioni sequenziali · [[5-Descrizione Comportamentale.pdf#page=20|p. 20]]

Nel process si usa un insieme completo di istruzioni sequenziali, come in un linguaggio di programmazione: `IF … THEN`, `CASE … WHEN`, `FOR … LOOP`, `WHILE … LOOP`.

#### If … Then · [[5-Descrizione Comportamentale.pdf#page=21|p. 21]]

- Controlla il flusso di esecuzione nel process body: le condizioni sono espressioni booleane che, se vere, abilitano il ramo relativo (statement sequenziali). Può contenere `ELSIF`, eseguiti quando le condizioni precedenti non sono verificate, e un `ELSE` per i casi esclusi da tutti i rami.

```vhdl
IF condition_1 THEN               IF condition_1 THEN           IF condition THEN
  sequenza_di_istruzioni_1;         sequenza_di_istruzioni_1;     sequenza_di_istruzioni_1;
ELSIF condition_2 THEN            ELSIF condition_2 THEN        END IF;
  sequenza_di_istruzioni_2;         sequenza_di_istruzioni_2;
ELSIF condition_N THEN            END IF;
  sequenza_di_istruzioni_N;
ELSE
  sequenza_di_istruzioni_N+1;
END IF;
```

- Utile quando i casi **non sono tutti mutuamente esclusivi** e si vuole stabilire una **priorità** nei confronti.

#### Case … When · [[5-Descrizione Comportamentale.pdf#page=22|p. 22]]–[[5-Descrizione Comportamentale.pdf#page=23|23]]

- Quando i casi sono **mutuamente esclusivi** è utile il `CASE … WHEN`; se i casi elencati non esauriscono tutti i possibili casi si usa `OTHERS`.

```vhdl
CASE segnale/variabile_di_selezione IS       CASE segnale/variabile_di_selezione IS
  WHEN caso_1 =>                               WHEN caso_1 =>
    sequenza_di_istruzioni_1;                    sequenza_di_istruzioni_1;
  WHEN caso_2 =>                               WHEN caso_N =>
    sequenza_di_istruzioni_2;                    sequenza_di_istruzioni_N;
  WHEN caso_N =>                               WHEN OTHERS =>
    sequenza_di_istruzioni_N;                    sequenza_di_istruzioni_N+1;
END CASE;                                    END CASE;
```

- Con un `CASE … WHEN` si implementa una qualunque **tabella di verità**. Implementazione comportamentale di una XOR a 3 ingressi:

```vhdl
ENTITY XOR_3 IS PORT (
  x : IN std_logic_vector(2 DOWNTO 0);
  y : OUT std_logic);
END XOR_3 ;
--
ARCHITECTURE behavioral OF XOR_3 IS
BEGIN
PROCESS (x)
  BEGIN
  CASE x IS
    WHEN  000  => y <=  0 ;
    WHEN  001  => y <=  1 ;
    WHEN  010  => y <=  1 ;
    WHEN  011  => y <=  0 ;
    WHEN  100  => y <=  1 ;
    WHEN  101  => y <=  0 ;
    WHEN  110  => y <=  0 ;
    WHEN  111  => y <=  1 ;
    WHEN OTHERS => y <=  X ;
  END IF;
END PROCESS;
END behavioral;
```

> ⚠️ Contraddizione: nella slide mancano i delimitatori dei letterali (`"000"`, …, `'0'`, `'1'`, `'X'`) e il `CASE` va chiuso con `END CASE;`, non `END IF;`.

#### For … Loop · [[5-Descrizione Comportamentale.pdf#page=24|p. 24]]–[[5-Descrizione Comportamentale.pdf#page=25|25]]

```vhdl
FOR identifier IN range LOOP
  sequenza_di_istruzioni;
END LOOP;
```

- Esegue la sequenza di istruzioni (loop body) un **numero assegnato di volte**.
- `identifier` dichiara un oggetto che assume valori consecutivi nel range: dentro il loop è trattato come una **costante** (si legge ma non si assegna) e **non esiste fuori** dal `FOR … LOOP`.
- XOR generica a N bit descritta in modo comportamentale:

```vhdl
ENTITY XOR_N IS
  GENERIC (N : INTEGER);
  PORT (
    x : IN std_logic_vector(N-1 DOWNTO 0);
    y : OUT std_logic);
END XOR_N ;
--
ARCHITECTURE behavioral OF Function_3 IS
BEGIN
  PROCESS (x)
    VARIABLE cnt : INTEGER;
  BEGIN
    cnt := 0;
    FOR i IN 0 to N-1 LOOP
      IF (x(i) = 1) THEN
        cnt := cnt + 1;
      END IF;
    END LOOP;
    CASE (cnt MOD 2) IS
      WHEN 0 => y <= 0 ;
      WHEN 1 => y <= 1 ;
    END CASE;
  END PROCESS;
END behavioral;
```

> ⚠️ Contraddizione: l'architecture è dichiarata `OF Function_3` ma l'entity si chiama `XOR_N`; mancano gli apici (`x(i) = '1'`, `'0'`, `'1'`); il `CASE (cnt MOD 2)` su un `INTEGER` deve coprire tutti i valori interi, quindi serve `WHEN OTHERS` al posto di `WHEN 1`.

#### While … Loop · [[5-Descrizione Comportamentale.pdf#page=26|p. 26]]

```vhdl
WHILE condition LOOP
  sequenza_di_istruzioni;
END LOOP;
```

- Esegue un insieme di istruzioni **finché** non si verifica una data condizione.
- Sia per `FOR … LOOP` sia per `WHILE … LOOP` sono disponibili `EXIT` (esce dal loop: si salta all'istruzione dopo `END LOOP`) e `NEXT` (forza l'inizio di una nuova iterazione).

### Assert · [[5-Descrizione Comportamentale.pdf#page=27|p. 27]]

- Le istruzioni `ASSERT` si usano sia come statement **sequenziali** sia **concorrenti**.

```vhdl
ASSERT condition REPORT messagge SEVERITY severity_level;
```

- Il messaggio viene riportato dal simulatore quando si verifica `NOT(condition)`.
- `severity_level` può essere `NOTE`, `WARNING`, `ERROR`, `FAILURE` e può fermare o meno la simulazione.

*Approfondimenti nel wiki: [[descrizione-comportamentale]], [[process-vhdl]], [[wait-e-sensitivity-list]], [[variabili-e-segnali]], [[assegnazione-sequenziale]], [[istruzioni-sequenziali]], [[assert-vhdl]], [[porta-xor]]*


## Lezione 6 — Introduzione al progetto digitale

*Fonte: 1-Introduzione al corso ASDi.pdf, 10 pagine.*

### Metodologia e tecnologia · [[1-Introduzione al corso ASDi.pdf#page=1|p. 1]]–[[1-Introduzione al corso ASDi.pdf#page=3|3]]

- Obiettivo metodologico: partire da singoli circuiti combinatori e sequenziali, comporli in macchine, poi arrivare alla microarchitettura di un processore.
- Obiettivo tecnologico: descrivere il circuito in HDL, simularlo e sintetizzarlo con un ambiente professionale; realizzarlo su un dispositivo programmabile.
- Il mapping usa i blocchi fisici della tecnologia target: conoscerli guida una scelta logica, la convenienza di ottimizzazioni e la valutazione di area e tempo di risposta.

### Tecnologie ASIC e FPGA · [[1-Introduzione al corso ASDi.pdf#page=4|p. 4]]

| ASIC | FPGA |
|---|---|
| Funzione specifica fissata in fabbrica, produzione di grandi volumi | Blocchi riconfigurabili e interconnessioni programmabili dall'utilizzatore, prototipazione e volumi ridotti |

- Entrambi si progettano attraverso HDL (tipicamente Verilog e VHDL). La slide osserva che Verilog/SystemVerilog è più usato per ASIC, VHDL più diffuso negli FPGA e in Europa.
- La decisione progettuale è legata all'uso: una rete di porte ottima in ASIC non è necessariamente ottima nel mapping per FPGA.

![[asdi-l6-1-introduzione-p4-fig1.png]]

### Livelli di astrazione HDL · [[1-Introduzione al corso ASDi.pdf#page=5|p. 5]]–[[1-Introduzione al corso ASDi.pdf#page=7|7]]

- Un HDL descrive un circuito che esegue un'elaborazione, non una successione di istruzioni di una CPU.
- **Dataflow:** equazioni logiche e assegnazioni di segnale concorrenti. **Structural:** componenti e connessioni. **Behavioral:** descrizione ad alto livello della funzione, non necessariamente sintetizzabile (testbench, placeholder).
- **Register Transfer Level (RTL):** flusso dei segnali tra registri e blocchi combinatori: RAM, ROM, FF, mux/demux, sommatori e moltiplicatori. Al livello più basso compaiono porte elementari e transistor.
- Richiamo al linguaggio e ai tre stili: lezioni 1–5.

Per leggere uno schema RTL, individua prima i registri che mantengono lo stato. Segui poi i loro segnali di uscita attraverso i blocchi combinatori fino agli ingressi dei registri di destinazione. La descrizione strutturale esplicita queste connessioni, quella dataflow può esprimere le singole funzioni, un processo può descrivere l'aggiornamento al fronte.

### Programma e modalità d'esame · [[1-Introduzione al corso ASDi.pdf#page=8|p. 8]]–[[1-Introduzione al corso ASDi.pdf#page=10|10]]

- Macchine notevoli, composizione di sistemi, protocolli di comunicazione, logica di controllo complessa; architettura FPGA e coding guidelines; editing, simulazione e sintesi con IDE, realizzazione su board.
- L'esame consta di elaborato di gruppo discusso, esercizio di progetto in aula con implementazione VHDL e simulazione, prova orale.
- Materiali forniti: slide, documentazione del produttore, progetti VHDL di esempio, board dedicate ed esercitazioni.

*Approfondimenti nel wiki: [[metodologia-progetto-digitale]], [[asic-e-fpga]], [[livelli-astrazione-hdl]], [[programma-e-esame-asdi]]*


## Lezione 7 — Progetto di macchine combinatorie

*Fonte: 2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf, 18 pagine.*

### Progetto combinatorio: metodo e maggioranza · [[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=1|p. 1]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=4|4]]

- Un circuito combinatorio ha uscite determinate solo dagli ingressi correnti (nessuna memoria). Esempi: encoder/decoder, mux/demux, reti di transcodifica, comparatori e macchine aritmetiche.
- Metodo: **formalizzare** la specifica in tabella di verità; **sintetizzare** in forma canonica SOP/POS; **ottimizzare** rispetto a un criterio (tipicamente area); **realizzare** la rete. Se componenti già esistono, si può preferire composizione; minimizzazione algebrica non garantisce il miglior risultato sulla tecnologia target.
- Funzione maggioranza di tre bit $a,b,c$: l'uscita è 1 con almeno due ingressi a 1.

| a b c | f |
|---|---|
| 000, 001, 010, 100 | 0 |
| 011, 101, 110, 111 | 1 |

$$
f=\bar a bc+a\bar b c+ab\bar c+abc=ab+ac+bc
$$

La semplificazione in mappa di Karnaugh accoppia il mintermine 111 rispettivamente a 110, 101 e 011: il bit che varia si elimina. I tre prodotti si calcolano in parallelo e una OR li combina. Per 001 nessun prodotto vale 1; per 101 vale il prodotto $ac$.

![[asdi-l7-2-macchine-p4-fig1.png]]

### Multiplexer 4:1: progetto diretto e modulare · [[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=5|p. 5]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=6|6]]

Il 4:1 ha ingressi $A_0,A_1,A_2,A_3$, selettori $a_1,a_0$ e uscita U. I due bit codificano quattro alternative.

$$
U=A_0\bar a_1\bar a_0+A_1\bar a_1a_0+A_2a_1\bar a_0+A_3a_1a_0
$$

| selezione | U |
|---|---|
| 00 | A0 |
| 01 | A1 |
| 10 | A2 |
| 11 | A3 |

Progetto modulare: due mux 2:1 pilotati da $a_0$ selezionano rispettivamente nelle coppie (A0,A1) e (A2,A3). Un terzo mux sceglie fra le due uscite con $a_1$. Esempio: selezione 10 → primo stadio A0 e A2, secondo stadio sceglie A2. Lo schema è equivalente alla forma SOP, ma riusa tre blocchi esistenti.

![[asdi-l7-2-macchine-p6-fig1.png]]

### Multiplexer 2:1 nei diversi stili VHDL · [[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=7|p. 7]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=13|13]]

L'entity separa l'interfaccia dal comportamento nell'architecture; una stessa entity può avere più implementazioni. Il mux 2:1 dell'esempio ha ingressi a0, a1, s e uscita y, di tipo std_logic (nove valori). Il dataflow descrive l'equazione; il conditional signal assignment prova condizioni in ordine e richiede un caso finale; il selected assignment confronta per uguaglianza, con casi disgiunti ed esaustivi. L'assegnazione concorrente viene rivalutata quando variano gli operandi. Nel behavioral tutti i segnali letti devono essere nella sensitivity list; ogni ramo deve assegnare l'uscita per evitare latch indesiderati. Una descrizione non comporta necessariamente un'implementazione equivalente a livello fisico: dipende dagli strumenti di sintesi.

L'interfaccia rimane la stessa nelle cinque architetture. Le prime tre calcolano l'uscita con un'assegnazione concorrente.

```vhdl
entity mux_2_1 is
  port(a0 : in STD_LOGIC;
       a1 : in STD_LOGIC;
       s  : in STD_LOGIC;
       y  : out STD_LOGIC);
end mux_2_1;

architecture dataflow of mux_2_1 is
begin
  y <= ((a0 AND (NOT s)) OR (a1 AND s));
end dataflow;

architecture alternative of mux_2_1 is
begin
  y <= a0 when s = '0' else
       a1 when s = '1' else
       '-';
end alternative;

architecture alternative2 of mux_2_1 is
begin
  with s select
    y <= a0 when '0',
         a1 when '1',
         '-' when others;
end alternative2;
```

Con s a zero il primo AND lascia passare a0 e il secondo forza zero. Con s a uno accade il contrario. La seconda versione prova le condizioni nell'ordine scritto, la terza seleziona un caso esclusivo. Con s indefinito le ultime due assegnano esplicitamente il valore don't care. L'equazione con AND e OR segue invece le tabelle degli operatori di STD_LOGIC.

```vhdl
architecture behavioral of mux_2_1 is
begin
  process (a0, a1, s)
  begin
    case s is
      when '0' => y <= a0;
      when '1' => y <= a1;
      when others => y <= '-';
    end case;
  end process;
end behavioral;

architecture behavioral1 of mux_2_1 is
begin
  process (a0, a1, s)
  begin
    if (s='0') then
      y <= a0;
    elsif (s='1') then
      y <= a1;
    else
      y <= '-';
    end if;
  end process;
end behavioral1;
```

Il process viene rieseguito al cambiamento di uno qualsiasi dei tre ingressi. Il case riprende la selezione esclusiva e l'if riprende la priorità. Ogni ramo assegna y, quindi non occorre memorizzare un valore precedente.

### Composizione strutturale VHDL · [[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=14|p. 14]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=15|15]]

La parte dichiarativa dell'architecture contiene i componenti e i segnali interni di collegamento; dopo BEGIN, PORT MAP istanzia le tre copie del mux e connette agli ingressi e all'uscita. I due mux di primo livello producono u0 e u1; il mux finale sceglie con s1. Senza binding esplicito, la slide ricorda l'uso dell'architecture analizzata più recentemente. Per evitare un'implementazione inattesa, si può fissare l'architecture nel binding.

Le istanze mux0 e mux1 compongono il primo livello, mux2 il secondo.

> ⚠️ Contraddizione: il disegno di p. 15 ripete b2 sul quarto ingresso. Il port map collega b3.

```vhdl
entity mux_4_1 is
  port(b0, b1, b2, b3, s0, s1 : in STD_LOGIC;
       y0 : out STD_LOGIC);
end mux_4_1;
architecture structural of mux_4_1 is
  signal u0 : STD_LOGIC := '0';
  signal u1 : STD_LOGIC := '0';
  component mux_2_1
    port(a0, a1, s : in STD_LOGIC;
         y : out STD_LOGIC);
  end component;
begin
mux0: mux_2_1
  Port map(a0 => b0, a1 => b1, s => s0, y => u0);
mux1: mux_2_1
  Port map(a0 => b2, a1 => b3, s => s0, y => u1);
mux2: mux_2_1
  Port map(a0 => u0, a1 => u1, s => s1, y => y0);
end structural;
```

A sinistra della freccia compare il nome formale del componente, a destra il collegamento effettivo. u0 e u1, prodotti in parallelo, diventano gli ingressi della terza istanza.

### Testbench e verifica del mux · [[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=16|p. 16]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=18|18]]

Il testbench è una design unit senza porte esterne, che istanzia il blocco da verificare, applica stimoli e controlla che l'uscita soddisfi la specifica. La libreria work contiene le design unit compilate; il binding permette di scegliere l'architecture del DUT. Le sequenze di ingresso sono in un process; WAIT lo sospende per un intervallo di simulazione; ASSERT confronta il risultato con il valore atteso e REPORT/SEVERITY segnalano eventuali errori.

Per verificare entrambe le selezioni, fissate a0 e a1 differenti si cambia s da 0 a 1 e si osserva il passaggio dell'uscita da a0 ad a1. Invertendo a0/a1 si controlla anche che nessuna porta sia collegata in modo fisso. La simulazione deve essere letta dopo la stabilizzazione dei segnali.

Il testbench lega esplicitamente il DUT a work.mux_2_1(dataflow). Il vettore input ha indici da 0 a 1, dunque il carattere a sinistra alimenta a0. La dichiarazione del componente resta inutilizzata perché utt istanzia direttamente l’entità con la sua architettura.

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use work.all;
entity mux_2_1_tb is
end mux_2_1_tb;
architecture mux_2_1 of mux_2_1_tb is
  component mux_2_1
    port(a0, a1, s : in STD_LOGIC;
         y : out STD_LOGIC);
  end component;
  signal input : STD_LOGIC_VECTOR(0 to 1) := (others => 'U');
  signal control : STD_LOGIC := 'U';
  signal output : STD_LOGIC := 'U';
begin
  utt: entity work.mux_2_1(dataflow)
    port map(a0 => input(0), a1 => input(1),
             s => control, y => output);
stim_proc : process
begin
  wait for 10 ns;
  input <= "01";
  wait for 10 ns;
  control <= '1';
  wait for 5 ns;
  input <= "00";
  wait for 5 ns;
  input <= "10";
  wait for 5 ns;
  control <= '0';
  assert output = '0'
  report "errore0"
  severity failure;
  wait;
end process;
end;
```

| Istante | input | control | output dopo la stabilizzazione |
|---|---|---|---|
| 10 ns | 01 | U | U |
| 20 ns | 01 | 1 | 1 |
| 25 ns | 00 | 1 | 0 |
| 30 ns | 10 | 1 | 0 |
| 35 ns | 10 | 0 | 1 |

> ⚠️ Contraddizione: a 35 ns il commento indica correttamente a0 = 1 ma l'assert controlla 0. L'assegnazione a control programma un aggiornamento. Prima del wait finale l'assert vede ancora la vecchia uscita 0. La forma d'onda mostra il successivo passaggio a 1 nello stesso istante fisico, dopo i delta cycle.

![[asdi-l7-2-macchine-p18-fig1.png]]

*Approfondimenti nel wiki: [[progetto-reti-combinatorie]], [[multiplexer-4-1-composizione]], [[mux-vhdl-stili]], [[mux-strutturale-gerarchia]], [[testbench-mux]]*


## Lezione 8 — Progetto di macchine sequenziali

*Fonte: 3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf, 15 pagine.*

### Automi a stati finiti e memoria · [[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=1|p. 1]]–[[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=4|4]]

La macchina sequenziale dipende dagli ingressi correnti e dal passato, sintetizzato nello **stato**. Un'unità di controllo genera segnali per la parte operativa (registri, bus, ALU).

Un automa è la quintupla $(Q,I,U,t,w)$: Q stati, I ingressi, U uscite. $t:Q\times I\to Q$ determina il prossimo stato.

- Mealy: $w:Q\times I\to U$, uscite associate alle transizioni (stato e ingresso).
- Moore: $w:Q\to U$, uscita associata solo allo stato.

Il grafo usa nodi per stati e archi per transizioni: nell'esempio Mealy si annota ingresso/uscita sull'arco, nel Moore l'uscita nel nodo.

![[asdi-l8-3-macchine-p4-fig1.png]]

### Modello di Huffman e struttura di una FSM · [[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=5|p. 5]]–[[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=9|9]]

Il corso usa un criterio di stabilità: una macchina asincrona con ingresso mantenuto raggiunge uno stato stabile; una macchina sincrona può continuare a evolvere finché è applicato l'ingresso. La durata dell'ingresso e i tempi di reazione influenzano lo stato.

Il modello di Huffman separa blocco combinatorio (funzioni t,w) e memoria che retroaziona q. Nella macchina sincrona si usano flip-flop con tempificazione per impedire evoluzioni incontrollate.

- Strutturale: porte e flip-flop istanziati; numero di componenti crescente.
- Comportamentale: diagramma FSM in process. Con due processi, il primo calcola prossimo stato e uscita, il secondo cattura prossimo stato al clock; si può separare l'uscita in un terzo processo. Alternativa: un solo process sequenziale.

![[asdi-l8-3-macchine-p6-fig1.png]]

### FSM in VHDL a uno o due processi · [[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=10|p. 10]]–[[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=13|13]]

L'esempio Mealy usa ingresso i, uscita Y, clock CLK, tipo enumerativo S0,S1,S2 e stato corrente/prossimo. La funzione combinatoria con CASE WHEN esamina lo stato corrente e gli ingressi; l'uscita di Mealy e il prossimo stato possono variare già prima del clock.

Il processo sequenziale sensibile al clock copia il prossimo stato sul fronte di salita. L'attributo EVENT combinato con valore 1 non è equivalente in ogni caso a rising_edge: in simulazione anche U→1 è un evento; rising_edge seleziona la transizione logica bassa→alta. Su hardware FPGA i valori fisici sono binari.

Nel singolo process sensibile al clock tutte le decisioni sono fatte sul fronte e si assegna direttamente lo stato: se vi si assegna anche Y, si ottiene un'uscita registrata, non la stessa latenza di un Mealy puramente combinatorio. La scelta dipende dai tempi richiesti.

**Riconoscimento della sequenza 101.** Nella versione a un processo il tipo e il segnale precedono il corpo dell'architettura.

```vhdl
type stato is (S0, S1, S2);
signal stato_corrente : stato := S0;
begin
stato_uscita_mem: process(CLK)
begin
  if (CLK'event and CLK = '1') then
    case stato_corrente is
      when S0 =>
        if (i = '0') then
          stato_corrente <= S0;
          Y <= '0';
        else
          stato_corrente <= S1;
          Y <= '0';
        end if;
      when S1 =>
        if (i = '0') then
          stato_corrente <= S2;
          Y <= '0';
        else
          stato_corrente <= S1;
          Y <= '0';
        end if;
      when S2 =>
        if (i = '0') then
          stato_corrente <= S0;
          Y <= '0';
        else
          stato_corrente <= S0;
          Y <= '1';
        end if;
      when others =>
        stato_corrente <= S0;
        Y <= '0';
    end case;
  end if;
end process;
```

S0 attende il primo 1. S1 lo ricorda anche se ne riceve un altro. Uno 0 porta da S1 a S2, che rappresenta il prefisso 10. Solo il successivo 1 porta Y a 1. Da S2 entrambi gli ingressi riportano a S0, quindi l'ultimo 1 non viene riutilizzato come inizio del riconoscimento successivo. Il ramo others assegna lo stato iniziale e azzera Y.

**Variante a due processi.** Il primo processo reagisce a stato e ingresso. Le stesse scelte del caso precedente ora producono stato_prossimo. Il secondo processo è il solo a scrivere stato_corrente.

```vhdl
entity automa is
  port(i, CLK : in std_logic;
       Y : out std_logic);
end automa;
architecture Behavioral of automa is
  type stato is (S0, S1, S2);
  signal stato_corrente : stato := S0;
  signal stato_prossimo : stato;
begin
f_stato_uscita: process(stato_corrente,i)
begin
  case stato_corrente is
      when S0 =>
        if (i = '0') then
          stato_prossimo <= S0;
          Y <= '0';
        else
          stato_prossimo <= S1;
          Y <= '0';
        end if;
      when S1 =>
        if (i = '0') then
          stato_prossimo <= S2;
          Y <= '0';
        else
          stato_prossimo <= S1;
          Y <= '0';
        end if;
      when S2 =>
        if (i = '0') then
          stato_prossimo <= S0;
          Y <= '0';
        else
          stato_prossimo <= S0;
          Y <= '1';
        end if;
      when others =>
        stato_prossimo <= S0;
        Y <= '0';
    end case;
end process;

mem: process (CLK)
begin
  if (CLK'event and CLK = '1') then
    stato_corrente <= stato_prossimo;
  end if;
end process;
end Behavioral;
```

Nel passaggio S2 con i alto il primo processo porta Y a uno mentre predispone S0. Al fronte, mem acquisisce S0. Il cambiamento di stato riattiva il primo processo e Y torna a zero. Nella variante a un processo Y viene invece scritta al fronte e mantenuta fino al successivo.

### Reset e codifica degli stati con la sintesi · [[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=14|p. 14]]–[[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=15|15]]

Per agevolare il riconoscimento di una FSM da parte dei tool Xilinx: stato iniziale e reset sincrono o asincrono; sensitivity list completa nel processo combinatorio; assegnazione nel processo sequenziale se si vuole l'uscita registrata.

| Codifica | Caratteristica |
|---|---|
| one-hot | un FF per stato, un solo bit alto; adatta agli FPGA con molti FF |
| Gray | un bit varia nelle successioni previste dalla codifica |
| compact | minimizza il numero di bit |
| user | assegnazione esplicita dell'utente |
| auto | il tool sceglie secondo area/prestazioni |

Per esempio otto stati richiedono 8 bit in one-hot oppure 3 in codifica binaria compatta ($2^3=8$). L'attributo fsm_encoding of my_state può specificare, tra gli altri, SEQUENTIAL, GRAY, JOHNSON, ONE_HOT o AUTO.

Nel primo esempio il reset viene campionato al fronte. Nel secondo, una variazione di rst risveglia il processo anche fra due fronti. I commenti indicano i rami lasciati in sospeso a p. 14.

```vhdl
SYNC_PROC : process (clk)
begin
  if rising_edge(clk) then
    if (reset = '1') then
      state <= S0;
    else
      state <= next_state;
    end if;
  end if;
end process;

process (clk, rst)
begin
  if (rst='1') then
    -- ...
  elsif (clk'event and clk='1') then
    -- ...
  end if;
end process;
```

*Approfondimenti nel wiki: [[automi-e-stato]], [[modello-huffman]], [[fsm-vhdl-process]], [[codifica-stati-fsm]]*


## Lezione 9 — Progetto di contatori

*Fonte: 4-Progetto di contatori.pdf, 13 pagine.*

### Contatori come macchine sequenziali sincrone · [[4-Progetto di contatori.pdf#page=1|p. 1]]–[[4-Progetto di contatori.pdf#page=5|5]]

Un contatore mod-N è una macchina di Moore con N stati di conteggio da 0 a N−1. L'impulso di conteggio deve essere breve o rilevato al fronte; possono esserci enable, reset, preset e uscita divisore al massimo.
- Progetto metodologico: automa e sintesi della memoria di stato. Per moduli grandi è oneroso.
- Progetto modulare: composizione di moduli minori, riduzione da moduli superiori o combinazione con sommatore.

Esempio mod-16 sincrono: quattro JK, tutti con clock comune, configurati a toggle. Il bit meno significativo cambia a ogni fronte; ciascun bit successivo cambia se tutti i bit meno significativi sono 1.

$$
J_0=K_0=1,\quad J_1=K_1=Q_0,\quad J_2=K_2=Q_0Q_1,\quad J_3=K_3=Q_0Q_1Q_2
$$

Esempio: da 0111, Q0, Q1 e Q2 commutano da 1 a 0 e Q3 da 0 a 1; stato 1000. Da 1111 tutti commutano e si torna a 0000.

Per passare dalla tabella degli stati agli ingressi JK, confronta ciascun bit presente con il corrispondente bit futuro. X indica che quel comando è indifferente.

| Transizione | J | K |
|---|---|---|
| 0 → 0 | 0 | X |
| 0 → 1 | 1 | X |
| 1 → 0 | X | 1 |
| 1 → 1 | X | 0 |

![[asdi-l9-4-progetto-p5-fig1.png]]

### Contatori per composizione: parallelo e seriale · [[4-Progetto di contatori.pdf#page=6|p. 6]]–[[4-Progetto di contatori.pdf#page=9|9]]

Nel parallelo ciascun FF riceve clock comune e un'opportuna funzione di abilitazione; nel seriale il segnale di conteggio arriva al primo FF, ogni successivo è comandato dall'uscita del precedente: i ritardi si accumulano e possono apparire stati intermedi errati.

Per un conteggio crescente nella catena ripple il successivo FF deve commutare quando il precedente passa 1→0 (carry), cioè sul fronte di discesa. Il primo stadio può usare il fronte opposto; si preferisce uniformità. Con la convenzione di clock scelta nelle slide si usano FF edge triggered sul fronte di discesa.

Implementazione mod-16 seriale: quattro T-FF in catena; S1–S4 collegano le uscite/clock, concatenazione con & per formare la parola di conteggio. La divisione di frequenza per 2 a ogni stadio implica che l'ultimo FF ha frequenza clock/16. Non leggere l'uscita prima della propagazione della catena.

![[asdi-l9-4-progetto-p7-fig1.png]]

![[asdi-l9-4-progetto-p7-fig2.png]]

![[asdi-l9-4-progetto-p8-fig1.png]]

**Contatore seriale a quattro stadi.** Il flip-flop della slide inverte il proprio stato solo sul fronte di discesa, salvo il reset asincrono prioritario.

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
entity ffT is
  port(clk, reset : in std_logic; Y : out std_logic);
end ffT;
architecture rtl of ffT is
  signal TY : std_logic;
begin
ff: process(clk,reset)
begin
  if(reset='1') then
    TY<='0';
  elsif(clk'event AND clk='0') then
    TY<=not TY;
  end if;
end process;
Y<=TY;
end rtl;
```

I port map associano nell'ordine clock, reset e uscita. Solo ff1 riceve direttamente C. R raggiunge tutti i componenti.

```vhdl
entity cont_16_s is
  port(C, R : in std_logic;
       cont : out std_logic_vector(0 to 3));
end cont_16_s;
architecture structural of cont_16_s is
  component ffT is
    port(clk, reset : in std_logic; Y : out std_logic);
  end component;
  signal S1, S2, S3, S4 : std_logic;
begin
ff1: ffT port map(C, R, S1);
ff2: ffT port map(S1, R, S2);
ff3: ffT port map(S2, R, S3);
ff4: ffT port map(S3, R, S4);
cont<=S4 & S3 & S2 & S1;
end structural;
```

S1 cambia a ogni discesa di C. S2 cambia ogni due discese di C, S3 ogni quattro e S4 ogni otto. La concatenazione pone S4 a sinistra e S1 a destra. Nel passaggio da 0111 a 1000 cadono prima S1, poi S2, poi S3 e infine sale S4. Il ritardo si accumula lungo la catena.

### Riduzione di modulo: esempio mod-6 da mod-8 · [[4-Progetto di contatori.pdf#page=10|p. 10]]–[[4-Progetto di contatori.pdf#page=11|11]]

Per ottenere mod-N da mod-M con M potenza di due maggiore di N si usa reset o load per troncare il ciclo. Reset/loading sincrono si applica al fronte attivo; asincrono ha effetto indipendentemente dal clock.

Esempio mod-6 con mod-8 e reset sincrono: 0→1→2→3→4→5→0. Decodificare 5=101, asserire reset durante tale stato e al prossimo fronte riportare il conteggio a 0. Se decodificassimo 6=110 con reset sincrono, 6 sarebbe erroneamente uno stato osservabile per un intero ciclo. Nel caso asincrono il rilevamento di 6 provoca invece reset immediato (con ritardi reali).

![[asdi-l9-4-progetto-p11-fig1.png]]

### Incremento variabile e contatore comportamentale mod-4 · [[4-Progetto di contatori.pdf#page=12|p. 12]]–[[4-Progetto di contatori.pdf#page=13|13]]

Nel contatore ad incremento variabile un mux seleziona l'incremento V o 1, il sommatore calcola Val+incremento e la memoria conserva il valore corrente. Il fronte di salita registra la somma; il fronte di discesa può leggerla se è stabilizzata.

Un contatore binario mod-4 ideale a due bit scorre 00→01→10→11→00. I due esempi VHDL differiscono per reset: nel sincrono si valuta reset solo dentro il test del fronte; nell'asincrono il reset è nella sensitivity list e ha priorità rispetto al test del clock. Verificare anche il reset senza fronte: solo l'asincrono azzera immediatamente.

Le due versioni usano entrambe la lista (C, CLR). La differenza decisiva è la posizione del test su CLR. Nel primo processo il reset precede il controllo del fronte.

```vhdl
entity counters_1 is
  port(C, CLR : in std_logic;
       Q : out std_logic_vector(3 downto 0));
end counters_1;
architecture archi of counters_1 is
  signal tmp : std_logic_vector(3 downto 0);
begin
process (C, CLR)
begin
  if (CLR='1') then
    tmp <= "0000";
  elsif (C'event and C='1') then
    tmp <= tmp + 1;
  end if;
end process;
Q <= tmp;
end archi;
```

Nel secondo il cambio di CLR può risvegliare il processo, ma senza fronte il test esterno fallisce e tmp mantiene il valore.

```vhdl
architecture archi of counters_1 is
  signal tmp : std_logic_vector(3 downto 0);
begin
process (C, CLR)
begin
  if (C'event and C='1') then
    if (CLR='1') then
      tmp <= "0000";
    else
      tmp <= tmp + 1;
    end if;
  end if;
end process;
Q <= tmp;
end archi;
```

> ⚠️ Contraddizione: il titolo dice mod-4. Sia Q sia tmp sono dichiarati std_logic_vector(3 downto 0). Con incremento binario a quattro bit e senza una decodifica di 3, dopo 0011 si ottiene 0100 e si torna a zero dopo 1111, cioè modulo 16. Il frammento non specifica il package che abilita la somma sul vettore.

Nello schema di p. 12 la scritta Val+1 descrive la selezione unitaria. Se S seleziona V, il registro riceve Val+V. La lettura sul fronte di discesa richiede che la somma sia pronta entro il tempo disponibile fra i due fronti.

![[asdi-l9-4-progetto-p12-fig1.png]]

*Approfondimenti nel wiki: [[contatori-modulo-e-sintesi]], [[contatori-paralleli-e-ripple]], [[contatori-modulo-ridotto]], [[contatori-incremento-variabile]]*


## Lezione 10 — Macchine aritmetiche — programma 6 CFU

*Fonte: 5-Macchine aritmetiche_6CFU_v2.pdf, 84 pagine.*

### Approcci al progetto delle unità aritmetiche · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=1|p. 1]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=5|5]]

Operazione combinatoria o sequenziale; implementazione a porte ad hoc, comportamentale (minore controllo sull'hardware), strutturale (composizione di blocchi). Per operazioni a un operando si può programmare una memoria come tabella: per il quadrato, indirizzi 0,1,2,3,4 producono 0,1,4,9,16; una LUT FPGA è basata su SRAM.
- Presentazione parallela: tutte le cifre insieme, rete combinatoria e ritardo di propagazione.
- Seriale pura: bit sequenziali; seriale a gruppi: blocchi paralleli elaborati in successione; mista: un operando parallelo, l'altro seriale.
- Un circuito seriale usa meno risorse ma richiede più periodi di clock; quello parallelo è più esteso e rapido.

### Half adder e full adder · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=6|p. 6]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=10|10]]

Half adder: due bit x,y in ingresso, somma S e riporto C. $S=x\oplus y$, $C=xy$; per 1+1 si ha S=0,C=1, valore binario 10.

Full adder: aggiunge anche il riporto entrante $c_i$. La forma canonica per S ha i mintermini con numero dispari di 1; il carry vale 1 con almeno due ingressi alti.

$$
S=x\oplus y\oplus c_i,\quad c_{i+1}=xy+(x\oplus y)c_i
$$

Due HA: il primo genera p=x XOR y, g=xy; il secondo somma p e c_i e genera il secondo carry pc_i. OR dei due riporti. La forma dataflow VHDL usa due assegnazioni concorrenti, con operatori xor, and, or. Per x=y=c_i=1, p=0, g=1; S=1, carry=1 (risultato 3=11).

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
entity full_adder is
  port (a,b, c_in: in std_logic;
        s, c_out: out std_logic);
end full_adderadder;
architecture dataflow of full_adder is
begin
  s <=((a xor b) xor c_in);
  c_out <= ((a and b) or (c_in and (a xor b)));
end dataflow;
```

> ⚠️ Contraddizione: la chiusura full_adderadder non coincide con full_adder. Per compilare la dichiarazione occorre chiudere con end full_adder.

La prima assegnazione calcola la parità dei tre ingressi. La seconda genera un riporto se a e b valgono entrambi uno oppure se ne vale uno solo e arriva c_in. Le due assegnazioni sono concorrenti.

### RCA, sottrattore e overflow · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=11|p. 11]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=19|19]]

Una catena di n full adder somma due parole di n bit, passando il riporto uscente allo stadio più significativo. Con carry c0=0 è un sommatore. Il costo nel modello di porta delle slide è 5n porte e il ritardo critico $2\Delta n$, dove Δ è il ritardo di una porta (unità temporale). In complemento a due il carry finale **non coincide** con overflow signed: overflow avviene quando due operandi di pari segno producono risultato di segno opposto. Per esempio a 4 bit 0111+0001=1000, overflow positivo.

Sottrazione $A-B=A+\bar B+1$ modulo $2^n$. Per 5−3 (0101−0011), invertire B=1100, aggiungere 1: 0101+1101=1 0010, risultato 0010. L'addizionatore/sottrattore usa XOR di ciascun bit B con Subtract e c0=Subtract: con 0 B invariato e somma; con 1 B invertito e +1. Nel caso unsigned carry=1 segnala assenza di prestito, mentre in signed si controlla l'overflow. Il VHDL strutturale collega il blocco XOR bit a bit al componente RCA.

![[asdi-l10-5-macchine-p14-fig1.png]]

**Sommatore e sottrattore a otto bit.** Il segnale complementoy è largo quanto Y. Il generate replica una XOR per ciascuna posizione.

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
entity adder_sub is
  port(X, Y : in std_logic_vector(7 downto 0);
       cin : in std_logic;
       Z : out std_logic_vector(7 downto 0);
       cout : out std_logic);
end adder_sub;
architecture structural of adder_sub is
  component ripple_carry is
    port(X, Y : in std_logic_vector(7 downto 0);
         c_in : in std_logic;
         c_out : out std_logic;
         Z : out std_logic_vector(7 downto 0));
  end component;
  signal complementoy : std_logic_vector(7 downto 0);
begin
complemento_y: FOR i IN 0 TO 7 GENERATE
  complementoy(i)<=Y(i) xor cin;
END GENERATE;
RA: ripple_carry port map(X, complementoy, cin, cout, Z);
end structural;
```

La stessa linea cin raggiunge le otto XOR e il riporto iniziale di RA. Per cin basso l'operazione è X + Y + 0. Per cin alto è X più il complemento bit a bit di Y più 1. La quarta porta è il riporto finale, la quinta il vettore risultato.

### Carry look-ahead · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=20|p. 20]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=25|25]]

Limite RCA: il calcolo di ogni cifra attende il riporto precedente. Introduciamo $G_i=x_iy_i$ e $P_i=x_i+y_i$ (OR), dove G genera un riporto indipendente da quello entrante e P lo propaga quando presente.

$$
c_{i+1}=G_i+P_ic_i
$$

Sostituendo ricorsivamente:
$$
c_1=G_0+P_0c_0
$$
$$
c_2=G_1+P_1G_0+P_1P_0c_0
$$
$$
c_3=G_2+P_2G_1+P_2P_1G_0+P_2P_1P_0c_0
$$

Le reti calcolano i carry direttamente dagli ingressi anziché concatenarli. Nel modello della slide il ritardo è 5Δ, area $(n^2+9n)/2$; con ottimizzazione si usa propagate XOR, utile anche per S=XOR(P,c_i), e il ritardo scende a 4Δ. Il modello a più ingressi ideali non implica tempo costante in tutte le tecnologie.

![[asdi-l10-5-macchine-p24-fig1.png]]

#### Dalla propagazione OR alla propagazione XOR · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=22|p. 22]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=25|25]]

Il caso da controllare è quello in cui entrambi gli ingressi valgono 1. OR restituisce 1 e XOR restituisce 0, ma G vale già 1. Il riporto uscente vale quindi 1 in entrambi i circuiti. Sulle altre tre combinazioni OR e XOR coincidono. Si può perciò riusare il propagate XOR anche per la somma.

Per quattro bit, con le porte a più ingressi del modello delle slide, il primo livello produce P e G in Δ. Le AND dei prodotti e la OR che li raccoglie richiedono altri 2Δ. A questo punto i riporti sono pronti. Il circuito originale usa ancora 2Δ per il full adder, quello ottimizzato solo Δ per combinare P con il riporto. I totali sono 5Δ e 4Δ.

> ⚠️ Contraddizione: nei due schemi la coppia più a destra è etichettata P0, G1. Poiché proviene da x0 e y0, la generazione corrispondente è G0.

![[asdi-l10-5-macchine-p25-fig1.png]]

### Carry select · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=26|p. 26]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=28|28]]

Dividere n=P·M bit in P blocchi da M bit. Il primo è un RCA; ogni successivo calcola due risultati e carry in parallelo, assumendo carry 0 oppure 1. Un mux 2:1, pilotato dal carry effettivo del blocco precedente, sceglie la coppia corretta.

Sia $T_{FA}$ il tempo di carry del FA e $T_{MUX}$ quello del mux. Il primo carry è pronto in $MT_{FA}$; ciascun blocco successivo attende un mux. Ritardo complessivo:
$$
T=M T_{FA}+(P-1)T_{MUX}
$$
Per P=3,M=4 si ha $4T_{FA}+2T_{MUX}$; costo maggiore del RCA perché i blocchi successivi sono duplicati.

![[asdi-l10-5-macchine-p27-fig1.png]]

#### Costo della scelta anticipata · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=27|p. 27]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=28|28]]

Tre blocchi da quattro bit coprono dodici colonne. Il primo contiene quattro FA. Il secondo e il terzo ne contengono otto ciascuno perché preparano sia la somma con riporto entrante 0 sia quella con riporto entrante 1. Si contano quindi 4 + 8 + 8 = 20 FA e due selettori di blocco. Con un RCA unico servirebbero dodici FA.

I cinque RCA da quattro bit partono insieme. Quando arriva il riporto del primo, il secondo blocco ha già calcolato le due alternative. Si attende un mux per ottenere il riporto da consegnare al terzo e un altro per scegliere il risultato finale. Il vantaggio dipende quindi dal ritardo dei selettori.

### Carry save e alberi di sommatori · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=29|p. 29]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=35|35]]

Per X+Y+Z, due RCA in serie propagano due volte il riporto. Si può invece far operare un FA su ciascuna colonna (x_i,y_i,z_i) indipendentemente: produce t_i (somma) e cs_i (riporto). Il carry ha peso doppio rispetto alla somma in quella posizione, perciò l'identità di valore è

$$
X+Y+Z=T+(CS\ll1).
$$

Esempio su quattro bit: X=3=0011, Y=5=0101, Z=6=0110. Colonne da destra: 1+1+0=2→t0=0,cs0=1; 1+0+1=2→t1=0,cs1=1; 0+1+1=2→t2=0,cs2=1; 0+0+0=0. T=0000, CS=0111, shift=1110=14, somma esatta. Un unico RCA finale combina T e carry traslato. Collegando più carry-save logic si riducono molti termini a due, con peso conservato a ogni stadio. L'implementazione strutturale usa FA in parallelo prima dell'RCA finale.

![[asdi-l10-5-macchine-p33-fig1.png]]

**Lettura dei due generate.** N vale 8 per default. Il primo livello usa un full adder per colonna senza dipendenza fra colonne. Il secondo somma i riporti differiti.

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
entity carry_save is
  generic(N : natural := 8);
  port(X, Y, Z : in std_logic_vector(N-1 downto 0);
       s : out std_logic_vector(N+1 downto 0));
end carry_save;
architecture structural of carry_save is
  component full_adder is
    port(a, b, cin : in std_logic;
         r, cout : out std_logic);
  end component;
  signal cs : std_logic_vector(N-1 downto 0);
  signal t, temp : std_logic_vector(N downto 0);
begin
cs0ton1: for i in 0 to N-1 generate
  csi: full_adder port map(X(i),Y(i),Z(i),t(i),cs(i));
end generate;
t(N)<='0';
temp(0)<='0';
fa0ton1: for i in 0 to N-1 generate
  fa: full_adder port map(t(i+1),cs(i),temp(i),s(i+1),temp(i+1));
end generate;
```

t(N) estende con zero la somma parziale. temp(0) inizializza il riporto della catena finale. Per i uguale a zero cs(0) si somma a t(1), poiché entrambi hanno peso due. Il riporto temp(1) passa al peso quattro.

> ⚠️ Contraddizione: il frammento visibile si interrompe al secondo end generate. Il vettore s è dichiarato da N+1 a 0 ma qui sono assegnati solo gli indici da 1 a N. I due estremi corrispondono alla somma t(0) e al riporto finale temp(N).

![[asdi-l10-5-macchine-p35-fig1.png]]

#### Dai tempi delle singole colonne all’albero 3 a 2 · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=33|p. 33]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=35|35]]

Nella figura a quattro colonne tutte le celle CS terminano dopo 2Δ. La somma di peso zero è già definitiva. La prima cella dell'RCA somma t1, cs0 e zero e termina a 4Δ. Le successive attendono il riporto precedente e terminano a 6Δ, 8Δ e 10Δ. Le ultime due uscite provengono dalla stessa cella, perciò s5 e s4 sono disponibili insieme.

Nell'albero le nove righe L00–L08 diventano sei mediante tre compressori in parallelo. Due compressori riducono sei righe a quattro. Poi se ne comprimono tre lasciando passare la quarta, ottenendo tre righe. Un ultimo compressore produce le due righe finali. La sequenza è dunque 9 → 6 → 4 → 3 → 2, con sette compressori su quattro livelli. A ogni livello si riallinea il riporto di una posizione verso il peso maggiore, esattamente una volta.

### Moltiplicazione unsigned e matrice dei prodotti parziali · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=36|p. 36]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=43|43]]

Moltiplicando n bit e moltiplicatore m bit producono un risultato fino a n+m bit. Per numeri senza segno:
$$
P=\sum_{i=0}^{n-1}\sum_{j=0}^{m-1}a_ib_j2^{i+j}.
$$
Ogni prodotto di bit è una AND; si allineano per peso i+j. L'esempio delle slide A=13=1101, B=11=1011 produce quattro righe: 13·1=13, 13·2=26, 13·4·0=0, 13·8=104; totale 143=10001111. Prima fase: tutte le AND in parallelo. Seconda: somma della matrice per righe, diagonali o colonne. Si possono anche riusare cellule MAC oppure elaborare in serie.

![[asdi-l10-5-macchine-p42-fig1.png]]

### Moltiplicatore a righe RCA e a diagonali · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=44|p. 44]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=52|52]]

Per quattro bit la somma per righe aggiunge una riga di prodotti parziali alla somma precedente, mediante HA ai bordi e FA dove arrivano tre bit. L'uscita a ciascun peso già definitivo diventa un bit del risultato; il resto avanza alla riga successiva. Le AND sono pronte dopo un tempo T; nel modello unitario ogni HA/FA produce le uscite un T dopo il più lento degli ingressi, quindi t_uscita=max(t_a,t_b,t_c)+T. La tempificazione va letta propagando tale regola da destra verso sinistra.

Nella somma per diagonali il carry passa alla riga successiva in diagonale anziché rippling sulla stessa riga. L'esempio 4×4 mostra percorso critico 7 contro 9 tempi elementari; il numero di HA/FA è uguale (tre righe da quattro contro quattro da tre). I due circuiti hanno struttura ripetitiva integrabile; la diagonale è più veloce.

![[asdi-l10-5-macchine-p47-fig1.png]]

![[asdi-l10-5-macchine-p48-fig1.png]]

![[asdi-l10-5-macchine-p51-fig1.png]]

#### Lettura dei tempi sul prodotto a quattro bit · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=48|p. 48]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=52|52]]

Le sedici AND lavorano contemporaneamente. Nella matrice per righe, leggendo da destra a sinistra, la prima fila termina agli istanti 2, 3, 4, 5 in unità T. La prima cella della fila seguente aspetta la somma pronta a 3T, quindi termina a 4T. Si ottengono così le file 4, 5, 6, 7 e 6, 7, 8, 9.

| Uscita | p0 | p1 | p2 | p3 | p4 | p5 | p6 | p7 |
|---|---|---|---|---|---|---|---|---|
| Per righe, in T | 1 | 2 | 4 | 6 | 7 | 8 | 9 | 9 |
| Per diagonali, in T | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 7 |

Nella seconda rete i tre HA iniziali non si attendono a vicenda. Le due file successive terminano a 3T e 4T. Solo l'ultima fila deve risolvere la catena dei riporti in tre passi. Entrambe le reti usano dodici celle di somma. La diversa connessione accorcia di 2T il percorso critico.

### Moltiplicatore a celle MAC · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=53|p. 53]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=57|57]]

Ogni prodotto parziale va sommato ai termini dello stesso peso e al carry precedente. La cella MAC combina AND per x_i·y_j e full adder per prodotto, somma parziale e riporto; genera nuova somma e carry diretto alla colonna di peso maggiore.
Il moltiplicatore distribuisce Y lungo le righe e X lungo le diagonali. Le celle sono uniformi, a differenza dei sommatori per righe/diagonali con stadi differenti. La rete di singola cella viene ottimizzata da tre livelli a due, ritardo 2T. Per il percorso critico si assegna a ogni cella il massimo dei tempi delle entrate più 2T, come nella tabella della slide (fino 20T nell'esempio).

**Tempi della matrice 4 × 4.** Nella cella ottimizzata due livelli logici costano 2T. Per valutare una cella si attende l'ultimo ingresso disponibile e si somma 2T. Sulla prima riga i riporti avanzano a 2T, 4T, 6T e 8T. Leggendo le uscite dal peso minore a quello maggiore si ottengono 2T, 6T, 10T, 14T, 16T, 18T, 20T e 20T. Somma e riporto dell'ultima cella sono disponibili insieme. Il prodotto completo richiede quindi 20T.

![[asdi-l10-5-macchine-p56-fig1.png]]

![[asdi-l10-5-macchine-p57-fig1.png]]

### Somma per colonne con contatori paralleli · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=58|p. 58]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=66|66]]

La somma per colonne conta quanti bit di un dato peso sono 1. Un contatore parallelo combinatorio con n ingressi richiede $m=\lceil\log_2(n+1)\rceil$ uscite, dato che deve rappresentare da 0 a n. Una colonna con sette ingressi tutti a uno produce 111: i bit di uscita hanno pesi j, j+1, j+2.

Rappresentazione a pallini: la matrice iniziale M0 contiene i prodotti delle AND. Ogni compressore somma un gruppo di bit dello stesso peso e produce bit in colonne successive; gli output costituiscono M1, poi M2 e così via finché rimangono due righe. Un solo addizionatore finale produce P. Con veloce addizionatore, il ritardo cresce logaritmicamente nel modello di confronto illustrato, anziché propagare sequenzialmente tutti i riporti.

![[asdi-l10-5-macchine-p62-fig1.png]]

![[asdi-l10-5-macchine-p65-fig1.png]]

### Moltiplicazione sequenziale unsigned · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=67|p. 67]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=71|71]]

L'algoritmo manuale somma $x_i 2^iY$ al parziale. Per X=13=1101 e Y=10=1010 i parziali sono 0→10→10→50→130 (10000010).

La versione alternativa accumula Y se il bit corrente di X vale 1 e poi trasla A.Q di una posizione a destra, ogni volta. Un mux seleziona Y oppure zero, un sommatore lavora sulla sola metà alta A e Q contiene inizialmente X; i bit consumati di Q lasciano posto ai bit del prodotto. Il registro di carry preserva eventuale bit oltre A durante lo shift. Al termine di n iterazioni A.Q è il prodotto. Si usa meno hardware di una matrice parallela pagando n passi temporali.

#### Prodotto 13 × 10 nei registri · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=68|p. 68]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=71|71]]

Parti da A = 0000, Q = 1101 e M = 1010. Il bit meno significativo di Q decide se aggiungere M alla metà alta. Conserva anche il riporto della somma prima di far scorrere a destra l'intera concatenazione.

| Passo | Q0 | Riporto e somma prima dello shift | A dopo | Q dopo |
|---|---|---|---|---|
| 1 | 1 | 0 1010 | 0101 | 0110 |
| 2 | 0 | 0 0101 | 0010 | 1011 |
| 3 | 1 | 0 1100 | 0110 | 0101 |
| 4 | 1 | 1 0000 | 1000 | 0010 |

Al secondo passo il bit basso di 0101 entra a sinistra in Q. Al quarto, 0110 + 1010 vale 16. Il quinto bit entra a sinistra in A e fornisce il contributo 128. I quattro bit originari di Q sono stati consumati. Leggendo A.Q si ha 10000010, cioè 128 + 2 = 130. La figura mostra solo i bit già prodotti nella metà bassa, qui è visibile anche il moltiplicatore residuo.

### Moltiplicatore di Robertson con segno · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=72|p. 72]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=79|79]]

Il prodotto signed non può trattare il bit più significativo come positivo. La rappresentazione del moltiplicatore è
$$
X=-2^{n-1}x_{n-1}+\sum_{i=0}^{n-2}2^ix_i.
$$
I primi n−1 bit usano ADD quando valgono 1; l'ultimo usa SUB quando il bit di segno vale 1. Se il moltiplicando è negativo, il latch F diventa 1 appena si esegue un add con bit 1 e garantisce estensione del segno nello shift. Il segno va preservato al passo finale.

Esempio delle slide X=-5 (1011), Y=3 (0011): contributi +3,+6,0,-24, somma -15 (11110001 a 8 bit). X=5, Y=-3: contributi -3,0,-12,0, totale -15. Il datapath di Robertson usa registri A,M,Q, latch F, mux, sommatore/sottrattore, contatore e controllo. Sequenza: azzerare A, COUNT,F; caricare M,Q; eseguire ADD, aggiornare F, shift, incrementare per n−1 iterazioni; SUB finale, shift e uscita A.Q. Occorre distinguere il segno da un carry unsigned.

#### Due prodotti con lo stesso risultato e segno in posizioni diverse · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=76|p. 76]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=79|79]]

In ogni riga la coppia A.Q è letta **dopo** lo shift. M resta fisso. L'ultimo bit del moltiplicatore ha peso negativo, quindi all'ultimo passo si sottrae il prodotto del bit per M.

| Passo | X = −5, M = 3 | A.Q | X = 5, M = −3 | A.Q |
|---|---|---|---|---|
| Inizio | carica 1011 | 0000 1011 | carica 0101 | 0000 0101 |
| 1 | 0 + 3 | 0001 1101 | 0 − 3 | 1110 1010 |
| 2 | 1 + 3 | 0010 0110 | −2 + 0 | 1111 0101 |
| 3 | 2 + 0 | 0001 0011 | −1 − 3 | 1110 0010 |
| 4 | 1 − 3 | 1111 0001 | −2 − 0 | 1111 0001 |

Nella prima colonna F rimane zero nei tre passi di accumulo. La sottrazione finale produce 1110 e l'ultimo shift ne replica il segno. Nella seconda, il primo ADD seleziona un M negativo e porta F a uno. Al secondo passo, anche se non si aggiunge nulla, F conserva l'estensione del segno. Il complemento a due di 11110001 si legge invertendo in 00001110 e aggiungendo uno, cioè 15 in valore assoluto.

### Codifica e moltiplicatore di Booth · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=80|p. 80]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=84|84]]

Posto $x_{-1}=0$, la cifra Booth è $y_i=x_{i-1}-x_i$ (in −1,0,+1). Moltiplicando per $2^i$ e sommando, i termini intermedi telescopici danno la rappresentazione in complemento a due del numero.

| Coppia x_i x_(i−1) | Operazione |
|---|---|
| 00 o 11 | solo shift |
| 01 | somma M |
| 10 | sottrai M |

Per una stringa di 1 consecutivi, un ADD e un SUB sostituiscono molti ADD: ad esempio 0111=8−1. Il datapath usa A,Q,M, Q[-1] inizialmente 0, contatore e sommatore/sottrattore. A ogni ciclo osserva Q[0]Q[-1], esegue l'operazione, shift aritmetico destro della concatenazione, incrementa il contatore; dopo n cicli restituisce A e Q (escluso il bit supplementare). Il caso più negativo richiede attenzione alla larghezza dell'accumulatore.

![[asdi-l10-5-macchine-p81-fig1.png]]

#### Ricodifica di 10110011 e arresto del moltiplicatore · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=81|p. 81]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=84|84]]

Aggiungi a destra il bit ausiliario 0. Scorrendo da sinistra con finestre sovrapposte si leggono le coppie 10, 01, 11, 10, 00, 01, 11, 10. Le cifre di Booth, dalla più significativa, sono −1, +1, 0, −1, 0, +1, 0, −1. La somma pesata vale −128 + 64 − 16 + 4 − 1 = −77. Anche la parola di partenza vale −128 + 32 + 16 + 2 + 1 = −77.

Nel circuito l'esame avviene dal lato opposto, partendo da Q[0] e Q[−1]. Lo shift trasferisce il vecchio Q[0] nella posizione ausiliaria e porta il prossimo bit in Q[0]. Questo realizza la sovrapposizione delle coppie senza una seconda lettura del moltiplicatore.

> ⚠️ Contraddizione: nello pseudocodice a otto bit INCREMENT termina con un salto incondizionato a SCAN, che rende irraggiungibile TEST. Inoltre COUNT[2:0] può rappresentare solo 0–7, quindi il test COUNT < 8 sarebbe sempre vero sul valore memorizzato. L'intento è effettuare otto shift. Per riconoscere l'ottavo si può verificare il valore 7 prima dell'incremento oppure conservare anche il bit di riporto. Il listato originale resta nella figura.

![[asdi-l10-5-macchine-p83-fig1.png]]

*Approfondimenti nel wiki: [[progetto-unita-aritmetiche]], [[sommatori-mezzo-e-intero]], [[ripple-carry-e-sottrattore]], [[carry-look-ahead]], [[carry-select]], [[carry-save]], [[prodotti-parziali]], [[moltiplicatori-righe-diagonali]], [[moltiplicatore-mac]], [[moltiplicazione-per-colonne]], [[moltiplicatore-sequenziale-unsigned]], [[robertson-complemento-due]], [[booth-moltiplicatore]]*


## Lezione 11 — Macchine aritmetiche — integrazioni 9 CFU

*Fonte: 5-Macchine aritmetiche_9CFU.pdf, 108 pagine.*

### Parti comuni (addizionatori) e presentazione seriale · [[5-Macchine aritmetiche_9CFU.pdf#page=1|p. 1]]–[[5-Macchine aritmetiche_9CFU.pdf#page=35|35]]

Questa versione è esplicitamente marcata programma 9 CFU. Le slide sulle unità aritmetiche e sugli addizionatori riprendono quasi interamente la versione 6 CFU sviluppata nella lezione precedente: [[progetto-unita-aritmetiche]], [[sommatori-mezzo-e-intero]], [[ripple-carry-e-sottrattore]], [[carry-look-ahead]], [[carry-select]], [[carry-save]]. La differenza iniziale è il richiamo all'ordine di presentazione: bit meno significativo prima per somma e moltiplicazione seriale; nella divisione si procede dal più significativo.

### Sommatore sequenziale · [[5-Macchine aritmetiche_9CFU.pdf#page=36|p. 36]]–[[5-Macchine aritmetiche_9CFU.pdf#page=39|39]]

La macchina combinatoria RCA replica n FA nello spazio. La versione seriale riutilizza un unico FA: al passo i somma X_i,Y_i con C_i, conserva S_i e C_{i+1} in memoria; quindi trasla gli ingressi per presentare i bit seguenti. Il datapath contiene registri shift X,Y,S, registro C e FA. L'unità di controllo genera load, shift e count enable, arrestando dopo n bit. Esempio: 0011+0101. Dal LSB: 1+1+0→S0=0,C=1; 1+0+1→S1=0,C=1; 0+1+1→S2=0,C=1; 0+0+1→S3=1,C=0. Risultato 1000.

![[asdi-l11-5-macchine-p39-fig1.png]]

#### Segnali di controllo nel sommatore seriale · [[5-Macchine aritmetiche_9CFU.pdf#page=36|p. 36]]–[[5-Macchine aritmetiche_9CFU.pdf#page=39|39]]

Nel disegno la parte operativa contiene X, Y, S, C e il contatore. La parte di controllo riceve count e restituisce load, shift e count_en. Per ciascuna colonna occorre conservare il riporto prima di cambiare gli ingressi del FA.

| Colonna dal bit basso | X | Y | C letto | Bit di S | C da conservare |
|---|---|---|---|---|---|
| 0 | 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 0 | 1 | 0 | 1 |
| 2 | 0 | 1 | 1 | 0 | 1 |
| 3 | 0 | 0 | 1 | 1 | 0 |

I bit escono nell'ordine 0, 0, 0, 1. Il registro S li ricompone con il primo nella posizione meno significativa. Il contatore segnala il completamento delle quattro colonne. La figura descrive le dipendenze fra ADD e SHIFT, senza fissare quanti cicli di clock debba usare la macchina di controllo per ciascuna coppia di operazioni.

### Parti comuni (moltiplicatori) · [[5-Macchine aritmetiche_9CFU.pdf#page=40|p. 40]]–[[5-Macchine aritmetiche_9CFU.pdf#page=62|62]]

Le operazioni unsigned, la matrice diagonale, il prodotto per righe e per diagonali sono trattati in [[prodotti-parziali]] e [[moltiplicatori-righe-diagonali]]. Le colonne possono essere sommate con contatori paralleli, [[moltiplicazione-per-colonne]]. Questa versione colloca i moltiplicatori MAC dopo la somma per colonne, con le stesse idee della lezione precedente.

### Contatori paralleli: prima e seconda soluzione · [[5-Macchine aritmetiche_9CFU.pdf#page=63|p. 63]]–[[5-Macchine aritmetiche_9CFU.pdf#page=69|69]]

Il contatore a due ingressi è un HA, quello a tre è un FA. Non serve un contatore a 1 ingresso (il bit passa direttamente). Prima soluzione: ogni colonna somma i propri bit e tutti i riporti ricevuti; il conteggio genera bit di peso più elevato che alimentano le colonne a sinistra. È irregolare e il ritardo nel modello unitario è 2n−1. Nell'esempio 6×6 la struttura mostra p0…p12, ma il prodotto richiede 12 bit e p12 è sempre 0. Seconda soluzione: si comprimono tutte le colonne indipendenti in una fase, poi si ripete fino a due righe e si usa un unico addizionatore rapido. Si riduce così la dipendenza seriale di colonna in colonna.

#### Dimensionare i contatori e verificare il bit in eccesso · [[5-Macchine aritmetiche_9CFU.pdf#page=63|p. 63]]–[[5-Macchine aritmetiche_9CFU.pdf#page=65|65]]

Con k ingressi si contano da 0 a k valori alti, quindi servono k + 1 codici distinti. Il numero di uscite è il minimo intero r con 2 elevato a r almeno pari a k + 1. Con sette ingressi bastano tre bit, mentre con otto occorre rappresentare anche 1000 e ne servono quattro. Lo stesso salto si ripete da 15 a 16 e da 31 a 32.

Nel circuito a sei bit, p0 proviene direttamente dal prodotto dei due bit meno significativi. La colonna di p1 ha due prodotti, quindi un HA genera p1 e un riporto per p2. Alla colonna di p2 arrivano tre prodotti e quel riporto, per un totale di quattro ingressi. Il conteggio può arrivare a quattro e produce bit per p2, p3 e p4. Ecco perché i quadratini verdi della figura raggiungono anche colonne non adiacenti.

Il massimo prodotto possibile è 63 × 63 = 3969, minore di 4096, peso di p12. L'uscita aggiuntiva è quindi sempre nulla. Nel modello unitario il primo circuito richiede 2 × 6 − 1 = 11 tempi elementari per sommare le colonne.

| Ingressi del contatore | Bit in uscita |
|---|---|
| 2–3 | 2 |
| 4–7 | 3 |
| 8–15 | 4 |
| 16–31 | 5 |
| 32 | 6 |

![[asdi-l11-5-macchine-p64-fig1.png]]

### Parti comuni (MAC, sequenziali e signed) · [[5-Macchine aritmetiche_9CFU.pdf#page=70|p. 70]]–[[5-Macchine aritmetiche_9CFU.pdf#page=92|92]]

MAC, prodotto sequenziale unsigned, prodotto signed in complemento a due e Booth sono ripresi nella versione più lunga. Si studiano nelle schede [[moltiplicatore-mac]], [[moltiplicatore-sequenziale-unsigned]], [[robertson-complemento-due]], [[booth-moltiplicatore]]. Le pagine 84–85 illustrano X=−5,Y=3 e X=5,Y=−3 con prodotto −15 e il latch per l'estensione del segno.

#### Controllo della sottrazione finale di Robertson · [[5-Macchine aritmetiche_9CFU.pdf#page=84|p. 84]]–[[5-Macchine aritmetiche_9CFU.pdf#page=85|85]]

Per X = 0101 i bit dal meno significativo sono 1, 0, 1, 0. Il quarto è il segno e moltiplica il termine da sottrarre. Con M = 1101 il termine selezionato è quindi 0000. Prima dell'ultimo shift A vale 1110 e deve rimanere 1110. Replicandone il segno si ottiene 1111, con la parte bassa 0001.

> ⚠️ Contraddizione: nell'esempio 9 CFU la riga rossa prima di SUB indica 1101. La riga di risultato e la regola di selezione sono invece coerenti con 0000, come nell'esempio corrispondente della versione 6 CFU. Il prodotto è −15 in entrambe le versioni.

### Divisione binaria: algoritmo manuale e shift alternativo · [[5-Macchine aritmetiche_9CFU.pdf#page=93|p. 93]]–[[5-Macchine aritmetiche_9CFU.pdf#page=100|100]]

Per dividendo D di m bit e divisore V di n bit non nullo si cerca
$$
D=QV+R,\qquad 0\leq R<V.
$$
Quando m,n sono lunghezze effettive, il quoziente richiede al massimo m−n+1 bit se m≥n; R al massimo n bit. Si allinea V al dividendo, si confronta e sottrae se possibile, poi si sposta verso destra.

Esempio: 123/10. Con divisore allineato prima a 80 si ottiene q3=1 e resto 43; confrontando 40 q2=1 e resto 3; confrontando 20 e 10 q1=q0=0. Q=1100=12, R=3: 12·10+3=123.

Alternativa: traslare il resto parziale verso sinistra e confrontare con V fisso; $R_{i+1}=2R_i-q_iV$. A.Q è uno shift register concatenato. A conserva il resto parziale, Q contiene inizialmente i bit bassi del dividendo e viene riempito dalle cifre del quoziente. L'esempio 67/9 produce 7 con resto 4, verifica 7·9+4=67.

**67 diviso 9 con divisore fisso.** Scrivi 67 come 1000011 e separa il prefisso 100, cioè 4, dai quattro bit ancora da abbassare, 0011. Ad ogni passo raddoppia il resto, aggiungi il bit in arrivo e prova a sottrarre 9.

| Bit | Valore prima della prova | Prova | Bit del quoziente | Resto |
|---|---|---|---|---|
| 0 | 2 × 4 = 8 | −1 | 0 | 8 |
| 0 | 2 × 8 = 16 | 7 | 1 | 7 |
| 1 | 2 × 7 + 1 = 15 | 6 | 1 | 6 |
| 1 | 2 × 6 + 1 = 13 | 4 | 1 | 4 |

La prima prova fallisce e il valore 8 va mantenuto. Le tre successive riescono. Il quoziente letto dall'alto è 0111.

**Divisione manuale di p. 95.** In 111011 diviso 101, il prefisso 111 contiene 101 una volta. Rimane 010. Abbassando 0 si ottiene 100, minore di 101, quindi la seconda cifra è 0. Abbassando 1 si ottiene 1001, da cui si sottrae 101 lasciando 100. Con l’ultimo 1 si ripete la stessa sottrazione. Il quoziente è 1011 e il resto 100. In decimale, 59 = 11 × 5 + 4.

#### Allineamento del divisore e bit abbassato · [[5-Macchine aritmetiche_9CFU.pdf#page=96|p. 96]]–[[5-Macchine aritmetiche_9CFU.pdf#page=100|100]]

Per 123 e 10 le lunghezze effettive sono 7 e 4. Si parte quindi con tre posizioni di scarto. Nella formula della procedura manuale il divisore che viene dimezzato è quello **già allineato**. Il valore iniziale è 10 × 8 = 80, poi 40, 20 e 10.

Con il divisore fisso la coppia A.Q scorre invece a sinistra. Se A è il solo resto intero e b il bit che entra da Q, il valore da provare è 2A + b. La scrittura compatta 2R della figura rappresenta lo spostamento del dividendo parziale con i bit ancora da consumare. Omettere b usando il solo registro A cambierebbe il risultato degli ultimi due passi di 67 diviso 9.

### Divisione restoring e non-restoring · [[5-Macchine aritmetiche_9CFU.pdf#page=101|p. 101]]–[[5-Macchine aritmetiche_9CFU.pdf#page=108|108]]

Un comparatore unsigned decide dal primo bit differente partendo da sinistra. Si può evitarlo sottraendo V da 2R_i e osservando il segno.

- Restoring: calcola Δ=2R_i−V. Se Δ≥0, q_i=1 e R_{i+1}=Δ; altrimenti q_i=0 e si somma V per ripristinare 2R_i.
- Non-restoring: se Δ<0, il successivo passo sarebbe $2(\Delta+V)-V=2\Delta+V$. Si conserva temporaneamente il resto negativo e al prossimo ciclo si usa ADD invece di SUB. Perciò è necessario il segno del resto parziale; al termine se il resto è negativo si corregge aggiungendo V.

Architettura: registro M conserva V, A.Q conserva dividendo iniziale e poi resto/quoziente, S il segno, adder/subtractor, contatore e CU. Si azzera S e COUNT, si caricano A,Q,M, si fa left shift, si somma M se il segno precedente è 1, altrimenti si sottrae. Q[0] riceve NOT S dopo l'operazione. Si ripete per n passi; se S=1 a fine ciclo si somma M al resto. Q contiene il quoziente, A il resto. Verifica finale obbligatoria R≥0, R<V e D=Q·V+R.

#### La stessa divisione senza ripristino immediato · [[5-Macchine aritmetiche_9CFU.pdf#page=101|p. 101]]–[[5-Macchine aritmetiche_9CFU.pdf#page=108|108]]

Il comparatore delle slide usa le uscite α e β per maggiore e minore. Se entrambe sono zero i valori coincidono, la sottrazione dà resto zero e il bit del quoziente è **uno**. Lo stesso criterio si ottiene controllando che la differenza sia non negativa.

Per 67 diviso 9 si parte da A = 4 e dai bit residui 0011. Con la tecnica non-restoring si conserva il risultato con segno. La scelta fra somma e sottrazione dipende dal segno del passo precedente, il nuovo bit di quoziente dal segno del risultato appena calcolato.

| Passo | A precedente | Bit entrante | Operazione | A nuovo | Bit scritto |
|---|---|---|---|---|---|
| 1 | 4 | 0 | 2 × 4 − 9 | −1 | 0 |
| 2 | −1 | 0 | 2 × (−1) + 9 | 7 | 1 |
| 3 | 7 | 1 | 2 × 7 + 1 − 9 | 6 | 1 |
| 4 | 6 | 1 | 2 × 6 + 1 − 9 | 4 | 1 |

Il secondo passo riunisce il ripristino e la prova successiva. Ripristinare prima darebbe −1 + 9 = 8, poi 2 × 8 − 9 = 7. La forma diretta dà lo stesso 7 con una sola addizione dopo lo shift. Il resto finale è positivo e non richiede correzione. Q = 0111 e A = 0100.

*Approfondimenti nel wiki: [[aritmetica-nove-cfu-richiami]], [[sommatore-bit-seriale]], [[moltiplicatori-nove-cfu-richiami]], [[contatori-paralleli-per-colonne]], [[moltiplicatori-signed-richiami]], [[divisione-binaria-manuale]], [[restoring-non-restoring]]*


## Lezione 12 — Protocolli di comunicazione

*Fonte: 6-Protocolli di comunicazione.pdf, 9 pagine.*

### Regole e modelli della comunicazione · [[6-Protocolli di comunicazione.pdf#page=1|p. 1]]–[[6-Protocolli di comunicazione.pdf#page=4|4]]

Un protocollo definisce come entità comunicanti scambiano dati e controllo (esempio CPU-memoria). A può depositare un dato e asserire strobe: B legge un nuovo valore soltanto quando strobe lo segnala. Con riferimento temporale comune B può campionare al fronte noto.

- Asincrono: richiesta e risposta sono definiti come eventi. Gli eventi possono essere rilevati a livello di segnale oppure campionati su clock locali.
- Sincrono: unità con riferimento temporale comune noto; eventuali controlli hanno significato in relazione al fronte comune.
- Semisincrono: tempo comune, ma controllo aggiuntivo quando un dispositivo non è pronto: può inviare wait.

### Handshaking a due e tre segnali · [[6-Protocolli di comunicazione.pdf#page=5|p. 5]]–[[6-Protocolli di comunicazione.pdf#page=7|7]]

- Handshake TX semplice: A presenta dato sul bus, invia strobe/leggi; B legge e risponde ACK. Due messaggi di sincronizzazione.
- TX completo: A presenta dato, alza REQ; B risponde ACK di disponibilità; elabora e invia DONE al termine. ACK non garantisce elaborazione già finita.
- RX completo: A manda REQ; B conferma ACK; prepara dato sul bus e invia strobe che ne valida la consegna.
- Nell'esempio semisincrono B può chiedere ad A di aspettare (wait) anche se condividono il clock. Un messaggio non obbliga un filo fisico distinto.

![[asdi-l12-6-protocolli-p6-fig1.png]]

### Handshake a quattro fasi e WAIT · [[6-Protocolli di comunicazione.pdf#page=8|p. 8]]–[[6-Protocolli di comunicazione.pdf#page=9|9]]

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

![[asdi-l12-6-protocolli-p8-fig1.png]]

*Approfondimenti nel wiki: [[modelli-protocolli]], [[protocolli-handshake]], [[handshake-temporizzazione]]*


## Lezione 13 — Interfaccia seriale UART e USART

*Fonte: 7-Interfaccia seriale.pdf, 16 pagine.*

### Comunicazione seriale e frame UART · [[7-Interfaccia seriale.pdf#page=1|p. 1]]–[[7-Interfaccia seriale.pdf#page=5|5]]

Trasmissione un bit alla volta: riduce le linee rispetto al bus parallelo. Sincrona con clock comune, asincrona con protocollo e riferimento locale. Simplex: una direzione; half duplex: entrambe per turni; full duplex: trasmettere e ricevere simultaneamente.

I parametri devono essere concordati: velocità, lunghezza del dato, ordine dei bit, start/stop e eventuale parità. UART usa TX, RX e GND; normalmente trasmette LSB-first. Linea idle alta, start=0, 5–9 bit dati, parità opzionale, uno o due stop=1. Configurazione 8N1: 1 start + 8 dati + nessuna parità + 1 stop = 10 bit; a 9600 bit/s il frame dura 10/9600 s ≃1,042 ms e la capacità utile massima è 7680 bit/s. I dispositivi devono condividere il baud concordato: la differenza massima del 10% indicata nella slide non va interpretata come garanzia universale, dipende dai tempi di campionamento e dal frame.

![[asdi-l13-7-interfaccia-p5-fig1.png]]

#### Parametri da concordare prima dello start · [[7-Interfaccia seriale.pdf#page=3|p. 3]]–[[7-Interfaccia seriale.pdf#page=5|5]]

Le velocità elencate sono 1200, 2400, 4800, 9600, 57600 e 115200 baud. Nella trasmissione binaria illustrata si invia un bit per simbolo. La prima lista indica 5, 6, 7 e 8 bit di dato tipici. Il disegno del frame contempla anche 9 bit. Il numero di bit di dato esclude start, eventuale parità e stop.

Con 8N1 a 9600 baud ogni bit occupa circa 104,17 μs. Dieci intervalli per carattere danno al massimo 960 caratteri al secondo a linea continuamente occupata. Il rapporto utile è 8/10. Il ricevitore deve conoscere anche l'ordine dei bit per ricostruire il carattere.

### Ricezione UART: campionamento, errori e interrupt · [[7-Interfaccia seriale.pdf#page=6|p. 6]]–[[7-Interfaccia seriale.pdf#page=8|8]]

Il ricevitore rileva il fronte di start e campiona a frequenza multipla del baud, spesso 16× o 64×. Con 16× attende 8 tick per il centro dello start, poi 16 per il centro di ogni bit successivo. Questo massimizza il margine rispetto ai bordi e permette di riallinearsi a ogni frame.

| Errore | Causa |
|---|---|
| Overrun | nuovo dato arriva prima del consumo del precedente |
| Framing | stop bit non alto all'istante previsto |
| Parità | incoerenza fra parità attesa e ricevuta |

L'IRQ di ricezione segnala frame ricevuto; l'IRQ TX segnala che il buffer è vuoto perché il dato è stato trasferito nello shift register, non necessariamente trasmissione fisica conclusa.

![[asdi-l13-7-interfaccia-p6-fig1.png]]

#### Dal fronte di start alla diagnosi di errore · [[7-Interfaccia seriale.pdf#page=6|p. 6]]–[[7-Interfaccia seriale.pdf#page=8|8]]

A 9600 baud il riferimento a 16× produce 153600 impulsi al secondo. Un tick dura circa 6,51 μs. Il centro dello start cade dopo 8 tick e quello del dato di indice k dopo 8 + 16 × (k + 1) tick. Nel frame 8N1 il dato 0 si campiona al tick 24, il dato 7 al tick 136 e lo stop al tick 152. A 64× il centro dello start cade al tick 32 e si procede a intervalli di 64.

La distinzione tra errori segue i punti del percorso. Con RX basso al centro dello stop manca la chiusura del frame. Con parità abilitata si confronta il bit ricevuto con quello calcolato. Un dato ricevuto correttamente può comunque andare perso se il precedente è ancora in attesa di lettura. In quest'ultimo caso va esaminato il tempo di servizio del ricevitore.

### Livelli elettrici, RS232 e handshaking hardware · [[7-Interfaccia seriale.pdf#page=9|p. 9]]–[[7-Interfaccia seriale.pdf#page=12|12]]

TTL: livelli logici vicino a 0 e Vcc (esempi 3,3–5 V). RS232: livello 0 positivo +3…+15 V, livello 1 negativo −3…−15 V, con migliore tolleranza al rumore. Non collegare direttamente livelli incompatibili. UART definisce framing, caratteri e ordine dei bit, RS232 anche livelli, pin e connettori fisici DE-9/DB-25.
DTE e DCE si collegano secondo lo standard; DTR/DSR stabiliscono la disponibilità/collegamento, RTS/CTS gestiscono flusso, DCD segnala portante e RI chiamata in arrivo. Un null modem consente comunicazione fra due DTE: nel caso minimo si incrociano TX/RX e si condivide GND.

![[asdi-l13-7-interfaccia-p11-fig1.png]]

![[asdi-l13-7-interfaccia-p11-fig2.png]]

![[asdi-l13-7-interfaccia-p12-fig1.png|525]]

#### Leggere il connettore dal lato DTE · [[7-Interfaccia seriale.pdf#page=11|p. 11]]–[[7-Interfaccia seriale.pdf#page=12|12]]

| Pin DE-9 | Segnale | Direzione rispetto al DTE |
|---|---|---|
| 1 | CD | ingresso, portante |
| 2 | RD | ingresso dati |
| 3 | TD | uscita dati |
| 4 | DTR | uscita, terminale pronto |
| 5 | GND | riferimento comune |
| 6 | DSR | ingresso, apparato pronto |
| 7 | RTS | uscita, richiesta di invio |
| 8 | CTS | ingresso, consenso all'invio |
| 9 | RI | ingresso, chiamata in arrivo |

Nel diagramma DTR e DSR rimangono attivi per la sessione. All'interno di quella finestra RTS e CTS cambiano più volte. Una connessione già stabilita può dunque attraversare intervalli nei quali manca il consenso a inviare. Nel collegamento minimo tra due DTE, TD di ciascun terminale arriva a RD dell'altro, quindi si incrociano 3 e 2 e si collega 5 a 5.

### Datapath e controllori RX/TX della UART · [[7-Interfaccia seriale.pdf#page=13|p. 13]]–[[7-Interfaccia seriale.pdf#page=15|15]]

Ogni direzione possiede shift register (PISO per trasmissione, SIPO per ricezione), contatore bit, contatore del baud e CU. RX ha anche verifica di errore; RDA indica dato disponibile e TBE buffer TX libero.
- RX Idle: RXD alto; quando scende, EightDelay attende 8 tick (centro start); WaitFor0/WaitFor1 totalizzano 16 tick per raggiungere il bit successivo; GetData incrementa dataCtr e attiva lo shift. Al termine dei 10 bit dell'esempio (8 dato, parità, stop) CheckStop abilita il controllo degli errori. I due stati di attesa possono essere sostituiti da un contatore correttamente azzerato.
- TX Idle fino a WR=1 (o TBE basso); Transfer carica 1 & parity_bit & DBIN & 0 e azzera tfCtr; Shift invia il bit meno significativo; Delay impone il tempo di bit; a tfCtr=12 (11 bit del frame più un alto di separazione) torna Idle.

**Segui il ricevitore nel diagramma.** Idle azzera i contatori finché RXD rimane alto. Alla discesa entra in EightDelay. Con un clock a 16 volte il baud, otto impulsi portano al centro dello start. WaitFor0 e WaitFor1 attendono insieme altri 8 + 8 impulsi. Il primo dato si legge quindi dopo 24 impulsi dall'inizio dello start. GetData comanda rShift e incrementa dataCtr. La sequenza si ripete ogni 16 impulsi. Nella configurazione della figura il conteggio 1010 in binario vale dieci, cioè otto dati, una parità e uno stop. CheckStop abilita il controllo degli errori. Il conteggio dipende dal formato del frame.

![[asdi-l13-7-interfaccia-p13-fig1.png]]

![[asdi-l13-7-interfaccia-p14-fig1.png|525]]

![[asdi-l13-7-interfaccia-p15-fig1.png|525]]

#### Perché il trasmettitore conta dodici intervalli e il ricevitore dieci · [[7-Interfaccia seriale.pdf#page=13|p. 13]]–[[7-Interfaccia seriale.pdf#page=15|15]]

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

### USART e funzionamento sincrono · [[7-Interfaccia seriale.pdf#page=16|p. 16]]

Una USART supporta anche modalità sincrona: clock generato dal master e condiviso tramite una linea dedicata, dati in blocchi. Si eliminano start/stop/parità per carattere, usando una sequenza SYNC all'inizio o periodicamente, e un codice ridondante sull'intero frame per rilevare/correggere errori. Il clock comune facilita l'allineamento e riduce l'overhead.

*Approfondimenti nel wiki: [[uart-frame]], [[uart-campionamento-errori]], [[rs232-e-ttl]], [[uart-architettura]], [[usart-sincrona]]*


## Lezione 14 — Controllo cablato e microprogrammato

*Fonte: 7-Controllo cablato e microprogrammato.pdf, 18 pagine.*

### Controllo cablato e calcolo A mod B · [[7-Controllo cablato e microprogrammato.pdf#page=1|p. 1]]–[[7-Controllo cablato e microprogrammato.pdf#page=5|5]]

Una CU cablata è una FSM i cui stati sono fasi del controllo e le cui uscite pilotano il datapath. In alternativa una ROM contiene microistruzioni, una parola di controllo per passo, indirizzate da un microPC.

Esempio A mod B su 8 bit positivi (B diverso da zero). Datapath con registri A/B, mux, sottrattore. La FSM carica A (in1), carica B (in2), entra in op e calcola A−B. Se il carry segnala differenza non negativa, aggiorna A e ripete; altrimenti mantiene A e azzera B. L'uscita espone quindi A−0. Se A=17,B=5: 17→12→7→2; 2−5 è negativo, quindi lascia A=2 e azzera B; risultato 2. Il carry unsigned del sottrattore è qui interpretato come assenza di prestito, non il segno signed in generale.
Il listato VHDL della slide sceglie in op il cammino condizionato da Cout; il caso B=0 non termina senza gestione dedicata.

Il registro di stato controlla start sul fronte. Se è alto forza in1, altrimenti carica next_state. La rete combinatoria pone inizialmente a zero le abilitazioni e i selettori. in1 seleziona e carica A, in2 seleziona e carica B. Il processo combinatorio assegna valori predefiniti prima del case. Ogni stato sovrascrive solo i comandi necessari.

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use work.all;
entity controller is
  port(clk, start, Cout : in std_logic;
       selA, enA, selB, enB : out std_logic);
end controller;
architecture two_process of controller is
  type state is (idle, in1, in2, op);
  signal current_state, next_state : state;
begin
Comb: PROCESS (current_state, Cout) IS
BEGIN
  selA <= '0'; enA <= '0';
  selB <= '0'; enB <= '0';
  next_state <= idle;
  CASE current_state IS
    WHEN idle => next_state <= idle;
    WHEN in1 =>
      selA <= '1';
      enA <= '1';
      next_state <= in2;
    WHEN in2 =>
      selB <= '1';
      enB <= '1';
      next_state <= op;
```

Il ramo decisivo completa il case.

```vhdl
WHEN op =>
  IF Cout='1' THEN
    enA <= '1';
    next_state <= op;
  ELSE
    enB <= '1';
    next_state <= idle;
  END IF;
  END case;
END PROCESS;
```

Con Cout alto la sottrazione è consentita, il nuovo valore entra in A e si ripete la prova. Con Cout basso si abilita B e si torna in attesa. Se start restasse alto a ogni fronte, il registro continuerebbe a caricare in1.

![[asdi-l14-7-controllo-p4-fig1.png|525]]

Il processo che conserva lo stato usa start con priorità sul percorso ordinario.

```vhdl
reg_state: PROCESS (clk)
BEGIN
  IF (clk'event and clk = '1') THEN
    IF (start = '1') THEN current_state <= in1;
    ELSE current_state <= next_state;
    END IF;
  END IF;
END PROCESS reg_state;
end two_process;
```

#### Il caso di uguaglianza nel calcolo del resto · [[7-Controllo cablato e microprogrammato.pdf#page=3|p. 3]]–[[7-Controllo cablato e microprogrammato.pdf#page=5|5]]

Per il sottrattore a otto bit il secondo operando viene invertito e si aggiunge il riporto iniziale 1. Quando A e B sono uguali, A più il complemento bit a bit di A dà 255. Con il riporto iniziale si ottiene 256, quindi Cout = 1 e la parte bassa è 00000000. Il controllore abilita A e conserva lo zero. Alla prova successiva zero meno B, con B positivo, non produce riporto e si conclude il calcolo.

> ⚠️ Contraddizione: il diagramma indica A−B > 0. Il test su Cout del listato comprende anche l'uguaglianza. Fermarsi prima di memorizzare lo zero restituirebbe B per un multiplo esatto. La fase finale indicata come end nel diagramma corrisponde al ritorno in idle del codice.

![[asdi-l14-7-controllo-p3-fig1.png]]

### Microprogrammare A mod B · [[7-Controllo cablato e microprogrammato.pdf#page=6|p. 6]]–[[7-Controllo cablato e microprogrammato.pdf#page=8|8]]

La ROM contiene quattro parole corrispondenti alle fasi della FSM: campi enA, selA, enB, selB, PC_next e JCout. Il microPC indirizza la parola corrente, che fornisce controllo e prossimo indirizzo. A op il microprogramma nominale ritorna a op: JCout segnala che la logica esterna deve decidere in base a Cout. Se Cout=1 si carica A e si ripete; se Cout=0 non si sovrascrive A, si predispone B=0 e si torna a idle (indirizzo 00). Start controlla la partenza; opportuni segnali di enable vengono modificati dalla logica combinatoria. La separazione ROM/logica esterna consente di cambiare sequenza senza riprogettare tutta la rete.

![[asdi-l14-7-controllo-p6-fig1.png]]

**Costruzione della ROM.** I quattro indirizzi si ottengono dai due bit del PC. Ogni parola raggruppa due bit di indirizzo e cinque bit di controllo.

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use IEEE.std_logic_arith.all;
use work.all;
entity MicroROM is
  port(PC : in unsigned(1 downto 0);
       PC_next : out unsigned(1 downto 0);
       JCout, enA, selA, enB, selB : out std_logic);
end MicroROM;
architecture synth of MicroROM is
TYPE Controllo_type IS RECORD
  PC_next : unsigned(1 downto 0);
  JCout : std_logic;
  enA : std_logic;
  selA : std_logic;
  enB : std_logic;
  selB : std_logic;
END RECORD;
```

Le costanti della microROM specificano i campi nell'ordine del record.

```vhdl
CONSTANT idle : Controllo_type := (
  PC_next => "00", JCout => '0',
  enA => '0', selA => '0', enB => '0', selB => '0');
CONSTANT in1 : Controllo_type := (
  PC_next => "10", JCout => '0',
  enA => '1', selA => '1', enB => '0', selB => '0');
CONSTANT in2 : Controllo_type := (
  PC_next => "11", JCout => '0',
  enA => '0', selA => '0', enB => '1', selB => '1');
CONSTANT op : Controllo_type := (
  PC_next => "11", JCout => '1',
  enA => '1', selA => '0', enB => '1', selB => '0');
```

In idle nessun registro si carica. in1 abilita il percorso esterno verso A e prepara l'indirizzo 10. in2 fa lo stesso per B e prepara 11. In op i due enable nella parola sono entrambi a uno. Il bit JCout attiva però la logica esterna, che determina quali enable raggiungono effettivamente i registri.

La ROM associa ogni indirizzo a una microistruzione. La conversione del PC seleziona la riga da leggere.

```vhdl
TYPE ROM_TYPE IS ARRAY(0 to 3) OF Controllo_type;
CONSTANT ROM : ROM_type := (
  0 => idle,
  1 => in1,
  2 => in2,
  3 => op
);
SIGNAL Controllo : Controllo_type;
BEGIN
  Controllo <= ROM(conv_integer(PC));
  PC_next <= Controllo.PC_next;
  JCout <= Controllo.JCout;
  enA <= Controllo.enA;
  selA <= Controllo.selA;
  enB <= Controllo.enB;
  selB <= Controllo.selB;
end synth;
```

Nell'architettura del controllore le uscite selA e selB attraversano direttamente il port map. Le abilitazioni della ROM vengono prima raccolte in enA_tmp ed enB_tmp.

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use IEEE.std_logic_arith.all;
use work.all;
entity controller is
  port(clk, start, Cout : in std_logic;
       selA, enA, selB, enB : out std_logic);
end controller;
architecture microrom of controller is
  component MicroROM
  port(PC : in unsigned(1 downto 0);
       PC_next : out unsigned(1 downto 0);
       JCout, enA, selA, enB, selB : out std_logic);
  end component;
SIGNAL PC_next, PC : unsigned(1 downto 0);
SIGNAL enA_tmp, enB_tmp, JCout : std_logic;
BEGIN
  rom: MicroROM
  PORT MAP (
    PC => PC,
    PC_next => PC_next,
    JCout => JCout,
    enA => enA_tmp,
    selA => selA,
    enB => enB_tmp,
    selB => selB);
```

Il controllore esterno distingue l'avvio, il normale avanzamento e il salto condizionato.

```vhdl
reg_PC: PROCESS (clk)
BEGIN
  IF (clk'event and clk = '1') THEN
    IF (start = '1') THEN PC <= "01";
    ELSIF (JCout='0') THEN PC <= PC_next
    ELSE
      IF (Cout='0') THEN
        PC <= "00";
      END IF;
    END IF;
  END IF;
END PROCESS reg_PC;

enA <= enA_tmp WHEN JCout='0' ELSE Cout;
enB <= enB_tmp WHEN JCout='0' ELSE not(Cout);
end microrom;
```

> ⚠️ Contraddizione: nel ramo ELSIF della slide manca il punto e virgola dopo PC_next. Per compilare, l'assegnazione va terminata prima di ELSE.

In op con Cout alto nessuna assegnazione cambia PC, che resta a 11. Le due assegnazioni concorrenti abilitano solo A. Quando Cout scende, si abilita invece B e al fronte si torna a 00. Il circuito risolve così il ciclo che la sola ROM ripeterebbe indefinitamente.

### Controllo della CPU, bus e control word · [[7-Controllo cablato e microprogrammato.pdf#page=9|p. 9]]–[[7-Controllo cablato e microprogrammato.pdf#page=12|12]]

Controllo cablato: rete logica per generare i comandi delle istruzioni; segnali funzione di opcode, modo d'indirizzamento, condition code, stato. Rapido, più costoso da estendere; tipicamente associato a RISC. Il sequencer può essere un contatore di fase. Controllo microprogrammato: sequenza di CW per ogni istruzione (micro-routine), Control Store contiene tutte le micro-routine; più flessibile, richiede accessi alla memoria di controllo.

Nel datapath a bus unico ogni registro bidirezionale ha due controlli indipendenti Rin e Rout; solo una sorgente alla volta deve pilotare il bus, molte destinazioni possono leggere. Y e Z sono registri temporanei dell'ALU; MAR/MDR gestiscono memoria; IR contiene istruzione; PC il prossimo indirizzo.

![[asdi-l14-7-controllo-p11-fig1.png]]

#### Seguire un trasferimento sul bus unico · [[7-Controllo cablato e microprogrammato.pdf#page=9|p. 9]]–[[7-Controllo cablato e microprogrammato.pdf#page=12|12]]

Un segnale out seleziona chi pilota il bus. Un segnale in abilita il registro che ne campiona il valore. Per combinare due operandi, il primo attraversa il bus e viene conservato in Y. Solo dopo si seleziona la sorgente del secondo. La ALU dispone così dei due ingressi contemporaneamente. Z trattiene il risultato finché il bus è libero e può riportarlo nel registro di destinazione.

La rete cablata produce direttamente questa successione in funzione di istruzione e fase. Nella versione microprogrammata ogni parola di controllo determina quali segnali attivare insieme e il sequenziatore sceglie la parola successiva.

![[asdi-l14-7-controllo-p10-fig1.png]]

![[asdi-l14-7-controllo-p12-fig1.png]]

![[asdi-l14-7-controllo-p12-fig2.png]]

### Microfasi di ADD (R3), R1 · [[7-Controllo cablato e microprogrammato.pdf#page=13|p. 13]]–[[7-Controllo cablato e microprogrammato.pdf#page=14|14]]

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

#### Separare le due letture e gli usi di Z · [[7-Controllo cablato e microprogrammato.pdf#page=13|p. 13]]–[[7-Controllo cablato e microprogrammato.pdf#page=14|14]]

Nelle fasi 1–4 l'indirizzo viene da PC. Mentre la memoria cerca l'istruzione, Z conserva PC + 4 e lo trasferisce a PC. Al termine dell'attesa MDR contiene l'istruzione, che passa in IR. Nelle fasi 5–7 l'indirizzo viene invece da R3. Durante questa seconda attesa si salva R1 in Y. MDR ora contiene un operando. Nelle fasi 8–9 Z conserva la somma Y + MDR, che passa in R1. I due impieghi di Z sono separati dal completamento del fetch.

> ⚠️ Contraddizione: il riquadro descrittivo della figura usa A3 e D1. Il titolo e i segnali R3out, R1out e R1in identificano R3 come puntatore e R1 come destinazione. La tabella segue i segnali.

### Control store, microprogrammazione orizzontale, verticale e bit-ORing · [[7-Controllo cablato e microprogrammato.pdf#page=15|p. 15]]–[[7-Controllo cablato e microprogrammato.pdf#page=18|18]]

Il microPC seleziona CW; un generatore indirizza l'inizio della micro-routine secondo l'opcode; un meccanismo modifica il flusso per salti.
- Orizzontale: un bit/signal, decodifica semplice, parole lunghe e sparse.
- Verticale: gruppi di segnali mutuamente esclusivi codificati. Ad esempio 16 operazioni ALU richiedono 4 bit anziché 16, più decoder. Un raggruppamento estremo minimizza la memoria a costo di decodifica più complessa.
- Per ridurre duplicazioni nella Control Store, condividere microfasi comuni (fetch, indirizzamento), oppure includere il next address nella CW.
- Bit-ORing: microistruzione a x60=01100000 e altra a x64=01100100 differiscono per un bit; arrivando da x5C alla successiva x60 si può cambiare soltanto il bit di peso 4 con OR se l'indirizzamento è indiretto. La logica di salto resta piccola.

![[asdi-l14-7-controllo-p15-fig1.png]]

#### Calcolare il prossimo microindirizzo · [[7-Controllo cablato e microprogrammato.pdf#page=16|p. 16]]–[[7-Controllo cablato e microprogrammato.pdf#page=18|18]]

La memoria è indirizzata a byte e una microistruzione occupa quattro byte. Da 0x5C si avanza quindi a 0x60. La condizione di indirizzamento produce una maschera da combinare con OR.

| Modo | Indirizzo sequenziale | Maschera | Prossimo indirizzo |
|---|---|---|---|
| Immediato | 0110 0000 | 0000 0000 | 0110 0000 = 0x60 |
| Indiretto | 0110 0000 | 0000 0100 | 0110 0100 = 0x64 |

Il terzo bit da destra pesa quattro. Deve valere zero nella destinazione di base perché la OR può portarlo a uno, ma non può azzerarlo. La scelta degli indirizzi permette di condividere il prefisso della microroutine e separare soltanto le fasi che dipendono dal modo di indirizzamento.

*Approfondimenti nel wiki: [[controllo-cablato-datapath]], [[controllo-microprogrammato-mod]], [[cpu-controllo-isa]], [[cpu-microfasi-add]], [[control-store-e-bit-oring]]*


## Lezione 15 — Microarchitettura MIC-1 e IJVM

*Fonte: 8-Il livello microarchitetturale - MIC1.pdf, 22 pagine.*

### ISA IJVM e modello di memoria · [[8-Il livello microarchitetturale - MIC1.pdf#page=1|p. 1]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=6|6]]

MIC-1 di Tanenbaum implementa IJVM, sottoinsieme della JVM per interi. La microarchitettura esplicita ciò che serve a implementare la ISA: registri, ALU e bus.
Memoria: constant pool con base CPP, non sovrascritta; local variable frame (LV punta alla base) con parametri e variabili; operand stack contiguo (SP punta in cima); method area byte-addressed, PC punta alla prossima istruzione. Le word sono 32 bit. Le variabili locali si accedono per offset rispetto a LV.

Esempio a1=a2+a3: ILOAD a2, ILOAD a3 mettono due operandi sullo stack, IADD li rimuove e deposita la somma, ISTORE a1 estrae il risultato nella variabile. BIPUSH carica immediato, LDC_W da pool; operazioni IADD/ISUB/IAND/IOR; GOTO e salti condizionati IFEQ/IFLT/IF_ICMPEQ; SWAP/DUP/POP; INVOKEVIRTUAL/IRETURN. Nessuna I/O nel set illustrato.

| Opcode esadecimale | Istruzione e operandi | Effetto |
|---|---|---|
| 10 | BIPUSH byte | Inserisce il byte in pila |
| 59 | DUP | Duplica la cima |
| A7 | GOTO offset | Salta senza condizione |
| 60 | IADD | Sostituisce due parole con la somma |
| 7E | IAND | Calcola AND delle due parole |
| 99 | IFEQ offset | Estrae e salta se zero |
| 9B | IFLT offset | Estrae e salta se negativo |
| 9F | IF_ICMPEQ offset | Estrae due parole e salta se uguali |
| 84 | IINC varnum const | Aggiunge una costante alla variabile locale |
| 15 | ILOAD varnum | Inserisce la variabile locale in pila |
| B6 | INVOKEVIRTUAL disp | Invoca un metodo |
| 80 | IOR | Calcola OR delle due parole |
| AC | IRETURN | Ritorna con un intero |
| 36 | ISTORE varnum | Estrae e salva nella variabile locale |
| 64 | ISUB | Sottrae la cima dalla parola sottostante |
| 13 | LDC_W index | Inserisce una costante del pool |
| 00 | NOP | Nessuna operazione |
| 57 | POP | Elimina la cima |
| 5F | SWAP | Scambia le due parole superiori |
| C4 | WIDE | Estende l’indice successivo a 16 bit |

#### La pila durante a1 = a2 + a3 · [[8-Il livello microarchitetturale - MIC1.pdf#page=3|p. 3]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=6|6]]

Nel disegno LV resta sulla prima variabile e SP inizialmente indica a3. Le due copie introdotte con ILOAD sono temporanee. I valori locali di a2 e a3 restano nelle loro posizioni.

| Operazione | Operandi sopra le variabili locali, dal basso | Posizione di SP |
|---|---|---|
| Prima del calcolo | nessuno | LV + 2 |
| ILOAD della seconda variabile | a2 | LV + 3 |
| ILOAD della terza variabile | a2, a3 | LV + 4 |
| IADD | a2 + a3 | LV + 3 |
| ISTORE della prima variabile | nessuno | LV + 2 |

ISTORE scrive la somma all'indirizzo LV. A fine espressione il puntatore della pila è tornato al punto di partenza.

La tabella ISA include anche NOP (0x00), IINC (0x84), che incrementa una variabile locale di una costante, e WIDE (0xC4), prefisso che estende a 16 bit l'indice dell'istruzione seguente. IFEQ e IFLT estraggono una parola per testarla rispetto a zero, IF_ICMPEQ ne estrae due per confrontarle.

> ⚠️ Contraddizione: il testo introduttivo indica al più un operando esplicito. La stessa tabella riporta IINC con due campi, varnum e const. Vanno distinti i campi dell'istruzione dagli operandi impliciti prelevati dalla pila.

![[asdi-l15-8-il-p5-fig1.png]]

### Invocazione e ritorno di un metodo · [[8-Il livello microarchitetturale - MIC1.pdf#page=7|p. 7]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=10|10]]

Il chiamante pone OBJREF e parametri sullo stack; INVOKEVIRTUAL ha come operando un offset in constant pool che individua l'indirizzo del metodo. L'header del metodo contiene due byte per il numero dei parametri incluso OBJREF e due per la dimensione dell'area locale.

La sequenza descritta nelle slide: trova l'indirizzo del metodo, identifica OBJREF e la base del nuovo LV dai parametri, calcola l'indirizzo per salvare il PC del chiamante (link pointer), memorizza quel puntatore al posto di OBJREF, salva vecchio PC e LV e inizializza PC alla prima istruzione utile.
IRETURN: legge link pointer da LV, recupera PC e LV salvati, trasferisce il valore in cima allo stack nella posizione di OBJREF, pone SP lì e ripristina i registri del chiamante. Il frame del chiamato è logicamente rimosso.

![[asdi-l15-8-il-p9-fig1.png]]

![[asdi-l15-8-il-p9-fig2.png]]

![[asdi-l15-8-il-p10-fig1.png]]

#### Verifica degli indirizzi nella figura di INVOKEVIRTUAL · [[8-Il livello microarchitetturale - MIC1.pdf#page=7|p. 7]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=10|10]]

Nell'esempio il chiamante impila OBJREF e poi tre parametri. SP punta al parametro 3. Percorrendo la pila a ritroso si incontrano il parametro 2 a SP−1, il parametro 1 a SP−2 e OBJREF a SP−3. L'intestazione conta anche OBJREF e indica dunque quattro parole.

> ⚠️ Contraddizione: la formula LV = SP−#params, applicata con quattro parole e con SP sulla cima occupata come in figura, porta a SP−4, una posizione sotto OBJREF. Per la figura la relazione è LV = SP−(#params−1). La formula stampata varrebbe con SP sulla prima posizione libera oppure escludendo OBJREF dal conteggio.

Chiamando L la base del nuovo frame e d la dimensione indicata per la sua area locale, il link pointer è L + d. La parola in L, prima occupata da OBJREF, contiene ora questo indirizzo. In L + d si salva il PC del chiamante e in L + d + 1 il suo LV. Il nuovo SP indica quest'ultima parola. Per trovare il primo opcode si superano i quattro byte dell'intestazione nella method area.

Al ritorno occorre leggere il puntatore prima di sovrascriverlo con il risultato. IRETURN recupera i due valori salvati, lascia la parola restituita in L e porta SP su L. Il chiamante ritrova così un unico valore al posto di OBJREF e dei tre parametri.

### Datapath, ALU e porte memoria · [[8-Il livello microarchitetturale - MIC1.pdf#page=11|p. 11]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=14|14]]

Al MIC-1 appartengono ALU e registri a 32 bit. Il bus B seleziona un registro sorgente, H è l'altro operando dell'ALU, bus C trasporta il risultato verso una o più destinazioni. F0/F1 selezionano operazione, ENA/ENB abilitano ingressi, INVA inverte H, INC incrementa; N e Z segnalano negativo/nullo. Per operazioni a due sorgenti, caricare prima il primo valore in H, poi leggere il secondo su B. Shifter SLL8: shift logico sinistro di 8; SRA1 aritmetico destro di 1 conservando il segno.

Registri: CPP,LV,SP per memoria; PC istruzioni; MAR indirizzo dati, MDR word; TOS cima stack, OPC temporaneo, MBR byte istruzione. MAR non scrive su B, MBR non viene caricato da C.
Due porte memoria: word-port MAR/MDR a 32 bit e byte-port PC/MBR a 8 bit. MAR viene tradotto in byte address spostando due posizioni (4 byte/word); MBR può essere esteso con o senza segno su B.

![[asdi-l15-8-il-p12-fig1.png]]

![[asdi-l15-8-il-p12-fig2.png]]

![[asdi-l15-8-il-p14-fig1.png]]

![[asdi-l15-8-il-p14-fig2.png]]

#### Come leggere la tabella dei sei comandi ALU · [[8-Il livello microarchitetturale - MIC1.pdf#page=11|p. 11]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=14|14]]

L'ordine delle colonne è F0, F1, ENA, ENB, INVA, INC. Si parte dalla scelta dell'operazione e degli ingressi abilitati. L'inversione riguarda il lato A, alimentato da H. L'incremento aggiunge uno.

| Comandi | Risultato | Lettura |
|---|---|---|
| 01 01 0 0 | B | inoltra la sorgente di B |
| 11 11 0 0 | A + B | abilita entrambi gli ingressi |
| 11 11 1 1 | B − A | somma a B il complemento di A più uno |
| 11 01 1 1 | B − 1 secondo la figura | combinazione da verificare, vedi sotto |
| 00 11 0 0 | A AND B | congiunzione bit a bit |
| 01 11 0 0 | A OR B | disgiunzione bit a bit |

> ⚠️ Contraddizione: la riga B−1 della tabella mostra INC = 1. Con ENA = 0 e INVA = 1 si ottengono tutti uno sul primo ingresso, cioè −1. Aggiungendo anche INC si avrebbe B−1+1 = B. Per ottenere B−1 dalla logica descritta, la combinazione coerente è 11 01 1 0. La distinzione è importante nel decremento di SP.

Per IADD servono in successione B−1, B e A+B. Lo shifter segue la ALU. La destinazione sul bus C si sceglie indipendentemente dall'operazione.

**Indirizzi.** Per una parola di quattro byte il bus fisico usa i trenta bit bassi di MAR seguiti da due zeri. Questo realizza la moltiplicazione per quattro sulla larghezza disponibile. PC indirizza già il singolo byte. Quando MBR alimenta B, la modalità MBRU riempie i 24 bit alti con zeri, la modalità con segno replica il bit 7.

### Control store e logica JAM · [[8-Il livello microarchitetturale - MIC1.pdf#page=15|p. 15]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=18|18]]

Datapath: 9 controlli destinazione C, 9 possibili sorgenti B, 8 controlli ALU/shifter, 2 read/write MAR/MDR e fetch (29 segnali diretti). Poiché le sorgenti B sono mutuamente esclusive, 9 segnali diventano campo di 4 bit: 24 bit di controllo datapath. Con NEXT (9 bit) e JAM (3) si ottiene CW da 36 bit.

Control Store: 512 parole ×36. MPC indirizza MIR (microistruzione corrente). L'entry di una micro-routine ISA si colloca a indirizzo corrispondente all'opcode, es. IADD 0x60.
I bit meno significativi del prossimo MPC sono NEXT oppure NEXT OR MBR se JMPC=1: dispatch multiway. Il bit più significativo è
$$
MPC_{\mathrm{msb}}=Addr_{\mathrm{msb}}\lor(Z\land JAMZ)\lor(N\land JAMN).
$$
Qui le operazioni sono booleane. Consente salto condizionato verso il corrispondente indirizzo nell'altra metà della control store. Il diagramma completo connette MIR, decodifica, ALU e logica dei salti.

![[asdi-l15-8-il-p16-fig1.png]]

![[asdi-l15-8-il-p16-fig2.png]]

![[asdi-l15-8-il-p18-fig1.png]]

#### Decodifica della parola e scelta della prossima microroutine · [[8-Il livello microarchitetturale - MIC1.pdf#page=15|p. 15]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=18|18]]

| Posizioni nella figura | Larghezza | Funzione |
|---|---|---|
| 0–8 | 9 | NEXT, indirizzo base |
| 9–11 | 3 | JMPC, JAMN, JAMZ |
| 12–19 | 8 | due comandi dello shifter e sei della ALU |
| 20–28 | 9 | abilitazioni delle destinazioni sul bus C |
| 29–31 | 3 | Write, Read, Fetch |
| 32–35 | 4 | selezione della sorgente B |

Tre bit distinguerebbero otto sorgenti, quindi per nove scelte ne servono quattro. Le destinazioni invece possono essere abilitate insieme, come MAR e SP durante IADD1. Il totale è 9 + 3 + 8 + 9 + 3 + 4 = 36 bit. Con nove bit di indirizzo si selezionano 512 parole, per 18432 bit di memoria di controllo.

Per il dispatch di IADD si parte da NEXT azzerato e da MBR = 0110 0000. Con JMPC attivo gli otto bit bassi diventano 0110 0000. Lasciando il bit alto a zero si ottiene 0x060. Un salto condizionato che forza il bit alto a uno mantiene gli otto bit bassi e aumenta l'indirizzo di 256. Se il bit alto era già uno, la OR lo lascia invariato.

> ⚠️ Contraddizione: nello schema della parola le etichette BUS C e ALU sotto i campi centrali risultano scambiate rispetto ai segnali elencati. SLL8, SRA1 e i sei ingressi di controllo appartengono al campo da otto bit. I nove nomi dei registri identificano le destinazioni C. Nella slide dei salti alcune righe scrivono MBR[0] anziché MPC[0]. La formula conclusiva e il circuito calcolano il bit alto di MPC.

### Ciclo del datapath, MAL e IADD · [[8-Il livello microarchitetturale - MIC1.pdf#page=19|p. 19]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=22|22]]

Il ciclo usa clock asimmetrico: fronte discesa inizia ciclo; Δw legge MIR e stabilizza controllo, Δx seleziona B, Δy elabora ALU/shifter, Δz stabilizza C e memoria. Fronte salita carica registri, N/Z e risposte della memoria avviate nel ciclo precedente; aggiornamento MPC quando MBR è disponibile.

Nel ciclo fetch istruzione: PC avanza, fetch legge un byte in MBR, dispatch tramite opcode, micro-routine, ritorno al fetch. Read è una word in MDR; fetch un byte in MBR. MAL rappresenta microoperazioni legali, non si possono scegliere simultaneamente SP e MDR come due sorgenti su B: uno deve passare prima da H.

IADD:
1. MAR=SP=SP−1; rd. Punta al penultimo operando e legge dalla memoria. L'operazione termina solo quando MDR riceve il dato nel ciclo successivo.
2. H=TOS. Si copia il precedente top in H mentre attende la memoria.
3. MDR=TOS=MDR+H; wr. Somma i due valori, deposita il risultato sulla nuova cima, lo registra anche in memoria; torna a Main1.
SP diminuisce di uno per due operandi rimpiazzati da un risultato. Esempio top 7, sotto 5: dopo IADD si ha 12 in TOS e SP ridotto di uno.

**Traccia di IADD.** Chiamiamo x la vecchia cima e y la parola subito sotto.

```text
IADD1  MAR=SP=SP-1; Read
IADD2  H=TOS
IADD3  MDR=TOS=MDR+H; Write; goto MAIN1
```

1. La ALU calcola B−1. SP scende di una parola e MAR riceve lo stesso indirizzo. La lettura di y parte a fine ciclo.
2. Durante l'attesa, H conserva x prelevato da TOS. A fine ciclo MDR riceve y.
3. La ALU somma MDR e H. TOS e MDR ricevono y+x, la scrittura aggiorna la parola indirizzata da MAR e il controllo torna a MAIN1. La pila ha perso una posizione e TOS è di nuovo coerente con la memoria.

![[asdi-l15-8-il-p19-fig1.png]]

Con SOURCE sul bus B e H sull’altro ingresso, le espressioni ammesse per DEST nella tabella MAL di p. 21 sono le seguenti.

| Famiglia | Espressioni |
|---|---|
| Trasferimento e complemento bit a bit | H, SOURCE, NOT H, NOT SOURCE |
| Somma | H + SOURCE, H + SOURCE + 1, H + 1, SOURCE + 1 |
| Differenza e negazione aritmetica | SOURCE − H, SOURCE − 1, −H |
| Logica | H AND SOURCE, H OR SOURCE |
| Costante | 0, 1, −1 |

#### Controllare la legalità di una riga MAL · [[8-Il livello microarchitetturale - MIC1.pdf#page=19|p. 19]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=22|22]]

Per ogni riga individua una sola sorgente su B, l'eventuale uso di H e tutte le destinazioni che ricevono lo stesso risultato su C. L'operazione MDR = SP + MDR richiederebbe due sorgenti simultanee su B. La si scompone in due cicli.

```text
H = SP
MDR = H + MDR
```

Nel primo ciclo B porta SP, la ALU lo trasferisce e C carica H. Nel secondo B porta MDR mentre H fornisce l'altro addendo. L'uscita della ALU ritorna in MDR. In IADD3 la scrittura contemporanea di TOS e MDR è invece lecita perché entrambi ricevono la medesima somma.

> ⚠️ Contraddizione: nella lista MAL compaiono OC, SO e MAP. Confrontando le sigle con lo schema del datapath si riconoscono PC, SP e MAR. Le nove selezioni di B comprendono due letture dello stesso byte, MBR e MBRU. H è collegato direttamente al lato A.

*Approfondimenti nel wiki: [[ijvm-memoria-stack]], [[ijvm-invoke-return]], [[mic1-datapath-alu]], [[mic1-control-word]], [[mic1-tempificazione-e-iadd]]*


## Lezione 16 — Reti di interconnessione e Omega network

*Fonte: 8-Reti di interconnessione e Omega network.pdf, 15 pagine.*

### Bus, crossbar e switch multistadio · [[8-Reti di interconnessione e Omega network.pdf#page=1|p. 1]]–[[8-Reti di interconnessione e Omega network.pdf#page=5|5]]

Per far comunicare molte CPU e memorie si desidera latenza limitata al crescere dei nodi, scalabilità e modularità. Un bus condiviso è semplice ma conteso. Una crossbar N×M dispone uno switch per ciascuna coppia input/output: non bloccante per destinazioni diverse ma i conflitti sulla stessa destinazione vanno arbitrati. Costo indicativo NM switch; un guasto nello switch dedicato interrompe quella coppia.
Dal punto di vista funzionale, mux e demux indirizzano un ingresso verso un'uscita in uno stadio. Per connessioni simultanee serve duplicazione o crossbar. Multistadio: molti switch 2×2 economici collegati in stadi successivi; occorre scegliere topologia e algoritmo di instradamento.

![[asdi-l16-8-reti-p4-fig1.png]]

### Omega network e perfect shuffle · [[8-Reti di interconnessione e Omega network.pdf#page=6|p. 6]]–[[8-Reti di interconnessione e Omega network.pdf#page=8|8]]

Una Omega N×N, N potenza di due, ha $\log_2N$ stadi di N/2 switch. Il perfect shuffle interlaccia le due metà degli ingressi: per N=8 si ottiene la sequenza 0,4,1,5,2,6,3,7. In termini binari è una rotazione ciclica della posizione. Dopo log2N shuffle la permutazione torna quella iniziale. Esiste un unico percorso tra una coppia sorgente/destinazione.
Per N=8: 3 stadi e 4 switch/stadio=12 switch, contro 64 connessioni elementari della crossbar. Lo switch completo può assumere quattro modi (passante, incrociato, due broadcast); le slide adottano per semplicità mux-demux.

| Stadio | Prima metà | Seconda metà | Coppie in ordine |
|---|---|---|---|
| I | 0 1 2 3 | 4 5 6 7 | 0–4, 1–5, 2–6, 3–7 |
| II | 0 4 1 5 | 2 6 3 7 | 0–2, 4–6, 1–3, 5–7 |
| III | 0 2 4 6 | 1 3 5 7 | 0–1, 2–3, 4–5, 6–7 |

Leggendo le coppie del terzo stadio si ritrova l’ordine iniziale.

![[asdi-l16-8-reti-p8-fig1.png]]

![[asdi-l16-8-reti-p8-fig2.png]]

### Instradamento per bit di destinazione e conflitti · [[8-Reti di interconnessione e Omega network.pdf#page=9|p. 9]]–[[8-Reti di interconnessione e Omega network.pdf#page=13|13]]

Ad ogni stadio si legge il bit successivo della destinazione da MSB a LSB: 0 uscita superiore dello switch, 1 inferiore.
- 3 (011)→5 (101): inferiore, superiore, inferiore.
- 3 (011)→1 (001): superiore, superiore, inferiore. Selezione dell'ingresso locale determinata dal percorso/sorgente; uscita dal bit di destinazione.
- L'esempio simultaneo 3→1 e 0→2 ha percorsi disgiunti; 3→1 e 5→0 confliggono all'uscita del secondo stadio. Poiché il percorso per coppia è unico, non si può aggiustare l'instradamento in una Omega statica. La rete è bloccante anche verso destinazioni differenti, a differenza di una crossbar.

**Configurazione per 3 → 1.** Scrivi sorgente 011 e destinazione 001 una sotto l'altra. In ogni stadio il mux seleziona il ramo d'ingresso dal bit di sorgente e il demux il ramo d'uscita dal bit di destinazione. Da sinistra le coppie sono (0,0), (1,0), (1,1). Nello switch centrale evidenziato si entra quindi dal ramo inferiore e si esce dal superiore. L'ultimo stadio porta all'uscita 1.

![[asdi-l16-8-reti-p9-fig1.png]]

![[asdi-l16-8-reti-p11-fig1.png]]

![[asdi-l16-8-reti-p12-fig1.png]]

![[asdi-l16-8-reti-p13-fig1.png]]

### Trasmissione pacchetti e wormhole · [[8-Reti di interconnessione e Omega network.pdf#page=14|p. 14]]–[[8-Reti di interconnessione e Omega network.pdf#page=15|15]]

Store-and-forward: ogni switch riceve il pacchetto completo, può verificarlo, lo memorizza e lo inoltra quando disponibile. Affidabile ma aumenta latenza e memoria.
Wormhole: pacchetto diviso in flit; header contiene destinazione e prenota risorse del percorso; gli altri seguono senza attendere la ricezione del pacchetto completo. Riduce latenza ma può bloccarsi su un link occupato.
Quattro politiche: arrestare la progressione sino a liberazione; scartare segmenti (perdita); reinstradare dove la topologia consente percorsi alternativi; cut-through con buffering temporaneo dei segmenti non inoltrabili. Una Omega con percorso unico non consente reinstradamento.

*Approfondimenti nel wiki: [[crossbar-e-reti-multistadio]], [[omega-perfect-shuffle]], [[omega-instradamento-conflitti]], [[store-forward-wormhole]]*


## Lezione 17 — FPGA e architettura AMD Artix-7

*Fonte: Overview FPGA_Xilinx.pdf, 17 pagine.*

### Dalla FPGA alle risorse Artix-7 · [[Overview FPGA_Xilinx.pdf#page=1|p. 1]]–[[Overview FPGA_Xilinx.pdf#page=6|6]]

In una **FPGA** si scelgono dopo la fabbricazione sia le funzioni dei blocchi sia le connessioni fra loro. Rispetto a un ASIC dedicato, i costi di progetto non ricorrenti inferiori favoriscono prototipi e piccole serie. Alla logica combinatoria e ai flip-flop si affiancano memorie, moltiplicatori, DSP, I/O veloci e, in alcune famiglie, processori integrati.

Xilinx introduce la prima FPGA commerciale nel 1985. Le slide ricordano le acquisizioni di Altera da parte di Intel (2015) e di Xilinx da parte di AMD (2022), citano Quartus e Vivado per Windows e Linux e riportano una stima del mercato di circa 10 miliardi di dollari, con una previsione di 19 per il 2030. Nella serie 7 Spartan e Artix privilegiano costo e consumi, Kintex e Virtex le prestazioni. UltraScale si rivolge a progetti più esigenti.

Segui il segnale dall'esterno. Un **IOB** gestisce il pin bidirezionale anche in alta impedenza. La matrice di commutazione lo collega alla logica dei **CLB**, ai DSP o alla memoria a blocchi. Artix-7 dispone anche di transceiver gigabit e convertitori analogico-digitali. Clock e reset hanno reti dedicate per ridurre lo sfasamento tra destinazioni. Clock di fase o frequenza diversa possono individuare domini distinti.

### CLB, slice e multiplexer larghi · [[Overview FPGA_Xilinx.pdf#page=7|p. 7]]–[[Overview FPGA_Xilinx.pdf#page=10|10]]

I CLB sono disposti in colonne secondo l'architettura ASMBL. Ciascuno accede al routing generale tramite una switch matrix e contiene due **slice** con catene di riporto indipendenti, senza collegamento diretto tra le due. Circa due terzi delle slice sono SLICEL, le altre SLICEM. Ciascuna offre quattro LUT a sei ingressi (A–D), otto elementi di memoria (quattro flip-flop e altri quattro configurabili anche come latch), tre mux per funzioni estese e una catena con quattro mux di riporto e quattro XOR.

Una **LUT** memorizza in SRAM la tabella di verità. Sei ingressi indirizzano $2^6=64$ bit. Due LUT a cinque ingressi contengono le due metà da 32 bit. Il sesto ingresso sceglie la metà per O6. O5 rende disponibile anche l'uscita di una metà. Nel modo a due funzioni bisogna quindi considerare gli ingressi condivisi.

**Mux 16 a 1.** Dividi i sedici dati in quattro gruppi da quattro. Ogni LUT usa quattro ingressi per i dati e due per la selezione interna. F7AMUX e F7BMUX scelgono fra coppie di risultati con il terzo bit di selezione. F8MUX usa il quarto per scegliere fra i due superstiti. Si passa da 16 dati a 4, poi a 2 e infine a 1. Con ingressi comuni gli stessi livelli estendono le funzioni da sei a sette e otto variabili.

![[asdi-l17-overview-p7-fig1.png]]

![[asdi-l17-overview-p7-fig2.png]]

![[asdi-l17-overview-p9-fig1.png]]

![[asdi-l17-overview-p10-fig1.png]]

### RAM distribuita, registri a scorrimento e BRAM · [[Overview FPGA_Xilinx.pdf#page=11|p. 11]]–[[Overview FPGA_Xilinx.pdf#page=13|13]]

Nella **SLICEM** la LUT può funzionare da RAM distribuita. Ad esempio 64 parole da un bit e 32 da due occupano entrambe 64 bit, ma nel secondo caso si dimezza il numero di indirizzi e si raddoppia la larghezza della parola. Per 128 × 1 si combinano più risorse. Come registro a scorrimento una LUT ritarda un flusso seriale da 1 a 32 cicli.

La **block RAM** è dedicata. Le slide indicano da 5 a 1880 blocchi da 36 Kb nella serie 7, con due porte indipendenti anche di larghezza diversa. Le organizzazioni elencate vanno da 32K × 1, 16K × 2 e 8K × 4 a 4K × 9, 2K × 18, 1K × 36 e 512 × 72. Per esempio $512 \times 72 = 36864$ bit, cioè $36 \times 1024$. Le varianti a 8, 16, 32 o 64 bit escludono i bit di parità. Nella tabella Artix-7 si legge una colonna per dispositivo, confrontando separatamente logica, memoria e DSP.

**Risorse Artix-7 a confronto (p. 13).** Le due colonne BRAM indicano configurazioni alternative della stessa memoria. Ogni dispositivo elencato ha un blocco PCIe e uno XADC.

| Dispositivo | Celle logiche | Slice | RAM distribuita (Kb) | DSP48E1 | BRAM 18/36 Kb | Totale BRAM (Kb) |
|---|---|---|---|---|---|---|
| XC7A12T | 12800 | 2000 | 171 | 40 | 40/20 | 720 |
| XC7A15T | 16640 | 2600 | 200 | 45 | 50/25 | 900 |
| XC7A25T | 23360 | 3650 | 313 | 80 | 90/45 | 1620 |
| XC7A35T | 33280 | 5200 | 400 | 90 | 100/50 | 1800 |
| XC7A50T | 52160 | 8150 | 600 | 120 | 150/75 | 2700 |
| XC7A75T | 75520 | 11800 | 892 | 180 | 210/105 | 3780 |
| XC7A100T | 101440 | 15850 | 1188 | 240 | 270/135 | 4860 |
| XC7A200T | 215360 | 33650 | 2888 | 740 | 730/365 | 13140 |

| Dispositivo | CMT | GTP | Banchi I/O | I/O utente massimi |
|---|---|---|---|---|
| XC7A12T | 3 | 2 | 3 | 150 |
| XC7A15T | 5 | 4 | 5 | 250 |
| XC7A25T | 3 | 4 | 3 | 150 |
| XC7A35T | 5 | 4 | 5 | 250 |
| XC7A50T | 5 | 4 | 5 | 250 |
| XC7A75T | 6 | 8 | 6 | 300 |
| XC7A100T | 6 | 8 | 6 | 300 |
| XC7A200T | 10 | 16 | 10 | 500 |

### Clock, routing e configurazione della scheda · [[Overview FPGA_Xilinx.pdf#page=14|p. 14]]–[[Overview FPGA_Xilinx.pdf#page=17|17]]

Ogni clock management tile comprende MMCM e PLL. Servono a distribuire e trasformare il clock, variando frequenza e fase e riducendo il jitter. La rete globale dispone di 32 linee. Una regione, alta 50 CLB e associata a un banco di 50 I/O, può usarne fino a 12 attraverso le linee orizzontali. Esistono anche alberi regionali e di I/O.

Per i dati, le matrici collegano CLB, DSP, RAM e IOB a segmenti orizzontali e verticali. Il placement decide dove realizzare la funzione, il routing quali segmenti utilizzare. Il **bitstream** carica i latch di configurazione. La dimensione indicata dipende dal modello perché si programma l'intero insieme delle risorse di configurazione.

La FPGA può leggere una memoria non volatile oppure ricevere i dati da processore, DSP o PC, per via seriale o parallela. JTAG sfrutta la catena di boundary scan. I multiplexer selezionano gli ingressi normali durante il funzionamento e quelli seriali durante il test, concatenando i flip-flop come un registro a scorrimento. Le fotografie finali mostrano le schede che ospitano il dispositivo.

![[asdi-l17-overview-p17-fig1.png]]

![[asdi-l17-overview-p17-fig2.png]]

![[asdi-l17-overview-p17-fig3.png]]

![[asdi-l17-overview-p17-fig4.png]]

*Approfondimenti nel wiki: [[risorse-artix]], [[slice-lut]], [[memoria-fpga]], [[clock-configurazione]]*


## Lezione 18 — Vivado — dal progetto RTL al bitstream

*Fonte: VIVADO_System-level design flow.pdf, 7 pagine.*

### Inserimento e analisi del progetto RTL · [[VIVADO_System-level design flow.pdf#page=1|p. 1]]–[[VIVADO_System-level design flow.pdf#page=4|4]]

Per sintetizzare su Artix-7 il corso usa AMD Vivado, con Documentation Navigator (DocNav) come guida. La fase di ingresso può comprendere integrazione di IP, sintesi da C/C++ o Simulink e sviluppo per Linux embedded. Qui si segue il ramo **RTL Development**.

1. In **File → Project → New → RTL Project** crea il progetto che organizza i sorgenti VHDL e i risultati intermedi.
2. Descrivi come cambiano i dati tra registri attraverso porte, mux, addizionatori e moltiplicatori. I Language Template propongono costrutti adatti alla sintesi anche per memorie e registri.
3. In **RTL Analysis** esplora la rete logica. Nello schema RTL segui operandi, selezioni e destinazione dei risultati prima della mappatura sulla tecnologia.

![[asdi-l18-vivado-p3-fig1.png]]

### Sintesi e vincoli XDC · [[VIVADO_System-level design flow.pdf#page=5|p. 5]]–[[VIVADO_System-level design flow.pdf#page=6|6]]

La sintesi riceve RTL e file **XDC**. I vincoli fisici assegnano pin, posizioni assolute o relative di LUT, registri e RAM, e configurazioni del dispositivo. Quelli temporali definiscono le frequenze richieste. Se mancano, per i collegamenti il tool ottimizza lunghezza e congestione senza un obiettivo di periodo.

Il risultato è una **netlist**. Nel technology schematic cerca le LUT, la logica di riporto e gli IOB che realizzano le operazioni viste nello schema RTL. I report stimano area (percentuale di risorse utilizzate), ritardo e potenza. I collegamenti fisici devono ancora essere definiti.

![[asdi-l18-vivado-p5-fig1.png]]

### Implementazione e programmazione · [[VIVADO_System-level design flow.pdf#page=7|p. 7]]

1. **Opt Design** ottimizza la mappatura della rete.
2. **Power Opt Design** può ridurre i consumi tramite clock gating intelligente, anche dopo il placement.
3. **Place Design** assegna ogni cella a un sito fisico considerando percorsi critici, lunghezze e congestione.
4. **Phy Opt** può intervenire sui percorsi a slack negativo, anche dopo il routing.
5. **Route Design** collega le celle posizionate rispettando i vincoli temporali. Si riesaminano le violazioni e si ripete l'ottimizzazione dove necessario.
6. **Write Bitstream** produce il file con cui programmare la FPGA.

*Approfondimenti nel wiki: [[vivado-rtl]], [[vivado-sintesi]], [[vivado-implementazione]]*


## Lezione 19 — Vivado — vincoli e analisi temporale

*Fonte: VIVADO_Timing analysis.pdf, 14 pagine.*

### Vincoli e riferimenti di clock · [[VIVADO_Timing analysis.pdf#page=1|p. 1]]–[[VIVADO_Timing analysis.pdf#page=5|5]]

I vincoli guidano sintesi e implementazione. Alcuni, come il fanout massimo, si esprimono anche nel VHDL. Nel file XDC sono comandi Tcl eseguiti in sequenza. Per ridurre i tempi di percorso il tool tende ad avvicinare i blocchi e limitare il routing. Si specificano nell'ordine clock, porte di I/O, gruppi di clock e attraversamenti di dominio (CDC), infine eccezioni temporali.

- **Primario.** Il clock della scheda entra da `sysclk`, attraversa il buffer di ingresso e quello di clock e arriva ai registri. Definirlo al confine del progetto permette di includere l'intero ritardo di distribuzione e stabilire i rapporti di fase.
- **Virtuale.** Senza una sorgente fisica associata, `create_clock` fornisce un riferimento per modellare ad esempio un dispositivo esterno.
- **Generato.** Deriva da un master clock. Un MMCM o PLL può dividere o moltiplicare la frequenza, cambiare fase o duty cycle oppure invertire il segnale.

![[asdi-l19-vivado-p4-fig1.png]]

### Periodo e ritardi di ingresso e uscita · [[VIVADO_Timing analysis.pdf#page=6|p. 6]]–[[VIVADO_Timing analysis.pdf#page=7|7]]

Chiamando `clock` la porta del progetto, i due comandi della slide sono

```tcl
set_property -dict { PACKAGE_PIN E3 IOSTANDARD LVCMOS33 } [get_ports {clock}];
create_clock -period 10 -waveform {0 5} [get_ports {clock}];
```

La prima riga seleziona la porta e le assegna pin E3 e standard elettrico LVCMOS33. La seconda fissa un periodo di 10 ns, quindi $1/(10 \cdot 10^{-9})=100$ MHz. Salita a 0 e discesa a 5 ns danno 5 ns alti ogni 10, ossia duty cycle del 50%.

Il periodo vincola i percorsi tra elementi sincroni dello stesso dominio. Per ADATA → D di FLOP1 e BUS → D di FLOP4, `set_input_delay` contabilizza il tempo già consumato a monte. Rimane solo il resto del periodo per il percorso interno. Per CDATA → OUT2, `set_output_delay` riserva tempo al dispositivo a valle.

![[asdi-l19-vivado-p7-fig1.png]]

### Setup e hold tra FF1 e FF2 · [[VIVADO_Timing analysis.pdf#page=8|p. 8]]

**Setup, percorso più lento.** FF2 richiede il dato stabile 1 ns prima del fronte successivo.

1. Il fronte di lancio è a 0 ns e quello di cattura a 10 ns. La scadenza è $10-1=9$ ns.
2. FF1 impiega 1 ns a commutare. Logica e collegamenti richiedono altri 6 ns. Il dato arriva dopo $1+6=7$ ns.
3. Il margine di setup è $9-7=2$ ns. Nel modello della figura il periodo minimo è $1+6+1=8$ ns, quindi la frequenza limite è $1/(8\cdot10^{-9})=125$ MHz.

**Hold, percorso più veloce.** Ora conta lo stesso fronte. Il vecchio dato deve restare stabile dopo il campionamento. Se il nuovo dato attraversa troppo rapidamente FF1 e la logica può sovrascriverlo. Perciò Vivado verifica i ritardi minimi per hold e massimi per setup. I 2 ns calcolati sopra misurano il solo margine di setup.

![[asdi-l19-vivado-p8-fig1.png]]

![[asdi-l19-vivado-p8-fig2.png]]

### Report Timing Summary e frequenza massima · [[VIVADO_Timing analysis.pdf#page=9|p. 9]]–[[VIVADO_Timing analysis.pdf#page=11|11]]

Dopo la sintesi i ritardi sono stime. Il routing, cui le slide attribuiscono tipicamente il 45–65% del totale, diventa noto dopo l'implementazione. Nel pannello **Report Timing Summary** si scelgono report e dettagli da visualizzare.

Controlla separatamente setup (MAX), hold (MIN) e larghezza degli impulsi richiesta da flip-flop, BRAM e DSP. Per il setup sottrai l'istante di arrivo da quello richiesto. Uno slack negativo indica quanto manca per rispettare il vincolo.

Aumenta progressivamente la frequenza e ripeti l'analisi fino alla comparsa di una violazione. Nel caso intra-clock, dal peggior slack di setup WNS si stima $T_{min}=T-\mathrm{WNS}$, quindi $f_{max} = 1/T_{min}$. Sottrarre un valore negativo allunga il periodo necessario. Con i valori del percorso precedente, se fosse il peggiore, si ritroverebbe $10-2=8$ ns.

**Lettura del Design Timing Summary di p. 10.**

| Controllo | Margine peggiore | Somma dei margini negativi | Estremi in violazione / verificati |
|---|---|---|---|
| Setup | WNS 0,066 ns | TNS 0,000 ns | 0 / 46285 |
| Hold | WHS 0,028 ns | THS 0,000 ns | 0 / 46285 |
| Larghezza impulsi | WPWS 3,000 ns | TPWS 0,000 ns | 0 / 15989 |

Tutti i vincoli indicati sono rispettati. Il margine più piccolo riguarda l’hold. Per stimare il periodo minimo si usa invece il margine di setup.

### Misura di un circuito combinatorio · [[VIVADO_Timing analysis.pdf#page=12|p. 12]]–[[VIVADO_Timing analysis.pdf#page=14|14]]

Il sommatore originale riceve A, B e cin e restituisce sum e cout. Manca una coppia di fronti fra cui valutare l'operazione.

1. R_in campiona i due operandi e il riporto entrante. Le sue uscite alimentano l'Adder.
2. Durante il ciclo, la rete combinatoria produce somma e riporto.
3. R_out acquisisce entrambi i risultati. Nello schema i due registri condividono clock, reset ed enable.

Si ottiene così un percorso temporizzabile da R_in a R_out che il tool può ottimizzare in base al periodo richiesto. Per isolare il contributo combinatorio occorre distinguere nel percorso anche i tempi dei registri.

![[asdi-l19-vivado-p14-fig1.png]]

*Approfondimenti nel wiki: [[domini-clock]], [[clock-xdc]], [[setup-hold]], [[report-timing]], [[timing-adder]]*
