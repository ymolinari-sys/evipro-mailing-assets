# Audit des assets mailing EVI PRO

Dépôt : `ymolinari-sys/evipro-mailing-assets` — 8 fichiers, 195 Ko.
Périmètre : conformité de marque, qualité technique et aptitude à l'usage e-mailing.

---

## Synthèse

| # | Constat | Gravité |
|---|---|---|
| 1 | Le **« O » de PRO est tronqué** dans les 3 déclinaisons du logo | Bloquant |
| 2 | `evipro-catalogue.jpg` est une couverture **GAFIC**, pas EVI PRO (QR code et URL tiers) | Bloquant |
| 3 | `evipro-logo-blanc.png` n'est **pas blanc** : il est beige `#F4F1E8`, identique au fichier « beige » | Majeur |
| 4 | Aucun logo lisible sur fond blanc (contraste 1,13:1 et 2,48:1) | Majeur |
| 5 | Les 3 déclinaisons du logo n'ont pas les mêmes proportions (3,55 / 3,63 / 3,76) | Majeur |
| 6 | Définition insuffisante pour les écrans retina (photo, catalogue, logo beige) | Majeur |
| 7 | Filets du bloc « PRO » à 1 px : disparaissent à l'affichage | Majeur |
| 8 | `evipro-logo-blanc.png` et `evipro-signe.png` sans anticrénelage (bords en escalier) | Mineur |
| 9 | Zone de protection quasi nulle (3 px) sur les deux signes 160×119 | Mineur |
| 10 | Poids : ~75 % d'économie possible sur les PNG | Mineur |
| 11 | Aucun fichier source vectoriel, aucune documentation | Mineur |

---

## Inventaire

| Fichier | Format | Dimensions | Poids | Couleur dominante |
|---|---|---|---|---|
| `evipro-logo-blanc.png` | PNG RGBA | 2422×1011 | 22,3 Ko | `#F4F1E8` |
| `evipro-logo-beige.png` | PNG RGBA | 320×103 | 18,6 Ko | `#F4F1E8` |
| `evipro-logo-coldblue.png` | PNG RGBA | 460×147 | 29,9 Ko | `#89ABAC` |
| `evipro-signe.png` | PNG RGBA | 1182×1064 | 8,5 Ko | `#F4F1E8` |
| `evipro-signe-beige.png` | PNG RGBA | 160×119 | 4,9 Ko | `#F4F1E8` |
| `evipro-signe-coldblue.png` | PNG RGBA | 160×119 | 5,0 Ko | `#89ABAC` |
| `evipro-photo-table.jpg` | JPEG RGB | 740×405 | 52,6 Ko | — |
| `evipro-catalogue.jpg` | JPEG RGB | 300×424 | 48,3 Ko | — |

Charte relevée : beige `#F4F1E8`, cold-blue `#89ABAC`. Deux couleurs seulement sur les 6 PNG.

---

## 1. Le « O » de PRO est tronqué — bloquant

Dans les trois déclinaisons du logo, la lettre finale du mot « PRO » est coupée net par une
verticale. Voir `audit/preuve-logo-o-tronque.png` : les **quatre extrémités** des arcs
(externe haut, interne haut, interne bas, externe bas) s'arrêtent exactement sur la même
colonne de pixels (x = 2265 sur le fichier 2422 px), alors que les arcs sont encore en train
de s'ouvrir vers la droite. Une lettre ouverte dessinée volontairement aurait des attaques
biseautées ou décalées, pas quatre coupes alignées au pixel près.

Origine probable : le plan de travail d'export était calé sur la droite du bloc
« CUISINES PROFESSIONNELLES », et le « O » qui dépassait a été rogné à l'export.
Le baseline, lui, est intact (le « S » final se termine naturellement).

Conséquence : le nom de la marque est amputé sur **tous** les supports produits à partir de
ces fichiers. C'est le point à corriger avant tout envoi.

Correctif : réexporter depuis le fichier vectoriel source avec une marge de sécurité.
À défaut de source, faire regénérer le logo par le graphiste.

## 2. `evipro-catalogue.jpg` n'est pas un asset EVI PRO — bloquant

