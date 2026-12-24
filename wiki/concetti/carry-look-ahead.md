---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["5-Macchine aritmetiche_6CFU_v2.pdf#page=20", "5-Macchine aritmetiche_6CFU_v2.pdf#page=21", "5-Macchine aritmetiche_6CFU_v2.pdf#page=22", "5-Macchine aritmetiche_6CFU_v2.pdf#page=23", "5-Macchine aritmetiche_6CFU_v2.pdf#page=24", "5-Macchine aritmetiche_6CFU_v2.pdf#page=25"]
---

# Carry look-ahead

## Definizione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=20|p. 20]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=25|25]]

Valutare i riporti in parallelo tramite generate e propagate.

## Spiegazione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=20|p. 20]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=25|25]]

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

### Dalla propagazione OR alla propagazione XOR · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=22|p. 22]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=25|25]]

Il caso da controllare è quello in cui entrambi gli ingressi valgono 1. OR restituisce 1 e XOR restituisce 0, ma G vale già 1. Il riporto uscente vale quindi 1 in entrambi i circuiti. Sulle altre tre combinazioni OR e XOR coincidono. Si può perciò riusare il propagate XOR anche per la somma.

Per quattro bit, con le porte a più ingressi del modello delle slide, il primo livello produce P e G in Δ. Le AND dei prodotti e la OR che li raccoglie richiedono altri 2Δ. A questo punto i riporti sono pronti. Il circuito originale usa ancora 2Δ per il full adder, quello ottimizzato solo Δ per combinare P con il riporto. I totali sono 5Δ e 4Δ.

> ⚠️ Contraddizione: nei due schemi la coppia più a destra è etichettata P0, G1. Poiché proviene da x0 e y0, la generazione corrispondente è G0.

![[asdi-l10-5-macchine-p25-fig1.png]]

## Perché importa

Sommatori RCA, CLA, carry-select e carry-save; moltiplicatori paralleli e sequenziali, Robertson e Booth.

## Connessioni

- [[ripple-carry-e-sottrattore]] — argomento precedente.
- [[carry-select]] — argomento successivo.
- [[macchine-aritmetiche-lezione]] — contesto della lezione.

## Fonti · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=20|p. 20]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=25|25]]

- [[macchine-aritmetiche-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
