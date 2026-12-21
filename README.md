# Simulació IA: la ciutat de nit

Prototip didàctic del projecte **PRJ-SIMIL-IA** (Ajuntament de Mataró · Jordi Bertran).

Explica com funciona un model de llenguatge amb un símil: cada paraula és un edifici, entrenar és construir la ciutat i preguntar és passejar-hi de nit cap al carrer més il·luminat.

## Com obrir-lo

Obre `index.html` amb un navegador que tingui **WebGL** actiu (Chrome, Safari, Firefox o Edge). Cal connexió a internet per carregar la llibreria MapLibre GL JS 4.7.1 des d'unpkg.com.

## Versions

Cada versió és un commit. Per veure'n una: `git checkout <commit>`.

| Versió | Commit | Canvis principals |
|---|---|---|
| v0.21 | [894eeb0](../../commit/894eeb0) | La pregunta i la recepta dominant mantenen el tema (memòria de recepta), perquè la resposta no es dilueixi |
| v0.22 | [3c63533](../../commit/3c63533) | Redisseny de les pestanyes 1 i 2 en apartats plegables |
| v0.23 | [cc8a69b](../../commit/cc8a69b) | Diagnòstic de càrrega: si falla MapLibre o WebGL, el requadre d'estat ho diu |
| v0.24 | [f12f032](../../commit/f12f032) | Mapa ampliable a tota la pantalla amb controls flotants; càmera de la inferència: Conjunt (no gira), Segueix o Fixa |
| v0.25 | [5adf957](../../commit/5adf957) | Mòbil: el títol ja no queda tapat (botons del mapa com a icones) i s'amaga la barra buida; a De nit, el carrer cap a la paraula triada en groc intens i la resta de candidates amb un traç suau |
| v0.26 | [1511d45](../../commit/1511d45) | Botó de configuració (aspecte de nit o de dia, perspectiva, versió amb data i hora); requadres de la frase més marcats; al mòbil, els botons de cada apartat en una sola fila |
| v0.27 | [4dec623](../../commit/4dec623) | Mòbil: el títol es manté amb el mapa ampliat; botons amb text curt, cadascun en una sola línia; barra del mapa ampliat més compacta |
| v0.28 | [541734e](../../commit/541734e) | Mòbil: el mapa ampliat queda fix a la pantalla (capçalera sempre visible), botó «Surt» a la barra i el requadre de carrers il·luminats ja no se solapa amb la barra |
| v0.29 | [3d5bacd](../../commit/3d5bacd) | Icones superiors del mateix color i centrades; cada botó porta una icona que indica què fa; al mòbil, la barra del mapa ampliat en dues files (pestanyes a dalt, botons a sota) i cap botó tallat |
| v0.30 | [645a1e0](../../commit/645a1e0) | Actualització automàtica: en obrir-se o tornar a primer pla, la pàgina comprova si GitHub ja serveix una versió més nova i, si n'hi ha, la carrega sola (evita la còpia guardada del mòbil) |
| v0.31 | Mòbil: mapa fix a dalt i només fa scroll el text; botonera de cada pestanya enganxada a la pestanya; caixes d'explicació amb estructura; les paraules cauen sobre els maons en triar un tema; a De nit, paraules per fases (context, candidates, triada) |
| v0.32 | Els carrers candidats es dibuixen primer en gris i després passen al groc o taronja; línies i fanals més prims |
| v0.33 | Carrers candidats en gris i molt fins; només el de la paraula més probable en taronja puntejat; la pestanya «De nit» passa a dir-se «Inferència» i surt bloquejada fins que la ciutat està entrenada; botons «Una paraula» (un procés d'inferència sencer) i «Tota la frase» |
| v0.34 | Tema nou «Tràmits de Mataró (100.000 paraules)»: ordenances fiscals 2026, web de tributs i pàgines d'atenció ciutadana de mataro.cat; afinament amb la guia «T'ho posem fàcil» de subvencions; ciutats grans amb menys fotogrames per passada perquè el mòbil no s'encalli |
| v0.35 | El tema «Tràmits de Mataró» queda amagat (el text continua a la pàgina i al corpus, però no surt a la llista de temes) |
| v0.36 | Pestanya «El context» nova sobre la ciutat entrenada: context escrit, d'exemple o dictat amb el micròfon (les paraules cauen en blau sobre el seu edifici; les desconegudes surten «fora de la ciutat»), sis normes per a la resposta, resposta amb context i sense amb els mateixos daus i barres comparades; l'exemple del futbol passa a ser un exemple guiat plegable |
| v0.37 | Pestanya «4 · Rodets» a pantalla completa, sense mapa, amb el mateix model entrenat (sense reentrenar): context actual, tres candidats amb probabilitat, pas a pas o tota la frase, tria «sempre el primer» o ponderada entre els tres amb temperatura, i dues proves (canvia el context; canvia el corpus). Botó «Prova el model» a Entrenar |
| v0.38 | A «Rodets», la finestra de context en tres blocs: el que hi afegeixes tu (escrit, dictat, idees i normes, amb interruptor), la pregunta i el que ha dit el model; sota cada rodet, la probabilitat sense el teu bloc; i la resposta amb i sense el teu bloc, amb els mateixos daus |
| v0.39 | A «Rodets», exemples preparats per a cada tema (context i pregunta) que es responen sols; les paraules de la resposta que venen del teu context surten en blau |
| v0.40 | Panell lateral de configuració: tots els paràmetres del model (finestra de context, paraules seguides que reconeix, manera de triar, temperatura, frases, límit de paraules, pes de la pregunta, força del context, evita repetir-se) i del mapa (aspecte, perspectiva, càmera, llegenda), amb explicació de cada un i on es nota. Inferència, El context i Rodets ja no porten ajustos: només un resum amb el botó «Canvia'ls» |

## Contingut

- `index.html`: el prototip, en un sol fitxer.
- `docs/`: documents del projecte exportats del Drive (Ecosistema/Projectes/PRJ-SIMIL-IA).
- `corpus/`: els textos d'entrenament i d'afinament que porta el prototip.

El Drive continua sent la referència dels documents; aquí se'n guarda una còpia en Markdown.
