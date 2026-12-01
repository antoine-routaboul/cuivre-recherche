# Les chocs d'offre minière annoncent-ils le prix du cuivre ? Étude préalable

*Version du 1er décembre 2026. Ce document n'est pas encore un test : il ne contient aucun résultat.
Il sert à choisir la question à pré-enregistrer, à vérifier les données disponibles et à calculer à
l'avance ce qu'un test pourrait détecter. Mêmes règles que Strate : aucun chiffre sans IC 90 %, n et
source ; les résultats négatifs sont publiés ; une moitié des données reste à l'écart jusqu'au test
final.*

Toutes les pages citées ont été consultées le 1er décembre 2026. **NV** signifie « non vérifié » :
l'information vient d'un extrait de recherche ou de la presse, pas de la page de la source elle-même.
Seul fichier téléchargé : le CSV FRED PCOPPUSDM (12 Ko), pour mesurer la volatilité mensuelle (§3).

---

## 0. En bref

- **Deux questions réfutables** sont possibles : (a) une étude d'événements sur les arrêts des grandes
  mines de cuivre ; (b) la surprise de production mensuelle Chili + Pérou face au rendement du prix à
  1–3 mois.
- **Les prix sont gratuits et réutilisables** pour les deux questions :
  - en quotidien, la série « Cobre refinado BML » de la Banque centrale du Chili ;
  - en mensuel, le FMI (via FRED) et la Banque mondiale.
- **Ce qui est payant** : l'historique des stocks LME, les TC/RC et le cours LME officiel sous licence.
- **(b) est très probablement sous-puissante.** Il y a 50 à 150 mois par moitié selon la profondeur
  réelle de la série chilienne. On ne détecte alors qu'une corrélation d'au moins 0,20 à 0,35. C'est
  bien plus que ce que la littérature laisse attendre de chiffres de production publiés avec 4 à
  7 semaines de retard.
- **(a) peut détecter des effets de l'ordre de ceux publiés.** Fernández et al. (2023) trouvent environ
  +2 % sur 5 jours autour des grèves chiliennes, et environ +5 % pour les grandes mines. Il faut pour
  cela au moins 30 événements par moitié.
- **Recommandation : pré-enregistrer (a)**, avec :
  - la date de la première information publique comme jour J0 ;
  - le rendement cumulé de J+1 à J+5 comme critère principal ;
  - le profil complet jusqu'à J+20 en critères secondaires déclarés.
- **Règle d'arrêt** : si le catalogue d'événements, construit sans regarder les prix, compte moins de
  40 épisodes indépendants, on ne lance pas le test de confirmation. Le projet devient alors un
  catalogue descriptif publié comme tel.

---

## 1. Les deux questions candidates

### (a) Étude d'événements : arrêts des grandes mines et prix à J+1 … J+20

**Question.** Quand une grande mine de cuivre est touchée par une grève, un accident, un blocage ou un
arrêt imposé, le prix du cuivre monte-t-il dans les jours qui suivent la première information publique ?
La hausse est-elle plus forte quand la part de l'offre mondiale touchée est plus grande ?

**Définitions à figer au pré-enregistrement**

