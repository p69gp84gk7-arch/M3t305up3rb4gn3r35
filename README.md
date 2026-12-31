# ❄️ Neige SB — quand démarrer la production de neige à Superbagnères

> 📘 **Mode d'emploi détaillé pour ordinateur (PDF, 26 pages, avec captures d'écran)** :
> [docs/Neige-SB-mode-emploi-PC.pdf](docs/Neige-SB-mode-emploi-PC.pdf)

Page web à utiliser surtout sur téléphone. Elle indique, pour chaque altitude du domaine
(1450 m bas de station, 1800 m plateau, 1900 m booster, 2000 m, 2100 m haut de station et 2200 m), quand la production de neige
sera possible dans les 16 prochains jours (comme les diagrammes d'ensemble de Meteociel).

- Un seul fichier `index.html` (HTML + CSS + JavaScript), sans compilation.
- Les prévisions viennent en direct d'[Open-Meteo](https://open-meteo.com/) (gratuit, sans clé)
  au moment où l'on appuie sur **Calculer**. Rien n'est enregistré sur un serveur.
- Seuls les réglages (seuils, altitude choisie) sont gardés dans le téléphone (`localStorage`).

## Mettre la page en ligne (GitHub Pages)

1. Sur GitHub, ouvrir le dépôt, puis **Settings** → **Pages**.
2. Dans **Build and deployment** → **Source**, choisir **Deploy from a branch**.
3. Choisir la branche **main** et le dossier **/ (root)**, puis **Save**.
4. Après une ou deux minutes, la page est disponible à l'adresse :
   `https://p69gp84gk7-arch.github.io/M3t305up3rb4gn3r35/`

Chaque fusion d'une pull request dans `main` met la page à jour automatiquement.

## Mettre à jour

Le bouton **⟳ Mettre à jour**, à droite de la ligne d'état en haut de la page :

1. recharge l'application depuis GitHub Pages en contournant le cache du téléphone, pour récupérer la dernière
   version publiée après la fusion d'une pull request (utile surtout depuis l'écran d'accueil, où il n'y a pas
   de bouton « actualiser ») ;
2. relance aussitôt le calcul avec les prévisions du moment.

