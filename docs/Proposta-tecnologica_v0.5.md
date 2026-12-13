# PRJ-SIMIL-IA — Proposta tecnològica per implementar el símil

Versió 0.5 — 12/12/2026. Canvi respecte la v0.4: **Jordi vol poder enganxar els seus propis textos perquè el model s'entreni amb ells**; la ciutat es construeix a partir d'aquests textos i el model respon segons el que ha après. Això canvia l'enfocament: ja no és un model gran ja fet, sinó un model petit que s'entrena davant teu. Tecnologia de visualització: **MapLibre GL JS** (mapa 3D). Exemples en català.

## Què volem implementar

1. **Obres**: l'usuari enganxa textos (copiar i enganxar, el que vulgui) i prem «Construir la ciutat». Es veu l'entrenament en directe: les cases apareixen, es mouen i s'agrupen en barris, els carrers s'eixamplen o s'estrenyen a cada passada.  
2. **Ciutat de nit**: un cop construïda, l'usuari escriu l'inici d'una frase i el model la continua anant de casa en casa pel carrer més il·luminat, només amb el que ha après d'aquells textos.

Missatge didàctic clau: **el model només sap el que hi ha als textos que li has donat.** Si li dones contes, respon com un conte; si li dones normativa municipal, respon com una ordenança; si li preguntes una cosa que no hi és, s'inventa el camí (al·lucinació).

## El model: petit i entrenable al navegador

Un model de llenguatge de veritat (tipus GPT) necessita milions de textos i hores de GPU; amb uns quants paràgrafs no aprendria res. Per això es proposen dos nivells:

### Nivell 1 (recomanat per començar) — model de paraules, instantani

- **Carrers (pesos)**: es compta quines paraules venen darrere de quines (model de n-grames, 1–3 paraules de context) amb un suavitzat senzill. L'amplada del carrer és la freqüència de cada pas «paraula A → paraula B». És exactament el «el gat beu → llet» de l'entrenament.  
- **Posició de les cases (barris)**: embeddings de paraula calculats amb la co-ocurrència dins d'una finestra (PPMI \+ reducció de dimensions) o amb un word2vec petit entrenat amb **TensorFlow.js**. Després, **umap-js** les projecta a 2D → coordenades del mapa.  
- **Animació de les obres**: s'entrena per passades sobre el text; a cada passada s'actualitzen posicions i amplades i el mapa ho mostra (`setData` sobre les fonts GeoJSON).  
- **Fanals (context)**: el pes del context recent combina les paraules del recorregut (les més recents pesen més) per il·luminar els carrers candidats.  
- Pro: s'entrena en segons, funciona amb poc text i és totalment transparent.  
- Contra: no és un transformer; les respostes són més «de lloro». Per al símil és perfecte.

### Nivell 2 (opcional) — mini-transformer

- Un transformer minúscul (2 capes, pocs caps d'atenció) entrenat amb **TensorFlow.js** al navegador, a nivell de caràcter o de paraula.  
- Permet mostrar l'atenció de veritat (els fanals) i les capes (passades que afinen la llum).  
- Contra: necessita més text i minuts d'entrenament; amb poc text escriu frases poc coherents (també és didàctic).

## Visualització (MapLibre)

- Estil buit amb fons fosc; cases com a edificis 3D (`fill-extrusion`) amb etiqueta (`symbol`); carrers com a línies amb dues capes per al resplendor (`line-blur`).  
- Il·luminació i animacions amb `setFeatureState`; la càmera vola (`flyTo`) cap a cada casa nova.  
- Coordenades: sortida d'UMAP escalada a un petit quadrat de longitud/latitud fictici, en GeoJSON (`cases`, `carrers`, `barris`).

### Significat de l'alçada dels edificis

- **Alçada base**: com de freqüent és la paraula **en els textos enganxats** (escala logarítmica). Les paraules que més surten als teus textos són gratacels.  
- **Alçada dinàmica**: a cada pas, les candidates creixen segons la probabilitat de ser la paraula següent; guanya la més alta. Si hi ha diverses d'alçada semblant, el model dubta (es veu clarament en les al·lucinacions).  
- Llegenda a la pantalla.

## Flux de la pàgina

1. Caixa de text gran: «Enganxa aquí els textos per entrenar el model». Opció de carregar textos d'exemple en català.  
2. Botó «Construir la ciutat» → animació de les obres (barra de progrés per passades).  
3. Mode nit: camp «Comença una frase...», botons «pas següent» / «automàtic», lliscador de temperatura.  
4. Opcional: botó «Afegir més textos» per veure com la ciutat creix i canvia (reentrenar).

## Arquitectura

- Una sola pàgina HTML \+ JavaScript; tot corre al navegador (cap dada surt de l'ordinador, cap servidor ni clau).  
- Llibreries (CDN): MapLibre GL JS, umap-js, i TensorFlow.js només si es fa word2vec o el nivell 2\.  
- Tokenització senzilla per paraules en català (minúscules, signes de puntuació a part, apòstrofs: «l'», «d'»).  
- Límits: unes desenes de milers de paraules de text i les 300–800 paraules més freqüents com a cases (la resta, agrupades o ocultes) perquè el mapa es llegeixi.

## Fases

1. **Fase 1**: nivell 1 \+ MapLibre \+ textos enganxats \+ exemples en català (gat/llet, banc, Gioconda, al·lucinació).  
2. **Fase 2**: millores visuals (animació de les obres, llegendes, barris amb nom automàtic per la paraula més alta).  
3. **Fase 3 (opcional)**: mini-transformer (nivell 2\) per mostrar atenció i capes reals; integració Angular.

## Riscos

- Amb poc text el model repetirà frases senceres dels textos: s'ha d'explicar com a part del símil (la ciutat només té els carrers que li has construït).  
- El mapa es pot atapeir: limitar cases i jugar amb el zoom.  
- UMAP és aleatori: fixar la llavor perquè la ciutat surti igual amb els mateixos textos.

## Decisions pendents (Jordi)

- Començar amb el nivell 1 (model de paraules, instantani)? (recomanat)  
- Confirmar el significat de l'alçada (freqüència \+ probabilitat).  
- On s'ha de veure: pàgina compartible, curs o component Angular.