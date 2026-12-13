# PRJ-SIMIL-IA — Símil de la ciutat de nit per explicar la IA

Especificació inicial acordada en conversa de veu amb Claude el 12/12/2026. Versió 0.2: l'exemple de l'OTAN se substitueix pel de la Gioconda (massa polític, decisió de Jordi).

## Objectiu

Un símil senzill (no cal que sigui fidel a la realitat) per entendre i explicar com funciona un model de llenguatge: entrenament i inferència. Projecte a part, no dins del curs d'IA per a programadors.

## El símil acordat

- **Ciutat**: el model ja entrenat.  
- **Cases**: els tokens (paraules). Les de significat semblant viuen al mateix barri.  
- **Carrers**: els pesos. Els construeix l'entrenament i, un cop fet, no canvien. N'hi ha de més amples (avingudes) i de més estrets.  
- **Ciutat de nit i fanals**: segons el recorregut que portes, s'encenen uns fanals o uns altres als carrers. Les llums són als carrers, no a les cases; les cases del recorregut decideixen quins fanals s'encenen. És l'atenció / el context.  
- **Capes**: passades successives en què la il·luminació es va afinant.  
- **Decisió**: el model va pel carrer més il·luminat (de vegades per un altre, per no ser sempre igual).

## Entrenament (construir la ciutat)

Al principi les cases són a l'atzar i els carrers tenen amples aleatoris. Es dona una frase amb l'última paraula tapada («el gat beu...»), el model s'equivoca, es veu la resposta correcta («llet») i es fan petits retocs. Milers de milions de vegades. Els barris surten sols.

## Inferència (recórrer la ciutat)

La ciutat queda fixa. Es parteix del text, es miren quins carrers s'il·luminen, s'agafa el més il·luminat, s'afegeix la casa al recorregut i es torna a començar. Per això el model no aprèn mentre l'uses.

## Exemples

- «Qui va pintar la Gioconda?» → «pintar» i «Gioconda» encenen fanals; el carrer cap a «Leonardo» és el que més brilla perquè totes dues hi encenen llum; des d'allà, «da Vinci».  
- Al·lucinació: si no hi ha cap carrer bo (dades posteriors a l'entrenament), sempre n'hi ha algun de més il·luminat i el model el segueix igual de segur.

## Decisions

- Simplicitat per sobre de precisió: no afegir tokenitzador, finestra de context ni temperatura com a peces pròpies.  
- Fanals en lloc de «carrers que s'eixamplen», perquè s'entén millor.  
- Evitar exemples polítics.