Le fichier est la couverture du catalogue **GAFIC 1965 « Arts de la table » 2025/2026**.
Il porte le logo GAFIC, la mention « Votre expert », l'URL `www.gafic1965.com` et un **QR code**
qui renvoie vers ce tiers.

Trois problèmes :

- **Détournement de trafic** : le QR code et l'URL sortent le destinataire du parcours EVI PRO.
- **Rupture de charte** : univers fluo/pop, sans aucun rapport avec le couple beige / cold-blue.
- **Droits d'usage** : réutilisation d'un visuel tiers dans un mailing commercial — à valider
  contractuellement avec GAFIC avant diffusion.

À noter également : le millésime 2025/2026 sera périmé pour un envoi « rentrée 2026 ».

Correctif : remplacer par une couverture EVI PRO, ou obtenir l'accord écrit de GAFIC et
retirer/neutraliser le QR code.

## 3. Le fichier « blanc » est en réalité beige — majeur

`evipro-logo-blanc.png` est composé à 100 % de `#F4F1E8`, exactement la même couleur que
`evipro-logo-beige.png`. Il n'existe donc **aucune version blanche** du logo, et deux fichiers
sur trois font doublon de couleur sous des noms différents.

Correctif : renommer en `evipro-logo-beige-hd.png` et produire une vraie version `#FFFFFF`
si la charte en prévoit une.

## 4. Aucun logo lisible sur fond blanc — majeur

Ratios de contraste calculés (WCAG) :

| Combinaison | Ratio |
|---|---|
| beige `#F4F1E8` sur blanc | **1,13:1** |
| cold-blue `#89ABAC` sur blanc | **2,48:1** |
| cold-blue sur beige | 2,19:1 |
| cold-blue sur noir `#1A1A1A` | 7,03:1 |
| beige sur noir `#1A1A1A` | 15,41:1 |

Le fond par défaut de la quasi-totalité des clients mail est blanc, et le mode sombre force
souvent un fond clair→sombre de façon imprévisible. Sur fond blanc, le logo beige est
invisible ; le cold-blue est à la limite basse, d'autant que les lettres « PRO » sont en filet
fin (cf. point 7).

Correctif : produire une déclinaison foncée du logo pour les fonds clairs, ou verrouiller un
bandeau d'en-tête foncé avec `background-color` sur la cellule qui porte le logo.

## 5. Les trois déclinaisons ne sont pas interchangeables — majeur

Rapport largeur/hauteur du contenu réel (hors marges transparentes) :

- `evipro-logo-blanc.png` : **3,759**
- `evipro-logo-coldblue.png` : **3,630**
- `evipro-logo-beige.png` : **3,553**

Soit 5,8 % d'écart. Dans un gabarit e-mail où le logo est posé à largeur fixe (`width="180"`),
la hauteur varie de ~6 % d'une version à l'autre : le bandeau ne fait pas la même hauteur selon
la déclinaison utilisée, et les calages verticaux sautent. La comparaison des masques donne
18 à 20 % d'écart de forme.

Correctif : réexporter les trois variantes depuis la même source, mêmes marges, mêmes
dimensions.

## 6. Définition insuffisante pour les écrans retina — majeur

Il faut 2× la largeur d'affichage pour un rendu net sur mobile et écrans haute densité.

| Fichier | Largeur | Affichage courant | Facteur | Verdict |
|---|---|---|---|---|
| `evipro-photo-table.jpg` | 740 px | 600 px (pleine largeur) | **1,23×** | insuffisant, il faut 1200 px |
| `evipro-catalogue.jpg` | 300 px | 260–300 px | **~1,0×** | insuffisant, il faut 600 px |
| `evipro-logo-beige.png` | 320 px | 180 px | 1,78× | juste insuffisant |
| `evipro-logo-coldblue.png` | 460 px | 180 px | 2,56× | correct |

Les deux JPEG sont par ailleurs en baseline : les passer en **progressif** améliore l'affichage
sur connexion lente sans surcoût.

## 7. Filets du bloc « PRO » à 1 px — majeur