Si une nouvelle version a été installée, la ligne d'état l'indique. La date de la version installée est affichée
en bas de la page (« Version de l'application : … »). Sans connexion, la version actuelle est gardée et un
message l'indique. GitHub Pages peut mettre une à deux minutes à publier une fusion.

## Ajouter la page sur l'écran d'accueil du téléphone

L'icône est le logo de l'application, un nuage avec un flocon sur fond bleu nuit, et le nom court est « Neige SB ».
Le logo est dessiné une seule fois dans la page (SVG de l'en-tête) ; l'icône du navigateur et celle de
l'écran d'accueil (PNG 192 et 512 px) en sont tirées automatiquement.

- **iPhone (Safari)** : ouvrir la page, toucher le bouton **Partager** (carré avec une flèche),
  puis **Sur l'écran d'accueil** → **Ajouter**.
- **Android (Chrome)** : ouvrir la page, toucher le menu **⋮** en haut à droite,
  puis **Ajouter à l'écran d'accueil** (ou **Installer l'application**) → **Ajouter**.

La page s'ouvre alors comme une application. Il faut une connexion internet pour calculer.

## Téléphone, tablette et ordinateur

La même page s'adapte à la taille de l'écran :

- **Téléphone** : une colonne, barre d'onglets en bas de l'écran (au pouce).
- **Tablette** (à partir de 700 px de large) : les 6 altitudes sur une ligne, le bouton Calculer à côté de l'état
  des prévisions, les fenêtres de démarrage et les cartes sur 2 colonnes, calendrier plus grand, liens sur 4 colonnes.
- **Ordinateur et tablette en paysage** (à partir de 1100 px) : onglets en haut comme une application de bureau,
  page plus large et blocs côte à côte :
  - Résumé : « Jour par jour » à gauche, « Démarrages possibles » à droite ;
  - Calendrier : le calendrier et le détail du jour à gauche, le temps de fonctionnement à droite ;
  - Réglages : seuils et « Comment c'est calculé » à gauche, modèles utilisés à droite ;
  - mode simple : « maintenant » et « prochain démarrage » côte à côte.

Avec une souris, les boutons s'éclairent au survol.

## Choix du domaine : Superbagnères, Le Mourtis ou Bourg-d'Oueil

En haut de la page, trois boutons choisissent le domaine skiable : **Superbagnères**, **Le Mourtis** ou **Bourg-d'Oueil**. Le choix est gardé
dans le téléphone ; en changer recharge la page et relance le calcul si des prévisions étaient affichées. On peut aussi
ouvrir directement un domaine avec `?domaine=sb`, `?domaine=mo` ou `?domaine=bo` à la fin de l'adresse.

Tout est calculé de la même façon pour les trois domaines (mêmes modèles météo) (prévisions, calendrier, graphiques, tableaux, simulateur,
inversions, soleil), avec leurs propres points :

| | Superbagnères | Le Mourtis | Bourg-d'Oueil |
|---|---|---|---|
| Altitudes | les 4 tranches de SnowMaster : < 1600, 1600–1800, 1800–2000, ≥ 2000 m (calculées à 1530, 1710, 1880, 2070 m) | 1380 (bas), 1500, 1600 (milieu), 1700, 1800 m (haut) | 1350 (bas), 1400, 1450 (milieu), 1500, 1600 m (haut) |
| Référence (contrôle des modèles, iso 0, canons) | 1710 m (tranche 1600–1800, plateau) ; simulateur : 1800 m par défaut | 1600 m (milieu) | 1450 m (milieu) |
| Simulateur | 650 (vallée de Luchon), 1450, 1800, 2100 m | 520 (vallée de Saint-Béat), 1380, 1600, 1800 m | 650 (vallée de Luchon), 1350, 1450, 1600 m |
| Inversions (AROME HD) | vallée de Luchon → haut de station | vallée de Saint-Béat → haut de station | vallée de Luchon → vallée d'Oueil → village et station |
| Plan des canons | oui (203 canons) | non : fichier des canons à fournir | non |
| Liens | Météo-France, Meteociel (diagrammes, AROME, tendances), Meteoblue, Snow-forecast | Météo-France (« Le Mourtis »), Meteociel (diagrammes), Meteoblue, Snow-forecast | Météo-France (prévisions de la commune : pas de bulletin montagne), Meteociel (diagrammes), Meteoblue ; pas de page Snow-forecast |

Points du Mourtis : placés sur la ligne de pente principale, de la base (≈ 1380 m) au sommet (≈ 1800 m), à l'aide du
relief Copernicus 90 m, autour des coordonnées de Snow-forecast (42,91 N, 0,75 E ; base 1380, milieu 1590, haut 1800 m).
**Ils sont à confirmer sur place** (comme le point 1450 m de Superbagnères) : la prévision est de toute façon recalculée à
l'altitude exacte. Meteociel n'a pas été joignable pour trouver le numéro de page du Mourtis : seuls ses diagrammes (par
coordonnées) sont proposés.

Points de Bourg-d'Oueil : petite station d'environ 1350 à 1600 m (dépliant du Département ; téléski du Costo de 1388 à
1451 m). Les points sont placés sur le relief Copernicus 90 m, sur la pente au sud du village (42,860 N, 0,499 E), **à
confirmer sur place**. Le modèle AROME HD voit la station en une ou deux mailles : le graphique des inversions suit donc
l'air de la vallée de Luchon jusqu'au village, par la vallée d'Oueil.

## Chargement des prévisions (fiabilité)

Chaque calcul demande environ 30 prévisions à Open-Meteo (6 ensembles, 17 modèles fins, 6 modèles en altitude, le soleil et
les inversions), près de 8 Mo. Pour éviter que des modèles manquent ou disparaissent d'un calcul à l'autre :

- **File d'attente** : 4 demandes lourdes à la fois au plus (le soleil et les inversions, légers, en plus), les plus légères
  d'abord. Open-Meteo limite le nombre de demandes par minute : tout envoyer d'un coup faisait échouer certains modèles.
- **Délais** : 90 s pour les ensembles (jusqu'à 1,5 Mo), 45 s pour les autres (avant : 30 s pour tous).
- **Nouveaux essais** : jusqu'à 2 en cas de coupure, de délai dépassé ou de panne du serveur ; si la limite par minute est
  atteinte, on attend une minute et on réessaie. Quota de l'heure ou du jour : pas de nouvel essai.
- **Mémoire dans le téléphone** (IndexedDB) : chaque réponse est gardée 48 h.
  - « Calculer » reprend une réponse de moins de 20 min sans la redemander (plus de doubles demandes en touchant deux fois).
  - Si un modèle ne répond pas, on reprend **sa dernière réponse de moins de 12 h** au lieu de le perdre (« secours »).
  - « Mettre à jour » redemande tout (avec le même secours en cas d'échec).
- Un seul calcul à la fois. Un modèle choisi pour les courbes qui manque à un calcul reste choisi.
- **Compilation** (Réglages › Chargement des modèles) : pour chaque modèle, comment il a été chargé (✔ téléchargé, ↺ mémoire,
  ⚠ secours avec l'âge de la réponse, ✗ échec et la raison), le nombre d'essais et la durée, le nombre de scénarios, la
  maille, la portée (heures de prévision, jusqu'à quel jour) et une description. La ligne d'état résume ce qui vient de la
  mémoire ou du secours.

## Ce que montre la page

La page est rangée en **7 onglets**, avec une barre en bas de l'écran. Le bouton **Calculer** et le choix de
l'altitude restent en haut. L'onglet ouvert est gardé dans le téléphone.

| Onglet | Contenu |
|---|---|
| **Résumé** | Jour par jour, Démarrages possibles |
| **Calendrier** | Calendrier à 15 jours façon Apple, sur toute la largeur |
| **Carte** | Carte des canons avec le relief (ombrage, courbes de niveau), démarrage de l'installation jour par jour ; en dessous, temps de fonctionnement estimé (une barre par altitude) |
| **Damage** | Quand sortir les dameuses : pour chaque nuit, le meilleur créneau pour tout le domaine, d'après tous les modèles (favorable, possible, à éviter) et ses raisons ; manteau neigeux estimé (hauteur, neige fraîche, état de surface) ; réglages du damage |
| **Graphiques** | Heure par heure, Humidité, Diagramme des scénarios, Iso 0 °C, Vent et précipitations |
| **Tableaux** | Toutes les altitudes, Par modèle, Modèles indisponibles (avec choix des modèles affichés) |
| **Réglages** | Réglages des seuils, Modèles utilisés, Simulateur de température humide (profil de la montagne, 650 à 2100 m), Affichage, Comment c'est calculé |


- **Altitude** : gros boutons pour choisir 1450, 1800, 1900, 2000, 2100 ou 2200 m.
- **Jour par jour** : pour chaque jour, un petit schéma de la pente avec 1450, 1800 et 2000 m
  coloré selon les chances d'avoir au moins 4 h de production, et les heures théoriques de
  démarrage → arrêt à chaque altitude (« veille » quand la production a commencé la veille,
  « lendemain » quand elle s'arrête le lendemain).
- **Modèles utilisés** : choix des modèles pris en compte dans tous les résultats. On peut choisir
  un seul modèle ou en cocher plusieurs : la page fait alors la moyenne, chaque modèle comptant
  autant. Des choix tout prêts sont proposés : Les plus justes à Superbagnères (par défaut), Ensembles, Météo-France
  (AROME HD, AROME, ARPEGE), Modèles fins, Tous, Aucun. Le choix est gardé dans le téléphone.
- **Démarrages possibles** : les périodes d'au moins 3 h où la majorité des scénarios météo
  disent « production possible », avec l'heure de démarrage et la dernière heure favorable,
  les chances au plus haut, la température de l'air et la température humide au démarrage et
  au plus froid, et le vent maximum. Pour les périodes des 48 prochaines heures, l'heure de
  démarrage selon AROME HD et les autres modèles fins.
- **Heure par heure** : graphique en barres des chances (couleur selon le pourcentage),
  avec une ligne verte quand AROME HD dit oui. Toucher une barre affiche le détail.
- **Diagramme des scénarios** : comme les diagrammes d'ensemble de Meteociel, une ligne fine par
  scénario d'un modèle d'ensemble (GFS par défaut : 30 scénarios + 1 de contrôle, comme Meteociel ;
  ou ECMWF 51, ICON 40, GEM 21, UKMO 18), avec la médiane, le run principal du même modèle quand
  il est disponible, et le seuil. Au choix : température humide, température de l'air ou vent.
  Une bande en bas donne la part des scénarios qui disent « production possible ».
- **Sûreté de la prévision** : chaque jour reçoit un indicateur ✔ sûre / ~ moyenne / ? incertaine,
  dans les cartes « Jour par jour » (modèles choisis, 3 altitudes) et en haut du diagramme des scénarios
  (modèle affiché). Le diagramme montre aussi la **zone de sûreté** : la bande où se trouvent 8 scénarios
  sur 10. Règle :
  - **sûre** : en moyenne sur la journée, au moins 9 scénarios sur 10 disent la même chose
    (accord |2p − 1| ≥ 0,8) **et** 8 scénarios sur 10 tiennent dans 3 °C de température humide ;
  - **incertaine** : accord < 0,5 (moins de 3 scénarios sur 4 d'accord) **ou** écart > 6 °C ;
  - **moyenne** : entre les deux.
- **Toutes les altitudes** : chances d'avoir au moins 4 h de production dans la journée.
- **Par modèle** : pour l'altitude choisie, le détail de chaque modèle jour par jour.
- **Modèles indisponibles** : les modèles qui n'ont pas répondu, avec la raison.
- **Comment c'est calculé** : explication simple, dans un encadré dépliable.
- **Bulles d'information** : un petit « i » à côté de chaque titre, de chaque tableau et de chaque modèle
  (dans « Modèles utilisés » et dans le tableau « Par modèle »). En le touchant, une bulle explique
  simplement ce que montre le bloc, ou d'où vient le modèle, sa précision et sa portée.

## Damage : quand sortir les dameuses (onglet « Damage »)

L'onglet se charge seul (pas besoin de « Calculer ») : **tous les modèles** de la page (les 17 du tableau) sont demandés à Open-Meteo
aux 3 altitudes du schéma (Superbagnères : 2070, 1710 et 1530 m), avec les 3 jours passés pour connaître l'histoire du manteau.
Les réponses sont gardées 1 h dans le téléphone ; « Mettre à jour » les redemande.

Chaque heure reçoit une note de 0 à 100 par modèle et par altitude. Les **altitudes sont confondues** (moyenne des 3), puis les
modèles (moyenne) : une seule note par heure pour tout le domaine. Les modèles à courte échéance (AROME, HARMONIE…) ne comptent
que sur leurs premiers jours. Quand un modèle ne donne pas la hauteur de neige, on prend la médiane des autres.

Pour chaque nuit de service (17 h → 7 h par défaut), le créneau affiché est celui qui a la meilleure note moyenne sur la durée
d'un passage (4 h par défaut). Vert dès 70, orange dès 40, rouge en dessous ; « 9/14 modèles favorables » compte les modèles dont
la note du créneau atteint 70. Touchez une nuit : raisons (nombre de modèles et altitudes concernées), chiffres, note de chaque modèle.

| Situation | Effet |
|---|---|
| Manteau sous la hauteur minimale (15 cm), rafales au-dessus du maximum (60 km/h), pluie | à éviter |
| Fortes chutes en cours (≥ 1,5 cm/h) | à éviter ; au-delà de 30 cm en 24 h : damage de tassement conseillé (possible) |
| Neige trop humide (au-dessus de +2 °C) | à éviter ; de +0,5 à +2 °C : moins bien |
| Vent fort (70 % du maximum), neige en cours, brouillard, redoux dans les 6 h, neige regelée très dure, neige très froide | moins bien |
| Regel après redoux ou pluie, fin des chutes | bon moment (signalé) |

Le bloc « Manteau neigeux » donne, par altitude, la médiane des modèles (hauteur, neige fraîche 24 h / 72 h) et l'état de surface
donné par le plus de modèles. Les seuils et les heures de service se règlent en bas de l'onglet. La hauteur de neige des modèles
est indicative (relief lissé, ni neige de culture ni damage). C'est une aide : la sécurité et la décision restent au chef de damage.

## Choix des modèles affichés dans le tableau

Dans l'onglet **Tableaux**, au-dessus du tableau « Par modèle », le petit bloc **Modèles à afficher** permet de
choisir les lignes du tableau : un bouton par modèle disponible, et des choix tout prêts (Tous, Utilisés dans le
calcul, Ensembles, Déterministes, Météo-France). Le choix est gardé dans le téléphone. Il ne change pas le
calcul (qui se règle dans Réglages › Modèles utilisés).

## Historique météo (onglet « Historique »)

Météo passée heure par heure, depuis 1980, en un seul point du domaine choisi : 1800 m à Superbagnères (plateau, au canon n° 120), et l'altitude de référence ailleurs (1600 m au Mourtis, 1450 m à Bourg-d'Oueil). Le choix d'altitude est masqué dans cet onglet. La source est la réanalyse **ERA5** du centre européen (ECMWF), servie par les archives d'Open-Meteo (`archive-api.open-meteo.com`).

**Ce qu'on peut faire :**
- **Choisir les périodes.** Ce sont des saisons d'hiver (1er octobre → 30 avril) ou des années civiles. On peut en comparer jusqu'à 8, chacune garde sa couleur. Des raccourcis choisissent les 3, 5 ou 8 dernières ; « Toutes (depuis 1980) » montre les plus anciennes.
- **Comparer une variable.** Les courbes sont alignées sur la date ; une phrase compare la période en cours aux autres, à son dernier jour connu. On choisit parmi :
  - la température humide (moyenne, plus basse) ;
  - la température de l'air (moyenne, plus basse, plus haute) ;
  - l'humidité et le vent ;
  - les précipitations et la neige tombée (en cumul) ;
  - la hauteur de neige au sol.

  Deux options : courbe lissée sur 7 jours et moyenne des périodes.
- **Lire les valeurs.** On touche le graphique pour lire les valeurs d'un jour.
- **Par mois.** Un tableau mois par mois donne la variable choisie, avec la moyenne.
- **Bilan par période.** Il donne :
  - les températures moyennes ;
  - l'humidité, les précipitations et la neige tombée ;
  - la plus grande hauteur de neige au sol.

  Il se termine par la moyenne des périodes terminées.
- **Export CSV.** Il donne toutes les valeurs jour par jour (séparateur `;`).

**Outils de mesure.** Une barre d'outils reste visible en haut de l'écran et s'applique à tous les graphiques de l'onglet.
- **📈 Tendance** : droite des moindres carrés de chaque période, en pointillés, avec sa pente « par mois ».
- **↕ Mini/maxi** : la plus haute et la plus basse valeur de chaque période.
- **📏 Mesurer A→B** : on touche deux dates. On obtient alors, pour chaque période :
  - la valeur en A et en B, et l'écart entre les deux ;
  - la moyenne ou le total entre A et B ;
  - la pente de tendance sur cet intervalle.

  Les mini/maxi et les tendances se limitent alors à l'intervalle A → B.

Le lissage (moyenne mobile) se règle sur 7, 15 ou 30 jours.

**Tendance sur plusieurs années.** Une valeur par saison ou par année terminée, sur 10, 20 ou 30 ans, ou depuis 1980.
- **Valeurs au choix :**
  - températures humide et de l'air, humidité ;
  - précipitations, neige tombée, neige au sol.
- **Partie de la période** : toute la période ou un seul mois (par exemple décembre).
- **Résultat** : la droite de tendance avec sa pente « par 10 ans » et r, qui dit si la tendance est nette. On obtient aussi la moyenne, la période la plus haute et la plus basse, et un tableau des valeurs.
- **Chargement** : il est lancé par un bouton, avec le temps estimé. Open-Meteo limite le nombre de demandes par minute.

**Chargement.** Il y a une demande par période, pour le point de référence. Au Mourtis et à Bourg-d'Oueil, les saisons déjà téléchargées par la version précédente (toutes les altitudes) sont reprises sans nouvelle demande ; à Superbagnères, le point de 1800 m est nouveau et les saisons sont redemandées une fois. Les périodes terminées sont gardées dans le téléphone (IndexedDB) sans limite de durée et ne sont téléchargées qu'une fois. La période en cours est redemandée au bout de 12 h. Les derniers jours arrivent avec environ 5 jours de retard.

**Limites.** La maille fait 9 à 25 km. Comme pour les prévisions, la température est corrigée pour l'altitude, mais pas l'humidité. L'historique montre les tendances et les écarts entre saisons, pas la valeur exacte d'une sonde. Il ne donne pas d'heures de production : sans données d'exploitation pour le vérifier, ce calcul ne serait pas fiable.

## Simulateur de température humide

Onglet **Réglages**, bloc **Simulateur de température humide** (fonctionne sans calcul ni connexion) :

- **Altitude de référence** au choix : **650 m** (vallée de Luchon), **1450 m** (bas de station), **1800 m** (plateau,
  par défaut) ou **2100 m** (haut de station). C'est l'altitude où vous lisez l'air et l'hygrométrie (par exemple un
  thermomètre). Les valeurs réglées sont gardées quand on change d'altitude : elles valent pour la nouvelle référence, et le
  profil est recalculé à partir d'elle (encadrée sur le schéma). Le choix est mémorisé.
- **En haut**, la température humide à l'altitude de référence, en grand, colorée selon le niveau, et la
  température de l'air à ne pas dépasser pour atteindre le seuil avec l'hygrométrie choisie.
- **Curseurs** : température de l'air (sèche) de **−30 à +30 °C** (pas de 0,5 °C) et hygrométrie de **0 à 100 %**
  (pas de 1 %), avec boutons − / +. Le bouton « Utiliser les prévisions actuelles à … m » reprend l'air, l'humidité et
  la variation de température prévues pour l'heure en cours à l'altitude de référence (après « Calculer ») ; pour 650 m,
  qui n'est pas un point de prévision, elles sont calculées depuis 1800 m avec la variation prévue.
- **Profil de la montagne** : 650 m (vallée de Luchon), 1450 m (bas de station), 1800 m (plateau) et
  2100 m (haut de station), avec l'air, l'hygrométrie et la température humide à chaque altitude.
  - Les valeurs (température humide et air) sont écrites sur le schéma, à côté de chaque altitude, et dans la liste.
  - **Variation de la température avec l'altitude** (gradient) : **calculée automatiquement** selon la température et
    l'hygrométrie, sans réglage : moyenne pondérée par l'hygrométrie entre le gradient adiabatique humide (air saturé,
    calculé : environ −0,5 °C/100 m à +10 °C, −0,6 à 0 °C, −0,8 à −15 °C) et le gradient adiabatique sec (−0,98 °C/100 m).
    Exemples : 0 °C et 60 % → −0,76 ; −10 °C et 80 % → −0,78 ; +5 °C et 100 % → −0,54. Le bouton « Utiliser les prévisions
    actuelles » reprend à la place la variation prévue par les modèles (qui peut montrer une **inversion**), jusqu'au
    prochain réglage des curseurs.
  - **Humidité aux autres altitudes** : « même quantité d'eau dans l'air » (conseillé : rapport de mélange constant,
    l'hygrométrie suit la température et la pression, plafonnée à 100 % = saturé) ou « même hygrométrie partout ».
  - Le gradient prévu est calculé par régression linéaire des températures des niveaux de pression situés entre
    1200 et 3300 m (modèles AROME, ARPEGE, ECMWF, ICON, GFS, UKMO), moyenne des modèles. Les niveaux plus bas
    (1000 et 925 hPa, vers 200 et 850 m) sont ignorés : ils sont sous le relief des modèles autour de Superbagnères et leurs
    valeurs sont extrapolées avec un gradient standard (même humidité qu'au niveau du dessus), ce qui masquait les
    inversions. Sur les prévisions du 28/11, le gradient moyen passe ainsi d'environ −0,55/−0,66 à −0,29/−0,47 °C/100 m
    selon les modèles.

### 2ᵉ mesure : inversion de température

Par temps calme et anticyclonique, l'air froid et souvent humide (brouillard) reste en bas, et l'air au-dessus est plus doux et
plus sec : un seul gradient en ligne droite ne suffit plus. Case **« 2ᵉ mesure à une autre altitude »** :

- choisir l'altitude de la 2ᵉ mesure (par exemple **1450 m**, le thermomètre du bas de station) et régler son **air** ;
  l'**hygrométrie** de ce point est facultative (case « aussi mesurée ») : sinon, on garde la même quantité d'eau qu'à la
  référence, ce qui rend l'air froid du bas plus humide ;
- **entre les deux mesures** : température et quantité d'eau (ou hygrométrie, selon le mode) interpolées ; la variation
  mesurée est affichée, avec « inversion » quand il fait plus froid en bas ;
- **au-dessus** de la mesure la plus haute : variation automatique (ou prévue) ;
- **au-dessous** de la plus basse : variation mesurée prolongée ; en inversion, température gardée égale (on ne sait pas
  jusqu'où descend l'air froid ; le fond de vallée peut être encore plus froid). Ces points sont marqués « estimé ».
- « Utiliser les prévisions actuelles » remplit aussi la 2ᵉ mesure.

Les réglages du simulateur sont gardés dans le téléphone.

## Heure commune aux graphiques

Dans l'onglet **Graphiques**, toucher une heure dans un graphique (Récapitulatif, Heure par heure, Humidité, Diagramme des
scénarios, Iso 0, Vent et précipitations, Inversions) la choisit dans **tous** les autres : même cadre blanc, même heure dans
chaque détail. Au toucher (clic), les autres graphiques défilent pour la montrer ; à la souris, le survol met à jour les
détails sans faire défiler. L'heure est gardée quand on change d'altitude, de modèles des courbes ou de modèle du diagramme,
et en revenant sur l'onglet. Le graphique des inversions (portée d'AROME, environ 2 jours) indique quand l'heure est hors de
sa portée.

## Modèles des courbes

En tête de l'onglet **Graphiques**, des boutons choisissent les modèles à tracer sur les courbes (Récapitulatif : température
humide, humidité, vent ; Humidité ; Vent et précipitations). Tous les modèles qui ont répondu sont proposés, même ceux qui ne
sont pas cochés dans Réglages (AROME HD, ARPEGE…).

- **Aucun modèle choisi** (« Moyenne des modèles utilisés ») : la ligne épaisse est la moyenne de tous les modèles utilisés.
- **Des modèles choisis** : chacun est tracé en ligne fine de sa couleur (moyenne de ses scénarios), et la ligne épaisse est
  **la moyenne de ces modèles** (chacun compte autant). Le détail d'une heure donne la valeur de chaque modèle.
- Les chances de produire, les zones de dispersion et le calendrier restent calculés sur les modèles utilisés (Réglages).
  Le choix est gardé dans le téléphone.

## Récapitulatif (graphique combiné)

En tête de l'onglet **Graphiques** : toutes les prévisions à l'altitude choisie sur la même ligne de temps, en 5 bandes
alignées, pour croiser les données :

1. **Chances de produire** (bande colorée) ; en haut de chaque jour, le nombre d'heures de production probable (≥ 50 %).
2. **Températures** : air et température humide, seuil de production (pointillé vert, zone verte = assez froid), 0 °C.
3. **Humidité** (zone turquoise, 0–100 %, trait à 70 %) et **soleil direct** prévu (zone jaune, 0–1000 W/m²).
4. **Vent** (ligne blanche, orange au-dessus du seuil) et **précipitations** (barres : bleu = pluie, blanc = neige à
   l'altitude choisie).
5. **Canons** : vert quand au moins 25 canons sont prêts (prévisions à 1800 m, avec l'effet du soleil), orange si le vent
   l'empêche.

Toucher une heure affiche toutes les valeurs (air, humide, humidité, soleil, vent, précipitations, iso 0, limite
pluie-neige, canons prêts) et un **croisement** : ce qui empêche de produire (« trop doux » avec l'air qu'il faudrait pour
cette humidité, « vent trop fort ») ou ce qui aide (« air sec »).

## Justesse mesurée à Superbagnères (sondes SnowMaster)

Les moyennes horaires de température humide des sondes SnowMaster (4 tranches : < 1600, 1600–1800, 1800–2000, ≥ 2000 m), relevées sur les
courbes du 22/11 au 07/12/2026 (moyennes vérifiées à 0,1 °C près sur les tableaux SnowMaster), ont été comparées à 5 prévisions de
l'application rejouées (23, 25, 27, 28/11 et 03/12), heure par heure, à 0–72 h.

- Les nuits de production (❄ : 25, 26, 27, 30/11 et 01/12) sont bien les nuits froides mesurées.
- Modèles les plus justes : ICON ensemble (écart absolu moyen 1,2 °C), ICON-EU (1,3), GFS ensemble (1,3), ICON (1,4), AROME (1,4),
  AROME HD (1,4). Les plus éloignés, tous trop froids : ECMWF ensemble (2,1 ; −1,8 °C en moyenne), ECMWF (2,5 ; −2,3), ARPEGE, UKMO, JMA.
- **Sélection par défaut « Les plus justes à Superbagnères »** (ces 6 modèles, au lieu des 6 ensembles) : à moins de 48 h, avec les chances
  calculées par l'application, **fausses alertes 87 → 37 heures** (46 % → 27 % des heures annoncées), heures froides détectées identiques
  (101 sur 131, 77 %). Le classement est stable : en choisissant les modèles sur les autres jours, ICON ensemble, GFS ensemble et ICON-EU
  sont toujours en tête. Le tableau complet est dans Réglages › Modèles utilisés › Justesse mesurée.
- Une correction fixe par altitude a été testée et **écartée** : l'écart dépend de la situation (faible par nuit froide, fort par temps
  doux) et elle faisait rater la moitié des nuits froides.
- La **correction locale** (nuit claire) est désormais **désactivée par défaut** : sur les mesures du 3 au 7/12 elle éloignait les
  prévisions de la réalité ; elle reste disponible dans Réglages, à valider sur des nuits froides et claires.

## Altitudes de Superbagnères = tranches SnowMaster

Les altitudes de Superbagnères sont celles de SnowMaster : **< 1600, 1600–1800, 1800–2000 et ≥ 2000 m**. Chaque tranche est
calculée à l'**altitude médiane des canons** qui s'y trouvent (46, 126, 20 et 11 canons) : **1530, 1710, 1880 et 2070 m**, et
son point de prévision est placé sur un canon de cette altitude (n° 151, 142, 92 et 215). Les boutons, titres, calendrier,
tableaux et cartes jour par jour affichent la tranche ; le détail rappelle l'altitude de calcul. Les résultats se comparent
ainsi directement aux moyennes SnowMaster. Le point de référence (contrôle des modèles, iso 0, canons) est 1710 m (plateau) ;
le simulateur garde son profil 650 / 1450 / 1800 / 2100 m (référence 1800 m par défaut).

## Mesures SnowMaster de la veille (Superbagnères)

Onglet **Réglages › Mesures SnowMaster de la veille**. Chaque matin, on recopie les 4 moyennes « Ø » du tableau « Détails
quotidiens » de SnowMaster (Météo, jour d'hier) : moins de 1600 m, 1600–1800, 1800–2000, 2000 m et plus. Chaque moyenne regroupe
plusieurs sondes de terrain de la tranche ; la prévision est comparée à l'altitude de calcul de la tranche. À partir de 6 h, tant que
la veille n'est pas notée, un rappel s'affiche sous le bouton Calculer (bouton « Saisir »).

- **Archive des prévisions** : à chaque « Calculer », l'application garde, pour chaque jour à venir, la température humide moyenne
  prévue de 0 à 24 h dans chaque tranche (altitudes de comparaison 1530, 1710, 1880 et 2070 m), pour les modèles utilisés et pour
  chaque modèle. Un jour garde la dernière prévision faite avant qu'il commence. 60 jours au plus.
- **Tableau** des 14 derniers jours notés : mesuré / prévu, écart coloré (vert < 0,75 °C, orange < 1,5 °C, rouge au-delà),
  effacement d'un jour (✕).
- **Bilan** : écart moyen par tranche ; après 3 jours, classement des modèles d'après vos mesures ; après 7 jours, bouton
  « Utiliser les 6 plus justes d'après vos mesures ».
- **Modèle le plus juste d'hier** : dès que les mesures de la veille sont notées (ou d'un des 3 derniers jours), le Résumé
  et l'onglet Graphiques (Modèles des courbes) disent quel modèle a été le plus juste ce jour-là : écart moyen sur les tranches
  mesurées, sens de l'écart, comparaison avec la moyenne des modèles utilisés. Boutons « Afficher … sur les courbes »,
  « Les 3 plus justes » et « Revenir à la moyenne » ; le classement du jour est dépliable dans Graphiques. Seuls les modèles
  qui ont répondu au calcul en cours sont proposés. Le cadre du Résumé se masque (✕) jusqu'au jour noté suivant. Cela ne change
  pas les chances de produire : pour choisir les modèles utilisés, le classement sur plusieurs jours reste la bonne base.
- **Export** en fichier pour tableur (séparateur « ; », virgule décimale) : mesures, prévisions, chaque modèle.
- Tout est gardé dans l'appareil utilisé (pas de serveur) : noter les mesures sur l'appareil où l'on fait « Calculer ».
  Les comparaisons commencent dès le premier jour noté qui a été prévu la veille.

## Correction d'humidité en altitude (Superbagnères)

Comparaison des prévisions enregistrées les 25/11, 27/11, 28/11 et 03/12 (échéances 0 à 72 h, 6 modèles par défaut) avec les courbes horaires SnowMaster des 4 tranches, du 22/11 au 07/12/2026. On mesure l'écart prévu − mesuré de la température humide.

| Tranche | Écart moyen | Air prévu sec (< 60 %) | Air prévu humide (≥ 85 %) |
|---|---|---|---|
| < 1600 m | +0,2 °C | +0,4 °C | −0,1 °C |
| 1600–1800 m | −0,6 °C | −1,0 °C | −0,3 °C |
| 1800–2000 m | −0,9 °C | −1,3 °C | −0,5 °C |
| ≥ 2000 m | −1,1 °C | −2,4 °C | −0,2 °C |

**Constat.** En altitude, la température humide prévue est trop froide, surtout quand l'air prévu est sec. Les modèles prévoient donc un air trop sec sur les pentes en altitude. Cela donnait des démarrages annoncés à tort.

**Pourquoi le calcul ne suffisait pas.** Open-Meteo corrige la température pour l'altitude de chaque point, mais garde la même humidité. Les canons, eux, étaient calculés depuis le point de référence avec la même quantité d'eau. Les deux méthodes restaient trop sèches en haut.

**Correction.** Au-dessus de 1530 m, l'écart à la saturation (100 % − humidité) est réduit de 9 % par 100 m, sans descendre sous la moitié de l'écart :

> RH corrigée = 100 − (100 − RH) × (1 − 0,09 × (altitude − 1530) / 100)

Exemple à 2070 m : 50 % prévus → 74 %.

Elle s'applique :
- à chaque scénario de chaque modèle, aux 4 points d'altitude ;
- à l'altitude exacte de chacun des 203 canons, pour le plan et le démarrage.

**Vérification.** On a calé la correction sur 3 prévisions et on l'a testée sur la 4e, à tour de rôle.

| Calcul | Heures annoncées à tort | Heures manquées | Score de Brier |
|---|---|---|---|
| Points des tranches | 95 → 52 | 31 → 57 | 0,064 → 0,057 |
| Canons | 105 → 47 | 25 → 50 | 0,068 → 0,058 |

Les prévisions deviennent plus prudentes en altitude : moins de fausses alertes, un peu plus d'heures non annoncées. Le score de Brier mesure la justesse des pourcentages (plus il est bas, mieux c'est).

**Réglage.** Une case dans Réglages › Correction d'humidité en altitude permet de revenir à l'humidité brute. La correction est active par défaut à Superbagnères. Elle est absente au Mourtis et à Bourg-d'Oueil, faute de mesures pour la caler.

**Calage à refaire.** Seules 16 journées étaient disponibles. Le calage sera refait avec les moyennes notées chaque matin.

## Correction locale : nébulosité et relief

Les modèles donnent la température d'une maille de 1 à 25 km, au relief lissé. La **correction locale** (onglet Réglages,
décochée par défaut depuis le bilan SnowMaster, mémorisée) rapproche les prévisions de ce qu'on mesure sur le terrain, à chaque point d'altitude et
pour chaque scénario :

- **Nuit claire** (et lever ou coucher du soleil) : par ciel clair et vent faible, la neige se refroidit en rayonnant vers
  le ciel ; l'air froid s'écoule et s'accumule dans les creux. Correction = −1,5 °C × ciel clair × facteur relief ÷ (1 +
  (vent/8 km/h)²). Ciel clair = 1 − (nuages bas + 0,7 × moyens + 0,3 × hauts), prévus par le meilleur modèle Open-Meteo
  (même demande que le soleil : aucun appel en plus). Facteur relief = (1 − TPI/100, entre 0,5 et 1,6) × (0,5 + 0,5 × ciel
  visible) : un creux (TPI négatif) refroidit plus, une bosse ou un replat dominant moins.
- **Jour** : pente face au soleil plus chaude, pente à l'ombre ou cachée par les montagnes plus froide (même calcul que
  pour les canons : 0,004 °C par W/m², réduit par le vent).
- Correction limitée de −4 à +3 °C ; l'humidité suit (même quantité d'eau dans l'air) ; la température humide et les
  chances sont recalculées. Les **canons** reçoivent la différence entre leur propre relief et celui du point de référence.
- **Relief** (Copernicus 90 m, calculé une fois pour toutes) pour chaque point et chaque canon : pente, exposition, hauteur
  des montagnes tous les 10° jusqu'à 25 km, **TPI** (altitude du point moins altitude moyenne entre 100 et 500 m autour :
  creux négatif, bosse positive) et part de **ciel visible**. La liste est affichée dans Réglages.
- Affichage : ligne de **nébulosité** dans le Récapitulatif, « correction locale » dans le détail de l'heure (Récapitulatif,
  Heure par heure) et parmi les raisons du croisement (« nuit claire », « soleil sur la pente »).
- Coefficients **estimés**, à comparer avec vos thermomètres.

**Points de Superbagnères replacés.** En calculant le relief, il est apparu que les anciens points tombaient sur le terrain
entre 1460 et 1820 m seulement (le « 1800 m plateau » était à 1553 m). Ils sont maintenant à la position de canons de la
bonne altitude : 1450 m = canon n° 3, 1800 m = canon n° 120 (plateau), 1900 m = n° 203, 2000 m = n° 211, 2100 m = n° 217,
2200 m = crête au-dessus du n° 219. Les prévisions viennent ainsi des bonnes mailles des modèles.

## Humidité de l'air (hygrométrie)

Un air sec est favorable à la neige de culture : la température humide est plus basse que celle de l'air.
À 1800 m, pour obtenir −2,5 °C de température humide, il faut −1,9 °C d'air à 90 % d'humidité, −0,6 °C à 70 %,
**+0,9 °C à 50 %** et **+2,8 °C à 30 %**. L'humidité relative (déjà téléchargée pour le calcul) est maintenant affichée :

- **Graphiques** : courbe « Humidité de l'air » heure par heure (moyenne des modèles choisis, zone de 8 scénarios
  sur 10, repère 70 %, humidité moyenne de chaque jour) ; bouton **Humidité** dans le diagramme des scénarios ;
- **Calendrier** : 💧 humidité moyenne du jour dans chaque carré (altitude choisie) et pour chaque altitude dans le
  détail du jour ; humidité moyenne pendant la production au clic sur une barre ;
- **Résumé** : humidité « en ce moment », au démarrage et moyenne de chaque fenêtre, 💧 humidité du jour dans les
  cartes « Jour par jour » ;
- **Tableaux** : tableau « Humidité moyenne par jour » (altitudes × jours, très sec ≤ 50 %, sec 50–70 %,
  humide 70–85 %, très humide > 85 %) ;
- **Mode simple** : humidité maintenant et humidité moyenne de chaque jour.

L'humidité affichée est la valeur du milieu des scénarios de chaque modèle, puis la moyenne des modèles choisis ;
l'humidité du jour est la moyenne des heures de la journée (heures restantes pour aujourd'hui).

