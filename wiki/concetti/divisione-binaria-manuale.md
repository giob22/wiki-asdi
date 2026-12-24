---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["5-Macchine aritmetiche_9CFU.pdf#page=93", "5-Macchine aritmetiche_9CFU.pdf#page=94", "5-Macchine aritmetiche_9CFU.pdf#page=95", "5-Macchine aritmetiche_9CFU.pdf#page=96", "5-Macchine aritmetiche_9CFU.pdf#page=97", "5-Macchine aritmetiche_9CFU.pdf#page=98", "5-Macchine aritmetiche_9CFU.pdf#page=99", "5-Macchine aritmetiche_9CFU.pdf#page=100"]
---

# Divisione binaria: algoritmo manuale e shift alternativo

## Definizione · [[5-Macchine aritmetiche_9CFU.pdf#page=93|p. 93]]–[[5-Macchine aritmetiche_9CFU.pdf#page=100|100]]

Calcolare quoziente e resto dai bit più significativi.

## Spiegazione · [[5-Macchine aritmetiche_9CFU.pdf#page=93|p. 93]]–[[5-Macchine aritmetiche_9CFU.pdf#page=100|100]]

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

### Allineamento del divisore e bit abbassato · [[5-Macchine aritmetiche_9CFU.pdf#page=96|p. 96]]–[[5-Macchine aritmetiche_9CFU.pdf#page=100|100]]

Per 123 e 10 le lunghezze effettive sono 7 e 4. Si parte quindi con tre posizioni di scarto. Nella formula della procedura manuale il divisore che viene dimezzato è quello **già allineato**. Il valore iniziale è 10 × 8 = 80, poi 40, 20 e 10.

Con il divisore fisso la coppia A.Q scorre invece a sinistra. Se A è il solo resto intero e b il bit che entra da Q, il valore da provare è 2A + b. La scrittura compatta 2R della figura rappresenta lo spostamento del dividendo parziale con i bit ancora da consumare. Omettere b usando il solo registro A cambierebbe il risultato degli ultimi due passi di 67 diviso 9.

## Perché importa

Variante del programma 9 CFU: sommatori seriali, contatori paralleli e divisione restoring/non-restoring; gli argomenti comuni sono già sviluppati nella lezione precedente.

## Connessioni

- [[moltiplicatori-signed-richiami]] — argomento precedente.
- [[restoring-non-restoring]] — argomento successivo.
- [[macchine-aritmetiche-9cfu-lezione]] — contesto della lezione.

## Fonti · [[5-Macchine aritmetiche_9CFU.pdf#page=93|p. 93]]–[[5-Macchine aritmetiche_9CFU.pdf#page=100|100]]

- [[macchine-aritmetiche-9cfu-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