Les lettres « P », « R », « O » sont dessinées en contour fin, pas en plein. Épaisseur mesurée
sur la ligne médiane :

- `evipro-logo-beige.png` (320 px) : traits les plus fins à **1 px** — c'est le plancher, on ne
  peut pas descendre plus bas. À 180 px d'affichage, ils tombent à 0,56 px et se délavent.
- `evipro-logo-coldblue.png` (460 px) : 2 px, soit 0,78 px à l'affichage.

Résultat : « EVI » (plein) reste franc, « PRO » (contour) s'efface. Le logo se lit « EVI » à
petite taille.

Correctif : ne pas descendre `evipro-logo-beige.png` sous 400 px de large, ou utiliser une
version du logo au filet épaissi pour les petits formats.

## 8. Absence d'anticrénelage — mineur

`evipro-logo-blanc.png` et `evipro-signe.png` ont **0 %** de pixels semi-transparents : le canal
alpha est binaire, les diagonales et les courbes sont en escalier. Les autres fichiers ont un
anticrénelage correct (17 à 24 %).

Correctif : réexporter avec anticrénelage activé.

## 9. Zone de protection quasi nulle sur les signes — mineur

`evipro-signe-beige.png` et `evipro-signe-coldblue.png` (160×119) n'ont que **3 px** de marge,
soit ~2 % de la largeur. Le cadre du monogramme colle au bord du fichier : posé contre une
bordure de tableau ou un aplat, il paraîtra écrasé.

Ces deux fichiers sont en revanche géométriquement identiques entre eux (même bounding box,
même taux de transparence) — c'est la seule paire propre du lot.

Correctif : marge de 8 à 10 % de la largeur.

## 10. Poids : ~75 % d'économie disponible — mineur

Les PNG sont en RGBA 32 bits alors qu'ils ne contiennent que deux couleurs. Passage en palette :

| Fichier | Actuel | Optimisé | Gain |
|---|---|---|---|
| `evipro-logo-coldblue.png` | 29,9 Ko | 6,6 Ko | −78 % |
| `evipro-logo-beige.png` | 18,6 Ko | 4,2 Ko | −78 % |
| `evipro-logo-blanc.png` | 22,3 Ko | 11,3 Ko | −49 % |
| `evipro-signe-beige.png` | 4,9 Ko | 1,2 Ko | −76 % |
| `evipro-signe-coldblue.png` | 5,0 Ko | 1,3 Ko | −75 % |
| `evipro-signe.png` | 8,5 Ko | 4,2 Ko | −50 % |
| **Total PNG** | **89,2 Ko** | **28,8 Ko** | **−68 %** |

Sur un envoi de 5 000 destinataires, cela représente environ 300 Mo de bande passante en moins.

## 11. Pas de source vectorielle ni de documentation — mineur

Aucun `.svg`, `.ai`, `.eps` ni `.pdf` dans le dépôt, aucun `README`. Conséquences :

- impossible de corriger le « O » tronqué ou de produire un nouveau format sans repasser par
  le graphiste ;
- aucune trace des codes couleur officiels, des tailles d'affichage prévues, ni des textes
  alternatifs (`alt`) à utiliser dans le HTML.

Correctif : verser les sources vectorielles et un `README.md` fixant couleurs, zone de
protection, tailles minimales et `alt` de chaque asset.

---

## Ordre de traitement recommandé

**Avant tout envoi**
1. Corriger le « O » tronqué et réexporter les trois déclinaisons depuis une source unique (§1, §5).
2. Trancher le sort de `evipro-catalogue.jpg` : remplacement ou accord GAFIC (§2).

**Avant la mise au gabarit**
3. Produire une déclinaison lisible sur fond blanc (§4).
4. Renommer le fichier « blanc » et clarifier le jeu de déclinaisons (§3).
5. Refournir la photo en 1200 px et le catalogue en 600 px (§6).

**Finition**
6. Réexporter avec anticrénelage et marges correctes (§8, §9).
7. Optimiser les PNG en palette, passer les JPEG en progressif (§10, §6).
8. Verser les sources vectorielles et le `README` (§11).