## Iso 0 °C et limite pluie-neige

Dans l'onglet **Graphiques**, le graphique **Iso 0 °C et limite pluie-neige** montre heure par heure, sur 16 jours :

- l'**iso 0 °C** (ligne orange) : altitude où l'air passe sous 0 °C ;
- la **limite pluie-neige** (ligne bleue) : en dessous, il pleut ; au-dessus, il neige ;
- les altitudes de la station en pointillés (1450 m, 2200 m et l'altitude choisie) ;
- les **précipitations** en bas (mm/h), en blanc s'il neige à l'altitude choisie, en vert s'il pleut.

Choix du modèle : **Moyenne des modèles** (par défaut, avec en zone claire l'écart entre modèles), ou AROME, ARPEGE,
ECMWF, ICON, GFS, UKMO. Survoler ou toucher le graphique donne les valeurs de l'heure.

**Calcul** : un appel par modèle (6 appels en plus, 29 au total) demande la température, l'humidité et l'altitude des
niveaux 1000, 925, 850, 800, 700, 600 et 500 hPa au-dessus du plateau. L'iso 0 est la plus haute altitude où la
température passe à 0 °C ; la limite pluie-neige est la plus haute altitude où la température humide passe à +1 °C
(interpolation entre niveaux). Vérifié le 25/11/2026 : l'iso 0 calculé est à moins de 100 m de l'iso 0 fourni par
GFS et ICON ; la limite pluie-neige est à ±250 m de celle d'ICON-EU. AROME HD ne fournit pas ces niveaux.

## Inversions : vallée ↔ station

Les prévisions des 6 altitudes sont ramenées à l'altitude demandée par Open-Meteo avec un gradient standard : elles ne
peuvent pas montrer d'inversion. Le bloc **Inversions** (onglet Graphiques) utilise le modèle le plus fin, **AROME HD**
(1,3 km ; sinon AROME 2,5 km), **sans correction d'altitude** (`elevation=nan`), à 5 points du fond de la vallée de Luchon au
haut de la station (altitudes du relief du modèle : environ 680, 880, 1730 et 1870 m). 1 appel de plus, prévision à environ
2 jours.

- Une ligne par point ; **zone orange** = inversion (la température monte d'au moins 0,5 °C en montant).
- Détail d'une heure : température et humidité à chaque point, variation de la vallée à la station.
- **Simulateur** : message « inversion prévue » pour l'heure en cours, avec le bouton « Simuler avec la vallée en 2ᵉ mesure »
  (prévision à la référence + fond de vallée AROME HD en 2ᵉ mesure) ; « Utiliser les prévisions » à 650 m prend le fond de
  vallée AROME HD au lieu d'un calcul depuis 1800 m.
- **Récapitulatif** : « inversion prévue » apparaît dans les raisons de l'heure touchée.

## Vent et précipitations

Onglet **Graphiques**, sous l'iso 0 : un graphique combiné heure par heure à l'altitude choisie.

- **Vent** (ligne blanche, échelle de gauche en km/h) : moyenne des modèles choisis, zone claire = 8 scénarios sur 10.
  Trait orange = seuil de vent des Réglages ; au-dessus, la ligne devient orange (vent trop fort pour produire).
- **Précipitations** (barres, échelle bleue de droite de l'axe, en mm/h) : moyenne des 6 modèles en altitude (AROME, ARPEGE,
  ECMWF, ICON, GFS, UKMO), déjà téléchargés pour l'iso 0 (aucun appel en plus). Blanc = neige à l'altitude choisie
  (limite pluie-neige plus basse), bleu = pluie.
- En haut de chaque jour : vent maximal et cumul de précipitations. Toucher le graphique donne le détail de l'heure
  (vent, dispersion, seuil, précipitations, neige ou pluie, cumul du jour).

## Calendrier à 15 jours

Onglet **Calendrier** (le calendrier y prend toute la largeur) ; le temps de fonctionnement est dans l'onglet **Carte**, sous la carte des canons :

- **Temps de fonctionnement estimé** : une barre par altitude (2200 m en haut, 1450 m en bas) dont la longueur
  est le nombre d'heures des 15 prochains jours où l'on peut allumer l'installation, c'est-à-dire où au moins
  50 % des scénarios disent « production possible ». Partie bleu vif : 7 premiers jours ; bleu sombre : jours 8 à 15.
- **Calendrier**, façon calendrier Apple : une grille lundi → dimanche avec un petit carré par date pour les
  15 prochains jours (date du jour en rouge). Dans chaque carré, une mini-barre par altitude (2200 m en haut,
  1450 m en bas) sur 0 h – 24 h, allumée aux heures où l'on peut produire ; en bas, les heures de fonctionnement
  à l'altitude choisie ; un point de couleur donne la sûreté du jour. Toucher un carré affiche la journée en grand
  en dessous (une barre par altitude, heures exactes, trait « maintenant »), et toucher une barre en donne le détail
  (heures, chances, température humide la plus basse).

### Canons : démarrage de l'installation

Onglet **Carte**, bloc **Carte des canons** (le temps de fonctionnement estimé est en dessous ; le choix d'altitude est masqué dans
cet onglet, la carte et le temps de fonctionnement couvrant toutes les altitudes). Il applique la règle de démarrage : **au moins 25 canons à −3 °C de température
humide ou moins** (et un vent sous le seuil de l'onglet Réglages).

- **203 canons numérotés** (fichier `canons.kmz` fourni le 27/11/2026 : numéros et positions GPS). Le fichier ne contenant
  pas d'altitudes, elles ont été lues sur le relief Copernicus 90 m (API `elevation` d'Open-Meteo) : de 1436 à 2167 m ;
  le 25e canon le plus haut est à 1869 m. Seuls les numéros et positions sont dans la page (`CANONS` dans `index.html`).
- La température humide de chaque canon est calculée à son altitude à partir de l'air et de l'hygrométrie à 1800 m et de la
  variation avec l'altitude (même calcul que le profil de la montagne).
- Le calcul se fait **uniquement d'après les prévisions** (pas d'après les curseurs du simulateur).
- **Jour par jour** : le jour est **le même que celui choisi dans le calendrier** (toucher un carré du calendrier ou un jour
  du bloc Canons change les deux) ; sélecteur de jour (15 jours, avec le nombre d'heures où l'on peut
  démarrer), barres heure par heure du nombre de canons prêts (vert : démarrage possible, orange : vent trop fort), heures
  de démarrage possibles ; air, hygrométrie et vent prévus à 1800 m, variation prévue par les modèles en altitude
  (sinon calcul automatique).
- **Soleil** (case « Tenir compte du soleil », cochée par défaut et mémorisée) : l'ensoleillement modifie la température
  de l'air près des canons.
  - Relief : pour chaque canon, **pente**, **exposition** et **hauteur de l'horizon** (montagnes) tous les 10°, calculées une
    fois pour toutes sur le relief Copernicus GLO-90 jusqu'à 25 km (`CAN_SUN` dans `index.html`). Les canons sont surtout
    exposés nord à est ; au sud, les sommets cachent le soleil jusqu'à environ 17° de hauteur. Au 21 décembre, 51 canons
    ne voient jamais le soleil direct ; les autres le voient en moyenne 3,8 h.
  - Position du soleil calculée pour chaque heure (vérifiée : 23,8° de hauteur à midi solaire le 21 décembre).
  - Soleil prévu : rayonnement direct (`direct_normal_irradiance`) et durée d'ensoleillement du meilleur modèle Open-Meteo
    (1 appel de plus) ; s'il ne répond pas, moyenne de l'ensemble GFS ; sinon, le soleil n'est pas pris en compte.
  - Effet : écart de température = 0,004 °C par W/m² × (soleil direct reçu par la pente du canon − soleil reçu par un terrain
    plat dégagé), divisé par (1 + vent/15 km/h), limité à ±3 °C ; l'hygrométrie suit (même quantité d'eau dans l'air).
    Une pente face au soleil se réchauffe, une pente à l'ombre se refroidit par rapport aux prévisions (qui valent pour un
    terrain moyen). Ce coefficient est une **estimation** : à ajuster avec des relevés de température sur les pistes.
  - Toucher un canon donne son exposition, sa pente, ses heures de soleil direct du jour (relief seul) et l'effet à l'heure choisie.
- **Relief sur le plan** (case « Relief sur le plan », cochée par défaut et mémorisée) : ombrage éclairé du nord-ouest, teinté
  selon l'altitude, et courbes de niveau tous les 50 m, marquées et chiffrées tous les 200 m. Grille du relief Copernicus GLO-90
  (90 m) interpolée tous les 45 m sur la zone des canons plus 350 m de marge (98 × 63 points, 974 à 2378 m), rangée dans la page
  (`RELIEF_SB` dans `index.html`, 16 Ko) : aucune demande réseau. Altitude des canons d'après cette grille : 6,5 m d'écart moyen.
- **5 scénarios au lieu d'un seul.** Un scénario moyen donnait du tout ou rien (presque tous les canons prêts, ou aucun).
  Le calcul prend maintenant 5 scénarios des modèles choisis à l'altitude de référence, du plus doux au plus froid (rangs
  10, 30, 50, 70 et 90 % de la température humide ; chaque modèle compte autant, quel que soit son nombre de scénarios).
  « Démarrage probable » : au moins 25 canons prêts dans 3 scénarios sur 5 ou plus ; « incertain » : dans 1 ou 2.
  Chaque canon a sa probabilité d'être prêt (couleur « Prêt » du plan : 4-5, 3, 1-2 scénarios sur 5 ; fiche du canon).
  Barres horaires : canons prêts du scénario médian, avec un trait du scénario le plus doux au plus froid.
