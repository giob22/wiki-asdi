---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["8-Il livello microarchitetturale - MIC1.pdf#page=7", "8-Il livello microarchitetturale - MIC1.pdf#page=8", "8-Il livello microarchitetturale - MIC1.pdf#page=9", "8-Il livello microarchitetturale - MIC1.pdf#page=10"]
---

# Invocazione e ritorno di un metodo

## Definizione · [[8-Il livello microarchitetturale - MIC1.pdf#page=7|p. 7]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=10|10]]

Seguire OBJREF, nuovo LV, link pointer, salvataggio e ripristino.

## Spiegazione · [[8-Il livello microarchitetturale - MIC1.pdf#page=7|p. 7]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=10|10]]

Il chiamante pone OBJREF e parametri sullo stack; INVOKEVIRTUAL ha come operando un offset in constant pool che individua l'indirizzo del metodo. L'header del metodo contiene due byte per il numero dei parametri incluso OBJREF e due per la dimensione dell'area locale.

La sequenza descritta nelle slide: trova l'indirizzo del metodo, identifica OBJREF e la base del nuovo LV dai parametri, calcola l'indirizzo per salvare il PC del chiamante (link pointer), memorizza quel puntatore al posto di OBJREF, salva vecchio PC e LV e inizializza PC alla prima istruzione utile.
IRETURN: legge link pointer da LV, recupera PC e LV salvati, trasferisce il valore in cima allo stack nella posizione di OBJREF, pone SP lì e ripristina i registri del chiamante. Il frame del chiamato è logicamente rimosso.

![[asdi-l15-8-il-p7.jpg]]

![[asdi-l15-8-il-p9.jpg]]

![[asdi-l15-8-il-p10.jpg]]

### Verifica degli indirizzi nella figura di INVOKEVIRTUAL · [[8-Il livello microarchitetturale - MIC1.pdf#page=7|p. 7]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=10|10]]

Nell'esempio il chiamante impila OBJREF e poi tre parametri. SP punta al parametro 3. Percorrendo la pila a ritroso si incontrano il parametro 2 a SP−1, il parametro 1 a SP−2 e OBJREF a SP−3. L'intestazione conta anche OBJREF e indica dunque quattro parole.

> ⚠️ Contraddizione: la formula LV = SP−#params, applicata con quattro parole e con SP sulla cima occupata come in figura, porta a SP−4, una posizione sotto OBJREF. Per la figura la relazione è LV = SP−(#params−1). La formula stampata varrebbe con SP sulla prima posizione libera oppure escludendo OBJREF dal conteggio.

Chiamando L la base del nuovo frame e d la dimensione indicata per la sua area locale, il link pointer è L + d. La parola in L, prima occupata da OBJREF, contiene ora questo indirizzo. In L + d si salva il PC del chiamante e in L + d + 1 il suo LV. Il nuovo SP indica quest'ultima parola. Per trovare il primo opcode si superano i quattro byte dell'intestazione nella method area.

Al ritorno occorre leggere il puntatore prima di sovrascriverlo con il risultato. IRETURN recupera i due valori salvati, lascia la parola restituita in L e porta SP su L. Il chiamante ritrova così un unico valore al posto di OBJREF e dei tre parametri.

![[asdi-l15-8-il-p8.jpg]]

## Perché importa

ISA stack-based, metodo e memoria, datapath MIC-1, microistruzioni, salto e microcodice IADD.

## Connessioni

- [[ijvm-memoria-stack]] — argomento precedente.
- [[mic1-datapath-alu]] — argomento successivo.
- [[mic1-ijvm-lezione]] — contesto della lezione.

## Fonti · [[8-Il livello microarchitetturale - MIC1.pdf#page=7|p. 7]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=10|10]]

- [[mic1-ijvm-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
