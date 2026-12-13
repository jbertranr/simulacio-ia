# PRJ-SIMIL-IA — Proposta: el context canvia la predicció (exemple de la Lliga)

Versió 0.1 — 13/12/2026. Resposta a l'encàrrec 011 del full d'intercanvi (Xatot). Proposta de Claude, pendent de decisió de Jordi. No s'ha tocat cap prototip.

## Què es demana

Comparar dues preguntes que només canvien en la temporada:

- «Temporada 2022–23: qui va guanyar la Lliga espanyola?» → sortida més probable: Barcelona.  
- «Temporada 2023–24: qui va guanyar la Lliga espanyola?» → sortida més probable: Real Madrid.

Dades comprovades: el Barcelona va guanyar la Lliga 2022–23 i el Reial Madrid la 2023–24.

En acabar la pregunta s'encenen els fanals de tots els tokens de la frase, els que no hi intervenen queden ocults, la temporada brilla com a pista decisiva, i surten dues sortides candidates amb barres il·lustratives (no mesurades) que s'inverteixen en canviar la temporada.

## Què fa avui el prototip (v0.7) i per què no n'hi ha prou

Revisat el codi de SIMIL-IA\_Prototip-ciutat-de-nit\_v0.7.html:

1. La ciutat es construeix amb els textos que enganxa l'usuari (per defecte, receptes). No hi ha cap casa «Barcelona», «Madrid» ni «temporada»: l'exemple no es pot fer amb el model entrenat.  
2. La predicció (funció dist) es basa sobretot en les dues darreres paraules (trigrames i bigrames) i només una mica en les 10 darreres paraules de contingut. Amb la pregunta acabada en «espanyola ?», la temporada, que és al principi, gairebé no pesaria: el model no invertiria la sortida de manera fiable.  
3. Els fanals (buildLines) només surten de la darrera paraula cap als candidats. L'encàrrec demana el contrari: llum des de tota la frase.  
4. El filtre de cases implicades (involved) ja amaga les que no hi intervenen abans de generar: això es pot aprofitar.

Conclusió: no s'ha de forçar el model de receptes. Cal un «exemple guiat» amb dades preparades, separat de l'entrenament.

## Proposta

### 1\. Nou mode «Exemple guiat: el context mana»

Un botó al panell de la dreta (pestanya Inferència) que carrega una mini-ciutat fixa, sense entrenar, amb:

- Cases (tokens): Temporada, 2022, –, 23, 2023, 24, :, qui, va, guanyar, la, Lliga, espanyola, ?, i dues destinacions: Barcelona i Real Madrid.  
- Barris: temporades (2022, 23, 2023, 24), futbol (Lliga, guanyar, Barcelona, Real Madrid), paraules de pregunta (qui, va, la, ?).  
- Mateixos carrers per a les dues preguntes: la ciutat (els pesos) no canvia; només canvia quin fanal s'encén.

Nota per al text: els clubs són etiquetes de camins candidats, no necessàriament un sol token («Real Madrid» poden ser dos tokens o més).

### 2\. Seqüència pas a pas

1. Es mostra la pregunta 2022–23. Cada token s'encén en entrar (la casa es marca com a recorregut).  
2. En arribar a «?», s'encenen a la vegada els fanals dels carrers que surten de TOTES les cases de la frase cap a les dues candidates. Les cases que no hi intervenen queden fosques.  
3. La temporada (2022–23) té els fanals més intensos i una aurèola: és la pista decisiva. Les altres paraules hi aporten llum més tènue (la pregunta parla de la Lliga i de guanyar, però no diu qui).  
4. Dues barres: Barcelona 78 %, Real Madrid 22 % (il·lustratives). Etiqueta visible: «Valors il·lustratius, no mesurats».  
5. Botó «Canvia només la temporada»: el text passa a 2023–24 amb una transició; els carrers no es mouen, però els fanals de 2023–24 s'encenen i els de 2022–23 s'apaguen; les barres s'inverteixen (Real Madrid 78 %, Barcelona 22 %).  
6. Pas final «el model continua»: tria el carrer més il·luminat, la casa triada s'afegeix al recorregut i es veu que el següent pas ja la té en compte (el token generat entra al context). Per exemple, després de «Real» el carrer cap a «Madrid» queda gairebé tot sol encès.

### 3\. Missatge didàctic (textos del panell)

- «El model no mira només l'última paraula: mira tota la frase. Cada paraula de la pregunta encén fanals.»  
- «Aquí la temporada és la pista que decideix. La resta de la frase és igual en les dues preguntes.»  
- «La ciutat no ha canviat: els carrers són els mateixos. El que canvia és quins fanals s'encenen.»  
- «Cada paraula que el model diu passa a formar part del recorregut i encén fanals per al pas següent.»

### 4\. Canvis tècnics (mínims i separats)

- Dades fixes de l'exemple dins del mateix HTML (un objecte EXEMPLE\_LLIGA): posicions de cases, carrers i intensitats de fanal per a cada variant.  
- Funció nova per encendre fanals des de diverses cases a la vegada (variant de buildLines amb una llista d'orígens i intensitats); el mode actual no canvia.  
- Reutilitzar involved() per amagar les cases que no hi intervenen.  
- Les barres reutilitzen showCands() amb les dues candidates i la nota «il·lustratiu».  
- Res del mode d'entrenament amb textos propis canvia.

### 5\. Alternatives valorades

- Entrenar el model petit amb frases sobre la Lliga: descartat, amb tan poques dades i un model de trigrames la inversió no seria fiable i podria sortir al revés en directe.  
- Fer-ho només al document del símil (sense prototip): possible com a pas previ, però l'encàrrec demana veure-ho a la simulació.

## Què cal per fer-ho

- Sí de Jordi al projecte Claude: és un canvi sobre el prototip existent (nova versió v0.8, la v0.7 quedaria \_OBSOLET, sense esborrar res).  
- Opcional: que Jordi digui si vol els percentatges 78/22 o uns altres, i si l'exemple ha de quedar també al document del símil (SIMIL-IA\_Simil-ciutat-de-nit\_v0.2, nova versió v0.3).