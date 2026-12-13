# La ciutat de nit: un símil per entendre com funciona la IA

Versió 0.2 — 12/12/2026. Canvi respecte la v0.1: l'exemple de la votació de l'OTAN se substitueix pel de la Gioconda (decisió de Jordi: l'anterior era massa polític).

> Aquest símil no és una descripció exacta de la realitat. Serveix per entendre la idea; al final hi ha una taula per a qui vulgui saber a què correspon cada peça.

---

## 1\. La ciutat

Imagina una ciutat enorme. Cada casa és una paraula (o un tros de paraula: el que els tècnics anomenen *token*). Hi ha desenes de milers de cases.

Les cases no estan posades de qualsevol manera. Les que tenen significats semblants viuen al mateix barri: «gat», «gos» i «cavall» són veïns; «euro», «préstec» i «hipoteca» viuen en un altre barri; «córrer», «saltar» i «nedar», en un altre.

Entre les cases hi ha carrers. N'hi ha d'estrets, que gairebé ningú fa servir, i grans avingudes, molt transitades. Una avinguda vol dir que, en el llenguatge, és molt habitual passar d'una paraula a l'altra: de «bon» a «dia», de «el gat» a «beu».

**La ciutat és el model.** Tot el que «sap» el model és la forma de la ciutat: on és cada casa i com són els carrers. No hi ha cap biblioteca amagada amb els textos originals.

---

## 2\. Com es construeix la ciutat (l'entrenament)

Al principi la ciutat és un caos: les cases estan repartides a l'atzar i els carrers tenen amples aleatoris.

Llavors comença l'obra. Se li dona al model una frase amb l'última paraula tapada:

> «El gat beu \_\_\_»

El model mira quins carrers surten i tria. Al principi s'equivoca: potser diu «cotxe». Aleshores se li ensenya la resposta correcta, «llet», i l'equip d'obres fa petits retocs:

- eixampla una mica el carrer que porta a «llet»;  
- estreny els carrers que portaven a respostes equivocades;  
- acosta una mica algunes cases que haurien d'estar a prop.

Cada retoc és minúscul. Però es repeteix milers de milions de vegades, amb tota mena de textos: llibres, articles, converses, codi...

I passa una cosa curiosa: **ningú dibuixa els barris.** Surten sols, de tant corregir errors. El barri dels animals o el dels diners no l'ha planificat ningú; és el resultat de milions de petites correccions.

Construir la ciutat és molt car i molt lent: es fa una vegada, amb ordinadors enormes, durant setmanes o mesos.

---

## 3\. La ciutat de nit (l'atenció)

Ara ve el més important. La ciutat ja està acabada i **els carrers ja no canvien.** Però és de nit.

Als carrers hi ha fanals. Quan arribes a la ciutat amb una frase, les paraules d'aquella frase encenen fanals. No s'encenen tots: cada paraula del recorregut encén els fanals dels carrers que hi tenen relació.

Exemple amb la paraula «banc»:

- Si a la frase hi ha «diners» o «préstec», s'il·luminen els carrers que van cap al banc on es guarden diners.  
- Si hi ha «parc» o «seure», s'il·luminen els carrers que van cap al banc per seure.

La casa «banc» és la mateixa. El que canvia és la llum. **El context no canvia la ciutat: canvia com es veu.**

Detall important: **les llums són als carrers, no a les cases.** Les cases que ja has visitat són les que decideixen quins fanals s'encenen.

---

## 4\. Les capes: la llum s'afina

Els fanals no s'encenen tots de cop i ja està. La il·luminació es fa en diverses passades, una darrere l'altra.

- A les primeres passades, la llum respon a coses senzilles: la gramàtica, quina paraula va amb quina.  
- A les passades del mig, al significat de cada paraula dins la frase.  
- A les últimes, al sentit global: de què va la pregunta, què s'espera com a resposta.

Cada passada ajusta la llum de l'anterior. Al final, un carrer brilla clarament més que els altres.

Els models grans fan desenes de passades.

---

## 5\. Com es recorre la ciutat (la inferència)

Quan fas una pregunta, el model no construeix res: només passeja per la ciutat ja feta.

1. Les paraules de la teva pregunta són les primeres cases del recorregut.  
2. Aquestes cases encenen fanals; les passades afinen la llum.  
3. El model mira quin carrer brilla més i hi va. Arriba a una casa nova: la paraula següent de la resposta.  
4. Aquesta casa s'afegeix al recorregut, que ara és més llarg, i la llum es recalcula.  
5. I torna a començar. Casa a casa, paraula a paraula, es va escrivint la resposta.

Normalment el model tria el carrer més il·luminat. De vegades en tria un de força il·luminat però no el que més, perquè les respostes no siguin sempre idèntiques i sonin més naturals.

**Per això el model no aprèn mentre el fas servir:** passeja per carrers que ja existeixen. Per canviar els carrers caldria tornar a obrir les obres (tornar a entrenar).

---

## 6\. Exemple: qui va pintar la Gioconda?

Pregunta: *«Qui va pintar la Gioconda?»*

- «pintar» encén fanals cap al barri dels pintors; «Gioconda» encén fanals cap al barri del Renaixement i dels museos.  
- Hi ha un carrer cap a la casa «Leonardo» on les dues paraules hi encenen llum alhora. És el que més brilla.  
- El model va a «Leonardo». Ara el recorregut és més llarg, la llum es recalcula, i des de «Leonardo» el carrer més il·luminat porta a «da Vinci».

El model no ha buscat la dada en cap arxiu. Simplement ha seguit la llum.

---

## 7\. Quan la llum enganya: les al·lucinacions

Pregunta: *«Qui va guanyar la lliga l'any 2025?»*, a un model construït abans del 2025\.

A la ciutat no hi ha cap carrer que porti a la resposta real: aquella informació no existia quan es va construir. Però **sempre hi ha algun carrer més il·luminat que els altres.** Potser el que porta a l'equip que acostuma a guanyar. El model hi va igual de decidit.

Això és una al·lucinació. El model no menteix: segueix la llum, com sempre. El problema és que la llum no sap si el carrer porta a la veritat.

Lliçó pràctica: **que una resposta soni segura no vol dir que sigui certa.**

---

## 8\. Resum en una frase

> Entrenar és construir la ciutat; preguntar és passejar-hi de nit, anant sempre cap al carrer més il·luminat.

---

## Annex: a què correspon cada peça (per a qui vulgui anar més enllà)

| Símil | Realitat tècnica |
| :---- | :---- |
| Ciutat | Model de llenguatge entrenat |
| Casa | Token |
| Posició de la casa / barri | Embedding (vector de significat) |
| Carrers i el seu ample | Pesos del model (paràmetres) |
| Obres de construcció | Entrenament (ajust dels pesos corregint errors) |
| Fanals que s'encenen segons el recorregut | Mecanisme d'atenció (context) |
| Passades que afinen la llum | Capes del transformer |
| Carrer més il·luminat | Token amb més probabilitat |
| Triar a vegades un carrer no tan il·luminat | Temperatura / mostreig |
| Passejar per la ciutat | Inferència |
| Carrer que brilla però no porta a la veritat | Al·lucinació |

Simplificacions conscients: no es parla del tokenitzador, de la finestra de context ni del detall de com es calculen els pesos de l'atenció. Si cal, es poden afegir com a peces opcionals en una versió posterior.