- **Univers.** Les mines dont la production annuelle dépasse 0,75 % de la production minière mondiale.
  - La référence mondiale est de 23 000 kt en 2025 (USGS, *Mineral Commodity Summaries 2026*, copper,
    https://pubs.usgs.gov/periodicals/mcs2026/mcs2026-copper.pdf, PDF non lu directement : NV).
  - Les parts sont données dans le tableau 1.
- **Événement.** Une grève, un accident grave, un blocage, un glissement de terrain, un arrêt
  administratif ou une force majeure qui interrompt ou réduit la production. L'information doit être
  datée par une source primaire : communiqué ou dépôt du propriétaire, ou dépêche.
  - Deux événements sur la même mine à moins de 20 jours de bourse forment un seul **épisode**.
  - Deux épisodes de mines différentes dont les fenêtres se chevauchent sont gardés, mais marqués. Ils
    sont exclus dans une variante de robustesse.
- **J0** : le premier jour de cotation LME où l'information pouvait être intégrée au prix. Si la
  première source est datée après la clôture, J0 est le jour de cotation suivant.
- **Rendement anormal.** Le rendement logarithmique quotidien du cuivre, moins son rendement moyen sur
  [J−250 ; J−30]. C'est un modèle à moyenne constante.
  - Robustesse : un modèle avec le dollar large (FRED DTWEXBGS) comme facteur.
- **Critère principal.** La moyenne du rendement anormal cumulé (RAC) sur [J+1 ; J+5], pour les
  épisodes dont la part touchée est d'au moins 1 %.
  - Hypothèse : RAC > 0. Elle est réfutée si l'IC 90 % contient 0 **et** si sa borne haute est sous
    +2 % (effet publié exclu).
- **Critères secondaires déclarés** :
  - RAC [J0 ; J+1] (réaction immédiate) ;
  - RAC [J+1 ; J+20] (dérive) ;
  - pente du RAC [J+1 ; J+5] sur la part de l'offre touchée (effet dose) ;
  - profil jour par jour de J−5 à J+20 (le pré-événement sert de contrôle).
- **Placebos** :
  - les mêmes fenêtres à des dates tirées au hasard, en même nombre et dans les mêmes années ;
  - les mêmes types d'événements sur des mines d'or ou de zinc de taille comparable, qui ne devraient
    pas toucher le cuivre.
- **Moitié tenue à l'écart.** Les épisodes sont répartis en deux moitiés par tirage, avec une graine
  fixée et stratifié par mine. Le tirage se fait **avant** tout appariement aux prix.

**Pourquoi c'est réfutable et pas trivial.**

- La seule étude d'événements publiée sur ce sujet porte sur les grèves des mines chiliennes de 1910
  à 2010 :
  - environ +200 points de base sur 5 jours autour du début de la grève ;
  - environ +500 points de base pour les grandes mines ;
  - un effet plus fort quand les stocks sont bas.
  - Source : Fernández, Pastén-Henríquez, Tapia-Griñen et Wagner, *Journal of Commodity Markets* 32,
    100365, 2023, https://doi.org/10.1016/j.jcomm.2023.100365. Texte intégral payant : le nombre de
    grèves n'a pas été lu (NV).
- Sur les séismes au Chili et au Pérou (2005–2020) : +1,9 % sur [−1 ; 0] (Tapia-Griñen et al.,
  *Finance Research Letters* 71, 106429, 2025,
  https://ideas.repec.org/a/eee/finlet/v71y2025ics1544612324014582.html).
- À l'inverse, à l'échelle macroéconomique, l'offre physique explique peu le prix des métaux. La
  demande domine :
  - Stuermer 2018, *Macroeconomic Dynamics* 22(3), cuivre, plomb, étain et zinc 1840–2014,
    https://www.dallasfed.org/-/media/documents/research/papers/2014/wp1414.pdf ;
  - pour le pétrole, Kilian 2009, *AER* 99(3),
    https://ideas.repec.org/a/aea/aecrev/v99y2009i3p1053-69.html.
- Les deux issues sont donc plausibles. La question est nouvelle pour la période 2013–2026, pour les
  mines non chiliennes et pour la dérive à 20 jours : aucune étude publiée n'a été trouvée sur
  Escondida 2017, sur Grasberg, ni sur les blocages de Las Bambas.

**Un exemple qui justifie la fenêtre à J+20 (illustration, pas une donnée de test)**

- Grasberg, 2025 :
  - le glissement de terrain survient le **8 septembre 2025** ;
  - la force majeure est déclarée le **24 septembre**.
- Le cuivre LME monte d'environ 3,5 à 4 % **le 24 septembre**, pas le 8. Sources :
  - Kitco, https://www.kitco.com/news/article/2025-09-24/copper-surges-major-mine-disruption-platinum-tightness-continues ;
  - Mining.com, https://www.mining.com/copper-price-spikes-on-freeports-grasberg-force-majeure ;
  - ING, https://think.ing.com/articles/the-commodities-feed-copper-jumps-after-grasberg-force-majeure.
- Le marché a appris l'ampleur de la perte 16 jours après le premier article. C'est exactement ce que
  mesure la dérive [J+1 ; J+20] quand J0 est la première information.
- Cet événement sera **exclu** du test, car il a servi à concevoir la fenêtre. Il est cité ici pour
  cette raison.

**Tableau 1. Part de l'offre minière mondiale par mine** (base 100 %, une source par mine, référence
mondiale USGS 2025 = 23 000 kt)

| Mine | kt Cu | Année | Part | Source |
|---|---|---|---|---|
| Escondida | 1 261 | FY2026 | 5,5 % | BHP, rapport d'exercice (via mining.com) |
| Tenke Fungurume + Kisanfu (CMOC) | 741 | 2025 | 3,2 % | news.metal.com (deux mines) |
| Grasberg (année perturbée) | ≈ 454 | 2025 | 2,0 % | Freeport 10-K 2025, s22.q4cdn.com/529358580/files/doc_financials/10-K/10_k2025.pdf |
| Las Bambas | 411 | 2025 | 1,8 % | MMG, rapport T4 2025, mmg.com/wp-content/uploads/2026/01/e_2026-01-22_4QTR-Production-Report.pdf |
| Cerro Verde | ≈ 408 | 2025 | 1,8 % | Freeport 10-K 2025 |
| Collahuasi | ≈ 405 | 2025 | 1,8 % | Calculé à partir de la part de 44 % de Glencore (presse chilienne, NV) |
| Kamoa-Kakula | 389 | 2025 | 1,7 % | Ivanhoe Mines, ivanhoemines.com |
| Antamina | ≈ 382 | 2025 | 1,7 % | Calculé à partir de la part de 22,5 % de Teck, teck.com/media/Teck-MD&A-2025.pdf |
| Oyu Tolgoi | 345 | 2025 | 1,5 % | Rio Tinto (via Argus, NV) |
| Cobre Panamá (à l'arrêt depuis nov. 2023) | 331 | 2023 | 1,4 % | First Quantum, T4 2023 |
| Morenci | ≈ 318 | 2025 | 1,4 % | Freeport 10-K 2025 |
| El Teniente | 310 | 2025 | 1,3 % | Codelco, codelco.com/prensa/2026 |
| Chuquicamata | 266 | 2025 | 1,2 % | Codelco |
| Quebrada Blanca | 190 | 2025 | 0,8 % | Teck |
| Kansanshi | 181 | 2025 | 0,8 % | First Quantum, MD&A T4 2025 |
| Kamoto (KCC) | ≈ 189 | 2025 | 0,8 % | Source faible, à confirmer dans le rapport Glencore |
| Los Pelambres, Buenavista | NV | | | Chiffre 2025 non trouvé |

Les parts du pré-enregistrement seront figées à la production de l'année **précédant** chaque
événement, et non à 2025.

### (b) Surprise de production mensuelle Chili + Pérou et rendement à 1–3 mois

**Question.** Un mois où la production minière cumulée du Chili et du Pérou est inférieure à ce que
prévoyaient sa saisonnalité et sa tendance annonce-t-il un rendement du cuivre supérieur sur les 1 à
3 mois suivant la **publication** du chiffre, au-delà du momentum ?

Les deux pays représentent environ 35 % de l'offre minière mondiale : Chili 5 300 kt, Pérou 2 700 kt
sur 23 000 kt en 2025 (USGS MCS 2026, chiffres par pays relayés par ScrapMonster : NV).

**Définitions**

- **Production** : le cuivre-mine du Chili (INE, puis Cochilco en robustesse) plus le cuivre-mine du
  Pérou (MINEM, étape « Concentración », qui inclut la lixiviation ; voir §2.3).
- **Surprise S_t** : le logarithme de la production moins la prévision d'un modèle saisonnier (mois
  calendaires) avec tendance locale. Le modèle est estimé **uniquement sur les 60 mois précédents**,
  pour ne jamais utiliser l'avenir.
- **Date d'information** : la date de publication du chiffre, et non le mois de référence. Elle
  survient environ 30 jours après le mois pour l'INE, et 6 à 7 semaines après pour le MINEM (§2.3).
  On retient la plus tardive des deux.
- **Variable expliquée.** Le rendement du **prix de fin de période** (cours quotidien de la BCCh) entre
  la date d'information et 1, 2 ou 3 mois plus tard.
  - Les moyennes mensuelles FMI ou Banque mondiale sont à exclure. Une moyenne crée une
    autocorrélation mécanique des rendements : environ 0,25 pour une marche aléatoire (Working, 1960,
    *Econometrica* 28(4)).
  - Sur PCOPPUSDM 1992-01 → 2026-09, l'autocorrélation d'ordre 1 des rendements mensuels vaut 0,37
    (n = 416, calcul sur le CSV FRED). Un « momentum » mesuré sur les moyennes serait en partie un
    artefact.
- **Contrôles** : les rendements passés à 1, 3 et 12 mois (momentum), et le dollar large.
  - Erreurs-types HAC (Newey-West) pour les horizons qui se chevauchent.
- **Hypothèse** : un coefficient de S_t négatif (moins de production, prix plus haut).
- **Moitié tenue à l'écart** : un découpage chronologique. Les blocs de mois ne doivent pas se
  chevaucher avec les rendements à 3 mois.

**Faiblesse connue avant tout calcul : les millésimes.**

- L'INE publie des rectifications chaque mois (politique de révision, base 2018=100, décembre 2023,
  https://www.ine.gob.cl/estadisticas/economia/mineria/produccion-minera).
- Les Cochilco sont dits « provisoires ».
- Si on ne retrouve pas les **premières publications**, la surprise est calculée sur des chiffres
  révisés, que le marché ne connaissait pas à la date d'information. Cela crée un biais en faveur
  d'un faux positif.

---

## 2. Sources : ce qui est vraiment disponible

### 2.1 Prix mensuel

| Source | URL | Fréquence, profondeur | Délai | Licence | Coût |
|---|---|---|---|---|---|
| **FMI, Primary Commodity Prices (PCOPP)** | https://data.imf.org/en/datasets/IMF.RES:PCPS ; fichier : https://www.imf.org/-/media/files/research/commodityprices/monthly/external-data.xlsx | Mensuel, moyenne de période. « Coverage starting in 1980 for some prices » (FAQ, https://www.imf.org/external/np/res/commod/faq/index.htm). Profondeur PCOPP vue : 1992-01 (via FRED) | Mis à jour « during the first full week of each month ». Révisions possibles | Réutilisation permise « with attribution to the IMF as the source ». Usage commercial sur autorisation. Téléchargement massif automatisé interdit (https://www.imf.org/en/about/copyright-and-terms) | Gratuit |
| **FRED PCOPPUSDM** (copie du FMI) | https://fred.stlouisfed.org/series/PCOPPUSDM | Mensuel, USD/t, 1992-01 → 2026-09 (vérifié sur le CSV) | Dernière mise à jour le 22/10/2026 : environ 3 semaines à 2 mois | Série tierce : « YOU MUST CONTACT THE DATA OWNER » (https://fred.stlouisfed.org/legal/). Ce sont donc les conditions du FMI qui s'appliquent | Gratuit |
| **Banque mondiale, Pink Sheet (CMO)** | https://www.worldbank.org/en/research/commodity-markets ; xlsx : https://thedocs.worldbank.org/en/doc/74e8be41ceb20fa0da750cda2f6b9e4e-0050012026/related/CMO-Historical-Data-Monthly.xlsx (le chemin change chaque année) | Mensuel, 1960 → (NV) | Édition du 3 du mois suivant (« Next update: December 2, 2026 ») | **CC BY 4.0**, « default license for all Datasets produced by the World Bank » (https://datacatalog.worldbank.org/public-licenses#cc-by) | Gratuit |

### 2.2 Prix quotidien

| Source | Verdict | Détails |
|---|---|---|
| **Banque centrale du Chili, « Cobre refinado BML »** | **À retenir** | https://si3.bcentral.cl/Siete/ES/Siete/Cuadro/CAP_EI/MN_EI11/EI_PROD_BAS_DIARIO/638358101053598187. Quotidien, en dollars par livre, à jour au 01/12/2026. Début de la série NV (le sélecteur remonte à 1948). Conditions : « Está permitido consultar, reproducir, difundir, publicar o adaptar » avec citation (https://si3.bcentral.cl/estadisticas/Principal1/Web_Services/terminos_condiciones.html). Pour les séries de tiers, il faut « verificar con las fuentes oficiales ». La donnée sous-jacente appartient au LME : citer « LME via BCCh » et ne pas redistribuer la série brute |
| FRED (quotidien) | Absent | Aucune série quotidienne du cours du cuivre sur la première page des 161 résultats (seulement des indices d'actions). Les autres pages : NV |
| LME (cours officiels) | Payant | lme.com bloque l'accès direct. Historique vendu environ 85 $ par rapport. Redistribution interdite sans « LME Distribution Licence » (extraits de recherche, NV) |
| CME / COMEX HG | Exclu | Usage « personal, non-commercial », scraping interdit (https://cmegroup.com/trading/market-data-explanation-disclaimer.html, extrait de recherche) |
| Yahoo HG=F (yfinance) | Exclu | « intended for personal use only » (https://github.com/ranaroussi/yfinance) |
| Investing.com | Exclu | « prohibited to use, store, reproduce… the data » (https://www.investing.com/about-us/terms-and-conditions) |
| Stooq HG.F | Inaccessible | Vérification anti-bot en JavaScript. Conditions NV |
| Westmetall (LME cash, 3 mois, stocks) | Contrôle seulement | https://www.westmetall.com/en/markdaten.php?action=table&field=LME_Cu_cash. Quotidien depuis 2008. Sans licence propre : la licence LME s'applique. Utile pour recouper visuellement, pas comme source |
| Nasdaq Data Link CHRIS/CME_HG1 | Disparu | La page renvoie une 404 |

### 2.3 Production

| Source | URL | Fréquence, profondeur | Délai de publication | Licence | Coût |
|---|---|---|---|---|---|
| **INE Chili, IPMin et « cobre mina (tmf) »** | https://www.ine.gob.cl/estadisticas/economia/mineria/produccion-minera | Mensuel, en tonnes et en indice base 2018=100. Profondeur en tonnes **NV** | **≈ 30 jours** : le bulletin du 30/11/2026 couvre octobre 2026 (425 533 tmf). Politique de rectification publiée | NV | Gratuit |
| **Cochilco** | Bulletin mensuel : https://www.cochilco.cl/web/boletin-mensual-electronico/ ; Anuario 2005–2024 : https://www.cochilco.cl/web/download/995/2025/14508/anuario-de-estadisticas-del-cobre-y-otros-minerales-2005-2024.pdf | Mensuel par entreprise et par mine. Tableau en ligne depuis 2023-01, PDF mensuels 2020–2022. Annuel par entreprise depuis 1986 (fenêtres de 20 ans) | ≈ 6 semaines (septembre 2026 repris par la presse le 11/11/2026). Chiffres « provisorias » | NV (aucune page de conditions trouvée) | Gratuit |
| **Banque centrale du Chili** | https://si3.bcentral.cl/Siete/ES/Siete/Cuadro/CAP_IND_SEC/MN_IND_SEC20/IS_MIN1 | Reprend l'indice INE, pas les tonnes | Comme l'INE | Reproduction permise avec citation (voir §2.2) | Gratuit |
| **MINEM Pérou**, production par unité minière | https://www.gob.pe/institucion/minem/informes-publicaciones/5472883-produccion-minera | Mensuel par unité × métal. **2001 → 2026-09** (vérifié dans Strate, `sillon-recherche-osint-2026-11/sources.md` §3.2). Fichiers déjà présents dans `~/Claude/sillon-recherche-osint-2026-11/panels/peru_unit_month.parquet` | Le BEM de janvier 2026 est paru le 22/03/2026, celui de février le 19/04/2026 : **≈ 6–7 semaines** (https://www.gob.pe/institucion/minem/colecciones/12125-estadisticas-mineras) | **Aucune licence explicite** : citer le MINEM, **ne jamais redistribuer** les fichiers bruts | Gratuit |
| INEI Pérou, « Producción Nacional » | https://www.inei.gob.pe/media/MenuRecursivo/boletines/10-informe-tecnico-produccion-nacional-agosto-2026.pdf | Mensuel, variation du cuivre en % | ≈ 6,5 semaines | NV | Gratuit |
| **USGS** | MCS : https://pubs.usgs.gov/periodicals/mcs2026/mcs2026-copper.pdf ; données par pays : https://doi.org/10.5066/P1WKQ63T ; Mineral Industry Surveys : https://www.usgs.gov/centers/nmic/copper-statistics-and-information | MCS annuel, monde par pays. MIS mensuel, archives depuis au moins 2007, liste arrêtée en 2025 (transition vers ScienceBase) | MCS en février pour l'année précédente | Domaine public : « considered to be in the U.S. Public Domain » (https://www.usgs.gov/information-policies-and-instructions/copyrights-and-credits) ; données par pays en CC0 | Gratuit |
| **ICSG** | Communiqués : https://icsg.org/press-releases/ ; publications : https://icsg.org/publications-list/ | Communiqué mensuel gratuit (bilan mondial). *Copper Bulletin* 1 200 €/an, *Statistical Yearbook* 800 €, *World Copper Factbook* gratuit | ≈ 7–8 semaines (janvier-mai 2026 repris le 22/07/2026) | « No part of this site may be reproduced… without the prior permission » (https://icsg.org/index.php/copyright/) | Communiqué gratuit, séries payantes |

**Remarque sur le MINEM.** Si l'on additionne toutes les étapes, on compte deux fois le cuivre fondu
puis raffiné.

- Sur le panel local, 2024 :
  - toutes étapes confondues : 3 383 kt ;
  - étape « Concentración » seule : 2 736 kt.
- C'est cohérent avec les 2 700 kt de l'USGS pour 2025.
- La production minière doit donc se limiter à l'étape de concentration.

**Ordre de publication** : INE (environ M+30 j), puis Cochilco (environ M+6 sem.), puis MINEM et INEI
(environ M+6–7 sem.), puis ICSG (environ M+7–8 sem.). Les dates exactes de publication passées ne sont
pas archivées sous forme de table. Il faudra les reconstituer, ce qui est une tâche à part.

### 2.4 Événements

| Source | Ce qui est disponible | Limites |
|---|---|---|
| **GDELT DOC 2.0 API** | Volume quotidien d'articles par requête, depuis le **1er janvier 2017** (modes timeline). Vérifié dans Strate : `startdatetime=20150101` est refusé, 2017-01-01 accepté. Annonce de la profondeur : https://blog.gdeltproject.org/doc-2-0-updates-1-5-year-searching-and-updated-mobile-interface/ | Les modes « liste d'articles » ne renvoient que 3 mois par fenêtre et 250 articles par appel : il faut découper. Environ une requête toutes les 5 s au plus |
| **GDELT 1.0 / 2.0 (Events, GKG)** | Events 1.0 depuis 1979, GKG 1.0 depuis le 01/04/2013, 2.0 depuis le 19/02/2015 (https://blog.gdeltproject.org/the-datasets-of-gdelt-as-of-february-2016/). BigQuery `gdelt-bq` | Dans Strate, la jointure par coordonnées échoue pour les mines isolées, et le GKG 1.0 rattaché par l'URL a une précision de 0,08 [0,04 ; 0,17] (n = 50). À écarter comme source de dates |
| Conditions GDELT | « unlimited and unrestricted use for any academic, commercial, or governmental use of any kind without fee » (https://www.gdeltproject.org/about.html), avec citation et lien | Codage bruité : seuls 21 % des événements « manifestation » de GDELT en Amérique latine étaient de vraies manifestations (Wang et al., *Science* 353(6307), 2016) |
| **Précision mesurée dans Strate** (`sillon-recherche-osint-2026-11/rapport.md` §3) | GDELT DOC, nom dans le titre : 37/38 sur les mines célèbres ; mines ordinaires 18/50 = 0,36 [0,26 ; 0,48]. Rappel sur 9 incidents célèbres : 9/9 avec du volume [0,77 ; 1,00] | Les grandes mines de cuivre ont des noms distinctifs (Escondida, Grasberg, Las Bambas), donc c'est le cas favorable. Le rappel est une borne haute |
| **SEC EDGAR**, dépôts du propriétaire (8-K, 6-K) | Dans Strate : 11/13 incidents rapportés sous 30 jours [0,63 ; 0,95], délai médian 3 jours. Filtre « propriétaire » : précision 36/50 = 0,72 [0,61 ; 0,81] | Seulement pour les propriétaires cotés aux États-Unis ou déposants (Freeport, Southern Copper, Teck, First Quantum via 40-F…) |
| **OHL-COES, base des grèves chiliennes 1979–2024** | Harvard Dataverse, https://doi.org/10.7910/DVN/Y4VTY4, **CC0 1.0**, une ligne par grève | Champ secteur ou entreprise à vérifier (livre de codes : https://doi.org/10.7910/DVN/DNJY2R). Chili seulement, s'arrête en 2024 |
| Dirección del Trabajo (Chili) | Anuarios, grèves par branche | Agrégats par branche, grèves légales seulement : inutilisable pour dater |
| Veille Strate (`src/strate/veille`) | Flux GKG toutes les 15 minutes et classement accident / social par mine | Ne couvre que la période depuis son lancement. Utile pour la suite, pas pour l'historique 2013–2026 |

### 2.5 Ce qui est payant (ou sans licence de réutilisation)

- **Stocks LME.** Les stocks mensuels par entreprise d'entrepôt sont gratuits en xlsx. L'**historique
  quotidien** est vendu environ 85 $ par rapport, et les stocks « off-warrant » 1 200 $ par an
  (extraits de recherche lme.com, NV). Westmetall affiche les stocks depuis 2008, mais sous la licence
  LME.
- **Stocks COMEX.** Ils sont publiés chaque jour (cmegroup.com/delivery_reports/Copper_Stocks.xls), mais
  pour un usage personnel et non commercial seulement : réutilisation non autorisée explicitement.
- **TC/RC.**
  - L'indice hebdomadaire Fastmarkets MB-CU-0287 est sur demande, donc payant
    (https://fastmarkets.com/commodity-prices/MB-CU-0287). SMM et Antaike : NV.
  - Seuls les **benchmarks annuels** paraissent dans la presse, par exemple 0 $/t et 0 ¢/lb pour 2026
    selon news.metal.com.
- **Cours LME officiel** sous licence (§2.2), et les publications détaillées de l'ICSG (§2.3).

Conséquence : l'hétérogénéité « effet plus fort quand les stocks sont bas » (Fernández et al. 2023)
**ne peut pas être testée gratuitement** de façon propre. Elle reste hors du pré-enregistrement, ou
devient une analyse exploratoire sur les stocks mensuels LME gratuits.

---

## 3. Puissance a priori

Toutes les tailles d'effet minimales détectables (MDE) sont calculées pour un test bilatéral à
α = 0,10 (cohérent avec l'IC 90 %) et une puissance de 80 % : MDE = 2,49 × erreur-type.

### 3.1 Question (a)

**Volatilité.** Le modèle GARCH de NYU V-Lab sur le cuivre COMEX, estimé sur 2000–2026, donne une
volatilité de long terme d'environ 28 % annualisée, soit environ **1,8 % par jour**. La prévision à
1 jour au 01/12/2026 est de 32,7 % (https://vlab.stern.nyu.edu/volatility/VOL.CPPR%3ACOM-R.GARCH). On
retient 1,8 %, ce qui est prudent. L'écart-type d'un RAC sur N jours est de 1,8 % × √N.

**MDE sur la moyenne des RAC, par moitié de l'échantillon :**

| Épisodes par moitié | [J0 ; J+1] (N = 2) | **[J+1 ; J+5] (N = 5)** | [J+1 ; J+20] (N = 20) |
|---|---|---|---|
| 15 | 1,6 % | 2,6 % | 5,2 % |
| 20 | 1,4 % | 2,2 % | 4,5 % |
| 30 | 1,2 % | **1,8 %** | 3,7 % |
| 40 | 1,0 % | 1,6 % | 3,2 % |
| 60 | 0,8 % | 1,3 % | 2,6 % |

Lecture :

- Avec **30 épisodes par moitié**, on détecte sur [J+1 ; J+5] un effet de 1,8 % : c'est l'ordre de
  grandeur publié (environ +2 %, et environ +5 % pour les grandes mines, Fernández et al. 2023).
- Sur [J+1 ; J+20], il faut un effet d'au moins 3,7 %. C'est la taille du saut de Grasberg en 2025,
  mais pour une seule journée.
- La dérive à 20 jours n'est donc testable que pour des effets importants. C'est pour cela qu'elle est
  secondaire.

**Combien d'épisodes ?** **Inconnu à ce stade. C'est le premier travail à faire.**

- Seize mines environ dépassent 0,75 % de l'offre (tableau 1). La période utilisable va de 2013 à 2026
  (GDELT DOC 2017+, SEC, presse, OHL-COES jusqu'en 2024).
- Hypothèse de travail non sourcée : 40 à 100 épisodes. Les blocages de Las Bambas et les négociations
  salariales chiliennes en fourniraient une bonne part.
- Le catalogue doit être construit **sans regarder les prix**, figé et haché (SHA-256) avant tout
  appariement.

**Ce qui réduit la puissance réelle**

- Les épisodes qui se chevauchent : un seul actif, donc deux fenêtres qui se recouvrent comptent le
  même choc deux fois.
- Les erreurs de date sur J0 : un jour d'erreur dilue le RAC [J0 ; J+1].
- Les grosses nouvelles macro le même jour (Chine, Fed). Avec un modèle à moyenne constante, elles
  restent du bruit, sans biais attendu.

**Règle d'arrêt pré-déclarée** : moins de **20 épisodes par moitié** (MDE > 2,2 % sur [J+1 ; J+5])
signifie pas de test de confirmation.

### 3.2 Question (b)

**Volatilité mensuelle** (CSV FRED PCOPPUSDM, rendements logarithmiques des moyennes mensuelles) :

- 1992-01 → 2026-09 : 5,9 % (n = 416) ;
- 2006-01 → 2026-09 : 6,5 % (n = 249) ;
- 3 mois : 13,5 %.

**MDE exprimée en corrélation entre S_t et le rendement suivant** : ρ_min ≈ 2,49 / √n.

| Mois par moitié | ρ détectable | R² correspondant |
|---|---|---|
| 50 | 0,35 | 12 % |
| 100 | 0,25 | 6 % |
| 150 | 0,20 | 4 % |

Combien de mois ?

- Le Pérou est vérifié de 2001 à 2026-09, soit environ 300 mois.
- Pour le Chili mensuel en tonnes, seules les périodes 2018+ (INE base 2018) et 2020+ (Cochilco) sont
  vues. La profondeur avant 2018 n'est pas vérifiée.
- Il faut retirer 60 mois pour estimer la première prévision, puis couper en deux :
  - **≈ 50 mois par moitié** si le Chili commence en 2018 ;
  - **≈ 120 mois par moitié** s'il remonte à 2001.
- Les rendements à 3 mois qui se chevauchent n'apportent pas trois fois plus d'information. La n
  effective à 3 mois est proche de n/3 pour la partie non mécanique.

Lecture : il faudrait qu'une surprise de production explique au moins 4 à 12 % de la variance du
rendement du mois suivant. C'est incompatible avec trois faits déjà établis :

- la littérature trouve que la demande domine (Stuermer 2018 ; Kilian 2009) ;
- le chiffre arrive 4 à 7 semaines après le mois ;
- les arrêts importants sont déjà connus du marché par les communiqués des entreprises, ce qui est le
  sujet de (a).

Le résultat le plus probable est « non concluant », avec une MDE trop large pour exclure quoi que ce
soit d'intéressant.

---

## 4. Recommandation : pré-enregistrer (a)

**Pourquoi (a)**

1. **Puissance.** Avec 30 épisodes par moitié, la MDE (1,8 % sur 5 jours) est au niveau de l'effet
   publié. Un résultat nul serait donc informatif : il exclurait l'effet de la littérature sur
   2013–2026. Pour (b), même dans le meilleur cas, un nul n'exclurait rien d'intéressant.
2. **L'information a un horodatage.** (a) mesure le prix autour du jour où le marché apprend la
   nouvelle. (b) mesure une information déjà ancienne de 4 à 7 semaines et révisée ensuite : le
   problème des millésimes peut fabriquer un faux positif.
3. **Données propres et gratuites.**
   - Prix quotidien BCCh, reproduction autorisée.
   - Dates d'événements vérifiables sur des sources primaires : SEC, communiqués, OHL-COES en CC0,
     GDELT DOC pour la recherche.
   - Les fichiers MINEM, qu'on ne peut pas redistribuer, ne sont **pas nécessaires** pour (a). Ils ne
     servent qu'au contrôle facultatif « l'arrêt a-t-il vraiment réduit la production ? » pour les
     mines péruviennes.
4. **Ce que Strate sait déjà faire.** Retrouver un incident par le nom d'une grande mine fonctionne bien
   dans GDELT DOC (37/38 sur les mines célèbres) et dans la SEC (délai médian 3 jours). C'est
   l'inverse de ce qui a échoué dans Strate, à savoir prédire la *production* de mines ordinaires.
5. **Valeur pour le stage visé.** Une étude d'événements est l'outil standard en M&A et en recherche
   actions. Le résultat se lit en points de pourcentage de prix, que le résultat soit positif ou nul.

**Ce que (b) devient.** Une analyse descriptive, publiée sans verdict : la surprise de production
Chili + Pérou et le rendement suivant, avec IC 90 % et la mention « sous-puissant : MDE ρ = … ». Elle
pourra être reprise si les millésimes de l'INE ou de Cochilco sont retrouvés jusqu'en 2005.

**Prochaines étapes, dans l'ordre (aucune ne regarde les prix)**

1. Construire le catalogue d'épisodes 2013–2026 pour les mines du tableau 1, à partir de :
   - GDELT DOC (2017+) ;
   - dépôts SEC des propriétaires ;
   - OHL-COES ;
   - communiqués archivés.
   Pour chaque épisode : J0, type, source primaire et part de l'offre de l'année précédente. Double
   codage d'un échantillon de 30 épisodes pour mesurer l'accord sur J0.
2. Vérifier la date de début réelle de la série quotidienne BCCh et la comparer aux moyennes mensuelles
   FMI et Banque mondiale (contrôle de cohérence, pas de test).
3. Figer le catalogue (SHA-256), tirer les deux moitiés (graine fixée), puis écrire le
   pré-enregistrement : critère principal, critères secondaires, placebos, règle d'arrêt.
4. Seulement ensuite, apparier aux prix et lancer le test sur la première moitié.

---

## 5. Références

- Fernández, V., Pastén-Henríquez, B., Tapia-Griñen, P., Wagner, R. (2023). Commodity prices under the
  threat of operational disruptions: labor strikes and the copper market. *Journal of Commodity
  Markets* 32, 100365. https://doi.org/10.1016/j.jcomm.2023.100365
- Tapia-Griñen, P., Pastén-Henríquez, B., Sepúlveda-Velásquez, J. (2025). *Finance Research Letters*
  71, 106429. https://ideas.repec.org/a/eee/finlet/v71y2025ics1544612324014582.html
- Känzig, D. (2021). The macroeconomic effects of oil supply news. *American Economic Review* 111(4).
  https://www.aeaweb.org/doi/10.1257/aer.20190964 (méthode d'étude d'événements à haute fréquence sur
  des nouvelles d'offre).
- Kilian, L. (2009). *American Economic Review* 99(3).
  https://ideas.repec.org/a/aea/aecrev/v99y2009i3p1053-69.html
- Stuermer, M. (2018). 150 years of boom and bust. *Macroeconomic Dynamics* 22(3).
  https://www.dallasfed.org/-/media/documents/research/papers/2014/wp1414.pdf
- Gorton, G., Hayashi, F., Rouwenhorst, K. G. (2013). *Review of Finance* 17(1).
  https://nber.org/papers/w13249
- Wang, W., Kennedy, R., Lazer, D., Ramakrishnan, N. (2016). Growing pains for global monitoring of
  societal events. *Science* 353(6307).
- Working, H. (1960). Note on the correlation of first differences of averages in a random chain.
  *Econometrica* 28(4).
- Strate, recherche OSINT 2026-11 : `~/Claude/sillon-recherche-osint-2026-11/rapport.md` (précision et
  rappel des sources), `sources.md` (MINEM, GDELT).