- **25 enneigeurs minimum** à Superbagnères (réglage du domaine `canonsMin`). Cote du canon n° 221 : 2122 m (relevé sur place).
- **Prêt** = température humide de −3 °C ou moins **et** vent sous le seuil des Réglages **à l'altitude du canon** (vent
  interpolé entre les points de prévision 1450, 1800, 1900, 2000, 2100 et 2200 m). Le cadre indique combien de canons sont
  assez froids, combien sont arrêtés par le vent, l'humidité et le vent sur l'ensemble des canons et les précipitations
  (pluie ou neige selon l'altitude des canons). Barres horaires : hauteur = canons assez froids ; vert = au moins 25 prêts ;
  orange = le vent empêche le démarrage.
- **Plan** des canons, avec le choix de la couleur (mémorisé) : **Prêt** (vert prêt, orange froid mais trop de vent, jaune
  limite −2,5 à −3 °C, gris trop doux), **Humide**, **Air**, **Humidité**, **Vent**, **Soleil** (réchauffé au soleil, refroidi
  à l'ombre). La légende compte les canons de chaque couleur. Toucher un point donne tout sur le canon : numéro, altitude,
  air (dont l'effet du soleil), humidité, température humide, vent, exposition et heures de soleil, et la raison (trop doux,
  avec l'air qu'il faudrait ; vent trop fort) ; **liste des numéros** des canons prêts.

## Autres sites météo

En bas de l'onglet **Résumé** (et du mode simple), des boutons ouvrent dans un nouvel onglet les pages de
Superbagnères sur d'autres sites, pour comparer (adresses vérifiées le 22/11/2026) :

| Bouton | Page |
|---|---|
| Météo-France | bulletin montagne « Superbagnères 1800 m » (`meteofrance.com/meteo-montagne/superbagneres-1800m/314701`) |
| Meteociel — Diagramme GFS | diagramme d'ensemble GEFS à 30 scénarios pour Luchon-Superbagnères (42.768 N, 0.577 E) |
| Meteociel — AROME ensemble | diagramme PE-AROME (ensemble AROME de Météo-France) au même point |
| Meteociel — AROME heure par heure | prévisions fines AROME, page Luchon-Superbagnères n° 40001 |
| Meteociel — Tendances | tendances à 10 jours, page n° 40001 |
| Meteoblue — Semaine / Comparaison des modèles | pages calculées pour les coordonnées et l'**altitude choisie** |
| Snow-forecast | page de la station, **bas / milieu / haut** selon l'altitude choisie (< 1700 m, < 2100 m, au-dessus) |

Rien n'est récupéré automatiquement de ces sites : ce sont de simples liens.

## Mode simplifié

Le bouton **Mode simple** en haut à droite affiche seulement l'essentiel pour l'altitude choisie :

- **Maintenant** : production possible OUI ou NON (la majorité des scénarios dit oui pour l'heure en cours),
  avec la température humide et le vent ;
- **Prochain démarrage possible** : jour et heure, dernière heure favorable, chances et sûreté de la prévision ;
- **Les 7 prochains jours** : une grosse réponse par jour, selon les chances d'avoir au moins 4 h de production :
  **OUI** à 70 % ou plus, **PEUT-ÊTRE** de 40 à 69 %, **NON** en dessous, avec les heures de démarrage → arrêt
  et la sûreté.

Les onglets sont masqués dans ce mode. Le bouton **Mode complet** (ou « Voir le détail ») les fait revenir.
Le mode choisi est gardé dans le téléphone. Le calcul suit les seuils et les modèles réglés dans le mode complet.

## Affichage : lisibilité et blocs à la carte

- **Taille du texte** : le bouton **Aa** en haut passe de Normal à Grand (+12 %) puis Très grand (+25 %).
  Le même choix est dans Réglages › Affichage. La barre du haut et les onglets restent sur une ligne.
- **Contraste renforcé** : textes gris plus clairs et traits plus visibles (plein soleil, écran sombre).
- **Présentation compacte** : moins d'espace entre les blocs pour en voir plus d'un coup.
- **Onglets affichés** : décochez ceux dont vous ne vous servez pas (Réglages reste toujours là) ;
  les boutons restants s'élargissent.
- **Blocs de chaque onglet** : dans Réglages › Affichage, choisissez un onglet puis cochez les blocs à garder
  et rangez-les avec ↑ ↓.
- **Replier un bloc** : le bouton ▾ à droite du titre d'un bloc ne laisse que le titre ; touchez-le à nouveau
  pour le déplier.

Ces choix sont gardés dans le téléphone et valent pour les 3 domaines. « Revenir à l'affichage d'origine »
remet tout comme au départ.

## Le calcul

1. **Pression à l'altitude** : `P = 1013,25 × (1 − 2,25577e-5 × altitude)^5,25588` (hPa).
2. **Température humide** `Tw`, heure par heure, trouvée par dichotomie dans
   `es(Tw) − 0,00066 × (1 + 0,00115 × Tw) × P × (T − Tw) = e`,
   avec `es(T) = 6,112 × exp(17,62 × T / (243,12 + T))` et `e = humidité/100 × es(T)`.
   Contrôle : 0 °C et 50 % d'humidité à 1800 m donnent −3,3 °C (vérifié au chargement de la page).
3. **Production possible** si `Tw ≤ −2,5 °C` **et** vent à 10 m `≤ 15 km/h`.
   Les deux seuils se règlent dans la page.
4. **Niveaux** : de −2,5 à −3 °C = limite ; −3 °C ou moins = production ; −6 °C ou moins = excellent.
5. **Pourcentage de chances** : pour chaque heure, part des membres (scénarios) de chaque
   modèle choisi qui disent « production possible », puis moyenne entre les modèles choisis
   (chaque modèle compte autant, quel que soit son nombre de membres). Par défaut, ce sont les
   6 modèles d'ensemble. Un modèle déterministe compte comme un modèle avec un seul scénario
   (0 % ou 100 %). Au-delà de la portée d'un modèle, la moyenne continue avec les autres.
6. **Fenêtres** : de la première à la dernière heure où au moins 50 % des scénarios disent oui,
   seulement si elles durent au moins 3 h.
7. **Tableau par jour** : part des scénarios qui ont au moins 4 h de production dans la journée
   (pour aujourd'hui, seulement sur les heures restantes).

Les coordonnées de chaque point sont envoyées avec le paramètre `elevation`, qui corrige
la prévision pour l'altitude exacte. Les 6 points partent dans le même appel.
Fuseau horaire Europe/Paris, vent en km/h, 16 jours de prévision (moins pour les modèles qui
vont moins loin). Les 7 premiers jours sont affichés d'office ; les jours 8 à 16, moins sûrs,
s'ouvrent avec un bouton « Voir les jours 8 à 16 ».

## Points utilisés

| Altitude | Rôle | Latitude | Longitude | Altitude du terrain à ces coordonnées* |
|---|---|---|---|---|
| 1450 m | bas de station | 42.7556 | 0.5747 | 1456 m |
| 1800 m | plateau | 42.7576 | 0.5747 | 1567 m |
| 1900 m | booster | 42.7530 | 0.5650 | 1468 m |
| 2000 m | | 42.7480 | 0.5560 | 1499 m |
| 2100 m | haut de station | 42.7440 | 0.5480 | 1596 m |
| 2200 m | | 42.7395 | 0.5410 | 1820 m |

\* Relief Copernicus 90 m, lu via l'API `elevation` d'Open-Meteo le 22/11/2026.
Les coordonnées sont approximatives : c'est le paramètre `elevation` qui impose l'altitude
utilisée pour corriger les prévisions, donc le calcul se fait bien à 1450, 1800… 2200 m.
Les coordonnées servent seulement à choisir la maille du modèle. Le point à 1450 m est provisoire
(point le plus proche du plateau à environ 1450 m sur le relief) : à remplacer par les
coordonnées réelles du bas de station.
Le contrôle « le modèle renvoie-t-il des données ? » se fait sur le point 1800 m.

## Modèles météo

Chaque modèle est appelé séparément ; un modèle en panne ne bloque pas les autres.
La page garde seulement ceux qui renvoient des données au point 1800 m et affiche la liste des autres.

### Modèles d'ensemble (pourcentages de chances)

API `https://ensemble-api.open-meteo.com/v1/ensemble`. Tous testés le 22/11/2026 sur les points d'altitude,
avec 16 jours demandés à partir de minuit (384 h au maximum).

| Modèle | Code | Membres | Portée mesurée |
|---|---|---|---|
| ECMWF | `ecmwf_ifs025` | 51 | 364 h (15 j) |
| ECMWF IA | `ecmwf_aifs025` | 51 | 373 h (15 j) |
| GFS (États-Unis) | `gfs_seamless` | 31 | 384 h (16 j) |
| ICON (Allemagne) | `icon_seamless_eps` | 40 | 182 h (7,5 j) |
| GEM (Canada) | `gem_global` | 21 | 384 h (16 j) |
| UKMO (Royaume-Uni) | `ukmo_global_ensemble_20km` | 18 | 248 h (10 j) |

Pour le GFS, `gfs_seamless` remplace `gfs025` : ce sont les mêmes 31 scénarios (30 + 1 de contrôle,
comme le diagramme GEFS de Meteociel), à 0,25° jusqu'à 10 jours puis à 0,5° jusqu'à 16 jours.
`gfs025` seul s'arrête à 10 jours (250 h).

### Modèles déterministes (précision à court terme)

API `https://api.open-meteo.com/v1/forecast`. Testés le 22/11/2026 sur le point 1800 m, avec
16 jours demandés à partir de minuit (384 h au maximum). La portée dépend de l'heure du dernier
calcul du modèle et varie donc de quelques heures d'un jour à l'autre.

| Modèle | Code | Maille | Portée mesurée | Dans les fenêtres 48 h |
|---|---|---|---|---|
| AROME HD (prioritaire) | `meteofrance_arome_france_hd` | 1,5 km | 62 h | oui ★ |
| AROME | `meteofrance_arome_france` | 2,5 km | 62 h | oui |
| HARMONIE (Danemark) | `dmi_harmonie_arome_europe` | 2 km | 70 h | oui |
| HARMONIE (Pays-Bas) | `knmi_harmonie_arome_europe` | 5,5 km | 73 h | oui |
| ICON-EU | `icon_eu` | 7 km | 128 h | oui |
| ARPEGE | `meteofrance_arpege_europe` | 10 km | 110 h | oui |
| UKMO | `ukmo_global_deterministic_10km` | 10 km | 170 h | oui |
| Météo-France (mixte) | `meteofrance_seamless` | 1,5 à 25 km | 110 h | non |
| ECMWF | `ecmwf_ifs025` | 25 km | 364 h | non |
| ECMWF IA | `ecmwf_aifs025_single` | 25 km | 373 h | non |
| ICON | `icon_global` | 13 km | 182 h | non |
| GFS | `gfs_global` | 13 km | 384 h | non |
| GEM | `gem_global` | 15 km | 242 h | non |
| JMA (Japon) | `jma_gsm` | 55 km | 271 h | non |
| CMA (Chine) | `cma_grapes_global` | 15 km | 130 h | non |

Cas particuliers constatés le 22/11/2026 :

- `gfs_graphcast025` (GraphCast) et `kma_gdps` (KMA) répondent mais **sans aucune valeur**
  pour Superbagnères. Ils restent dans la liste au cas où les données reviennent ; en attendant,
  la page les affiche dans « Modèles indisponibles ».
- `italia_meteo_arpae_icon_2i` (ICON-2I) **ne couvre pas** Superbagnères
  (« No data is available for this location ») : il a été retiré de la page.

## Limites à connaître

- Open-Meteo gratuit autorise 10 000 appels par jour et par adresse internet. Chaque appui sur
  **Calculer** fait 29 appels (les 6 altitudes partent ensemble dans chaque appel) : pas de souci pour un usage normal depuis un téléphone.
  Si le quota est dépassé, les modèles concernés apparaissent dans « Modèles indisponibles ».
- Avec 16 jours, un calcul télécharge environ 8 Mo (surtout les ensembles ECMWF et ICON) :
  préférer le wifi ou une bonne couverture 4G.
- C'est une aide à la décision : les mesures sur place (sonde, hygromètre, anémomètre) restent la référence.

Données météo : [Open-Meteo.com](https://open-meteo.com/), licence CC BY 4.0.
