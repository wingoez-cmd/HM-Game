# Hospitality Managers Challenge : récap technique complet

> Document de référence pour comprendre, maintenir ou **recréer entièrement** le jeu.
> État décrit : **V14** (dépôt GitHub `wingoez-cmd/HM-Game`, commit `a580c46`, 20/11/2026).
> En ligne : **https://hm-challenge.up.railway.app**

---

## 1. Le concept en 5 lignes

Le joueur est **Hospitality Manager (HM)** sur un campus de bureaux. Des salariés envoient des demandes (« Fuite sous le lavabo », « Le disjoncteur a sauté »…). Le HM **lit le message** et l'**affecte au bon corps de métier** avant que la patience du salarié n'expire. Les intervenants se déplacent dans les tours (ascenseur, réparation, retour). Plus le campus grandit (1 → 5 tours), plus il faut gérer les **heures de pointe**, embaucher et prioriser.

Jeu **mobile d'abord** (portrait), jouable aussi au clavier sur ordinateur.

---

## 2. Architecture

| Élément | Rôle |
|---|---|
| `index.html` | **Tout le jeu** dans un seul fichier : HTML + CSS + JavaScript vanilla, sans framework ni build. ~1 300 lignes. |
| `server.js` | Serveur Node (http + `ws`). Sert `index.html` (en injectant `window.DUEL=1`), les fichiers de `public/`, et relaie les **duels** en WebSocket sur `/ws`. |
| `public/` | App installable (PWA) : `manifest.webmanifest`, `sw.js` (hors-ligne), icônes 192/512/maskable/apple-touch, `og-image.png` (aperçu de lien 1200×630). |
| `package.json` | Une seule dépendance : `ws@8`. Script `start` = `node server.js`. Node ≥ 18. |

**Choix techniques clés**
- Pas de React ni de canvas : DOM + CSS. Les cartes de tickets et les étages sont créés **une fois** puis mis à jour par classes et styles (jamais reconstruits à chaque image, sinon les taps se perdent et les animations se rejouent).
- Boucle de jeu en `requestAnimationFrame`, avec un `dt` plafonné à 0,1 s. Un jeton `loopTok` garantit qu'une seule boucle tourne à la fois.
- Sauvegarde dans `localStorage` (clé `jeuDuHM_v1`), toujours dans un `try/catch`.
- Police **Rubik** (Google Fonts). Sons et musique **générés en WebAudio** (aucun fichier audio).
- Le même `index.html` tourne à deux endroits : sur Railway (duel et PWA actifs) et comme artefact claude.ai (duel désactivé, avec un lien vers Railway). La détection se fait via `window.DUEL`.

---

## 3. Écrans

1. **Menu** : logo, encart « défi reçu » (si lien `#defi-…`), pseudo, **sélecteur de niveau** (🌱 Débutant / ⭐ Confirmé / 🔥 Expert), boutons Campagne, ⏱️ Chrono, 🏆 Classement, ⚔️ Duel, 📲 Installer l'app, Nouvelle partie, carte du campus, règles.
2. **Brief** (avant chaque journée de campagne) : jour, carte des tours (nouvelle tour en surbrillance), ⚠️ alerte d'embauche, 🎯 défis du jour, 📅 encart semaine (métiers qui arrivent ou partent, jours de panne d'ascenseur), équipe du jour, **boutique**, astuce, bouton « C'est parti ».
3. **Jeu** : HUD (jour + icône de niveau, horloge, 🎵 🔊 ⏸, satisfaction, score, €), bandeau adversaire (duel), **zone des tours** (ciel, tours 3D, intervenants, bannières, événements), **liste des tickets**, **4 gros boutons métier** en bas.
4. **Fin de journée** : étoiles, stats, défis réussis, gains, boutique, Continuer / Partager / Menu.
5. **Fin de chrono** : score, record, comparaison avec le défi reçu, lien de défi à copier.
6. **Classement** : onglets Chrono et Campagne (10 meilleurs, sur l'appareil).
7. **Duel** : création ou rejoindre par code, attente, compte à rebours, résultat et revanche.
8. **Installer l'app** : bouton natif Android (`beforeinstallprompt`) ou instructions iPhone (Safari → Partager → Sur l'écran d'accueil).

---

## 4. Données du jeu

### Bâtiments
| Tour | Étages | Couleurs (clair, principal, ombre) |
|---|---|---|
| A | 7 | `#9ec5ff` `#4a7fe0` `#22427f` |
| B | 22 | `#b3bdf5` `#6470d8` `#2e3577` |
| C | 6 | `#a6dcf5` `#3f9ccc` `#1d4f6b` |
| D | 7 | `#c3c9e8` `#7880b8` `#383d66` |
| E | 8 | `#a8d0f0` `#4f8ec4` `#24476a` |

L'étage 0 est le RDC. La Tour B a une antenne.

### Corps de métier (9)
| id | Icône | Nom | Couleur | Statut |
|---|---|---|---|---|
| plomb | 🔧 | Plombier | `#4fa3f7` | base |
| elec | ⚡ | Électricien | `#ffc94d` | base |
| manu | 📦 | Manutention | `#9b8cff` | base |
| prop | 🧹 | Propreté | `#4fd69c` | base |
| serr | 🔑 | Serrurier | `#ff8a5b` | rotation |
| stor | 🪟 | Storiste | `#ff7eb6` | rotation |
| sure | 🛡️ | Sûreté | `#ff5c6c` | rotation |
| cvc | ❄️ | CVC | `#5fd8e6` | rotation |
| info | 💻 | Informatique | `#b6e04a` | rotation |

Chaque métier a une palette de 4 teintes pour les boutons en relief (`pal`). Seuls **4 métiers sont actifs à la fois** (`G.trades`).

### Textes
- `MSG[métier]` : 12 messages de salariés par métier, à lire pour trouver le bon métier.
- `CHAINS` : 13 paires de tickets enchaînés (ex. fuite 🔧 → inondation à éponger 🧹 ; effraction 🔑 → caméras 🛡️). Une chaîne ne sort que si ses 2 métiers sont actifs.
- `VIPMSG` (1 par métier) et `CLUMSY` (2 par métier) : utilisés par les attaques du duel.
- `BLACKOUT` : 5 messages pour la coupure générale.
- `NAMES` : 24 prénoms, avec un avatar emoji déterminé par le prénom. `GRUMPS` : 6 râleurs (Gérard 🧓, Martine 👵, Jean-Michel 👨‍🦳, Brigitte 👩‍🦳, Didier 🧔‍♂️, Josiane 👵).

---

## 5. Moteur de jeu et équilibrage

### Temps
- Une journée = **150 s réelles** pour 8h → 19h. Chrono = 60 s. Duel = 90 s.
- Périodes (multiplicateur `k` de fréquence, avec un poids par métier pendant les rushs) :

| Heures | k | Événement |
|---|---|---|
| 8h00–8h15 | 0,85 | |
| 8h15–9h45 | 1 | ☕ Rush du matin (électricité, informatique ↑) |
| 9h45–11h45 | 0,6 | |
| 11h45–14h00 | 0,9 | 🍽️ Pause déjeuner (propreté ×2,2, CVC ↑) |
| 14h00–16h30 | 0,6 | |
| 16h30–18h15 | 0,85 | 🏃 Rush du soir (manutention ×2, serrurier, sûreté, stores ↑) |
| 18h15–19h | 0,45 | |

### Apparition des tickets
Chaque tour, à chaque image : `P(spawn) = base × k × diff × événement × niveau.rate / (1 + 0,25 × (nbTours − 1)) × dt`
- `base` = 0,36 au jour 1, 0,28 ensuite, 0,34 en chrono/duel.
- `diff = 1 + 0,07 × (jour − 1)`, plus 0,1 par jour après le jour 5.
- **Anti-temps mort** : si aucun ticket n'est affiché depuis 2,5 s, un ticket apparaît.
- Urgence 🚨 à partir du jour 2 : probabilité `(0,06 + 0,012 × min(10, jour)) × niveau.urg`.
- Chaîne : 12 % (6 % au jour 1).
- Râleur : 22 % des tickets viennent d'un des râleurs du jour.

### Patience d'un ticket (secondes)
`(urgent ? 11 : 21) × niveau.pat × (1 + 0,15 × niveauCafé) × max(0,72 ; 1 − 0,03 × (jour − 1))`
- Râleur : × max(0,5 ; 0,95 − 0,1 × (visites − 1)).
- VIP : × 0,75 (PDG) ou × 0,6 (attaque de duel).
- La liste est triée par patience restante. Le ticket **le plus urgent est sélectionné automatiquement**.

### Niveaux
| Niveau | pat | rate | urg | Points |
|---|---|---|---|---|
| 🌱 Débutant (défaut) | 1,8 | 0,7 | 0,6 | ×1 |
| ⭐ Confirmé | 1,35 | 0,85 | 0,85 | ×1,25 |
| 🔥 Expert | 1,05 | 1 | 1 | ×1,5 |

### Intervenants
- Mission = **aller** `(0,8 + étage × 0,2) × facteurAscenseur` + **réparation** `rand(2,2 ; 3,8) × facteurOutils` + **retour** (0,6 × aller).
- Bouton grisé si personne n'est libre, avec affichage « ⏳ Ns » avant le prochain retour.
- Les points se déplacent dans la cage d'ascenseur de la tour, colorés selon le métier.

### Affectation (tap sur un bouton)
- **Bon métier** : points = `(100 + 60 × patienceRestante%) × (urgent ? 2 : 1) × (VIP ? 3 : 1) × combo × niveau.mult` ; gain 12 € (25 € si urgent).
- **Combo** : +1 si moins de 3,2 s depuis la réussite précédente ; multiplicateur `1 + 0,1 × (combo − 1)`, plafonné à ×3.
- **Mauvais métier** : satisfaction −3, patience −25 %, combo et série remis à zéro, la carte tremble.
- **Ticket expiré** : satisfaction −8 (−11 râleur, −14 urgent ou VIP), secousse de l'écran.
- **Fin de réparation** : satisfaction +1,5 (+4 si urgent). Si le ticket est le 1er d'une chaîne, le 2e apparaît au même étage. Chaîne bouclée : +150 points.
- Satisfaction à 0 : journée ratée, à refaire (l'argent est conservé).

---

## 6. Campagne

- **Progression** : jour 1 = Tour A ; une tour de plus chaque jour jusqu'au jour 5 ; ensuite mode infini, de plus en plus dur. Format « S1 · Lundi » (5 jours par semaine).
- **Rotation hebdomadaire (V14)** : la semaine 1 utilise les 4 métiers de base. À partir de la semaine 2, **2 métiers partent et 2 arrivent** (file d'attente serrurier → storiste → sûreté → CVC → informatique, puis les sortants rejoignent la file), et **l'ordre des 4 boutons change**. Le tirage utilise un générateur aléatoire à graine fixe par semaine (`weekPlan(w)`) : il est donc identique pour tout le monde et à chaque rechargement.
- **Pannes d'ascenseur (V14)** : exactement **2 jours par semaine** (`elevDays(w)`, à graine fixe, jamais le jour 1), annoncés dans le brief. En campagne, l'ascenseur n'est jamais tiré au hasard.
- **Équipe** : 1 intervenant par métier actif + **renforts achetés pour une seule journée** (`S.hired`, remis à zéro à la fin de la journée). Prix d'un renfort : `30 + 25 × déjàAchetés`, 4 au maximum par métier.
- **Alerte d'embauche** (jours 2 à 5) : effectif conseillé `4 + 2 × (tours − 1)`. Si l'effectif est insuffisant, le premier appui sur « C'est parti » est bloqué et la page défile jusqu'à la boutique ; un second appui lance la journée quand même.
- **Améliorations permanentes** : 🛗 Ascenseurs express (trajets −20 %, 3 niveaux, 150/300/500 €), ☕ Café premium (patience +15 %, 120/250/400 €), 🧰 Outillage (réparation −20 %, 150/300/500 €), 🧑‍💼 HM adjoint (affecte seul un ticket toutes les 7/5/3,5 s, 400/700/1 000 €).
- **Fin de journée** : ⭐ 3 étoiles si ≥ 90 % résolus et satisfaction ≥ 50, 2 si ≥ 75 %, sinon 1. Bonus = étoiles × 40 € + satisfaction finale. Argent de départ : 150 €.
- **Défis du jour** (1 le jour 1, puis 2 par jour) : zéro erreur (80 €), X urgences (100 €), combo xN (100 €), max N abandons (120 €), 2 chaînes (90 €), satisfaction ≥ 80 % (80 €), 4 râleurs satisfaits (90 €).
- **Événements surprises** (1 par jour, 2 après le jour 5, à partir du jour 2) :
  - ⚡ Coupure générale (14 s, une tour) : rafale de 3 à 6 tickets d'électricité (ou d'informatique), la tour s'assombrit.
  - 👔 Visite du PDG (25 s, une tour) : tickets ×3 points mais moins patients, la tour brille en or.
  - 📦 Déménagement (25 s) : manutention ×4, fréquence ×1,5.
  - ⛈️ Orage (22 s) : plomberie ×3, propreté ×2,5, stores ×3, pluie, ciel sombre et éclairs.
  - 🛗 Ascenseur en panne (25 s, plutôt la Tour B) : les agents qui montent sont dans l'escalier et n'avancent presque plus (vitesse ×0,1). **Chaque tap sur la zone des tours = +1 étage** pour tous les agents bloqués (gros bouton « 👆 TAPOTE ! »). La descente se fait en **toboggan**, ×3 plus vite.
- **Aide visuelle** : l'icône du métier n'est affichée sur les tickets qu'au **jour 1** (tutoriel) et en chrono/duel.

---

## 7. Chrono et défis entre amis

- 60 s, 5 tours, 2 intervenants par métier de base, 1 événement aléatoire, pas d'améliorations.
- Lien de défi : `https://hm-challenge.up.railway.app/#defi-<pseudo>-<score>-<niveau>`. Celui qui l'ouvre voit « X te défie : N pts », passe **automatiquement au même niveau**, et voit à la fin s'il a gagné.
- Seul un `#nom` simple passe par l'URL d'un artefact claude.ai, d'où ce format avec des tirets.

---

## 8. Duel 2 joueurs (Railway uniquement)

- 90 s, 5 tours, 4 métiers de base, sans événements. Le niveau est **celui du créateur**.
- **10 réussites d'affilée** (série remise à zéro par une erreur ou un abandon) = 1 attaque à envoyer :
  - 👔 **VIP** : une tour adverse pendant 15 s, 3 tickets VIP pressés (×3 points s'ils sont traités).
  - 🤪 **Visiteur maladroit** : 5 catastrophes en rafale chez l'adversaire, secousse et vibration.
- Bandeau du score adverse en direct, avec l'écart (▲ / ▼).
- **Protocole WebSocket** (`/ws`, JSON, 4 Ko max par message) :

| Client → serveur | Serveur → client |
|---|---|
| `{t:'create', name, lvl}` | `{t:'created', code}` (4 caractères, sans I/O/0/1) |
| `{t:'join', code, name}` | `{t:'start', me, opp, lvl, delay:3500}` aux 2 joueurs, ou `{t:'error', msg}` |
| `{t:'st', score, sat, streak}` toutes les 0,5 s | `{t:'opp', score, sat, streak}` |
| `{t:'atk', kind:'vip'\|'clumsy'}` | `{t:'atk', kind, from}` |
| `{t:'end', score}` | `{t:'oppend', score}` |
| `{t:'rematch'}` | `{t:'rematchreq'}` puis `start` quand les deux l'ont demandé |
| `{t:'leave'}` ou déconnexion | `{t:'left'}` (victoire par forfait) |

- Ping toutes les 25 s. Les salles sont en mémoire et disparaissent quand un joueur part.
- Invitation : `https://hm-challenge.up.railway.app/#duel-CODE`.
- ⚠️ Un redéploiement Railway coupe les duels en cours.

---

## 9. Visuel et son

- **Palette** : bleu marine (`#0f1530`, `#18214a`, `#222d5e`) + **or** (`#ffc94d`) comme seule couleur d'accent. Rouge réservé aux urgences et alertes, vert à la satisfaction. Les couleurs des métiers n'apparaissent que sur leurs boutons.
- **Relief** : boutons bombés (dégradé, reflet blanc en haut, ombre épaisse en dessous, enfoncement au tap), cartes avec ombre portée, sélection soulevée avec contour doré.
- **Tours en fausse 3D** : face avant (dégradé), face latérale et toit en `clip-path`, fenêtres en `repeating-linear-gradient`, ombre au sol, pelouse et route. Hauteur d'étage calculée selon la place disponible, et tours redessinées au redimensionnement.
- **Ciel** qui suit l'heure (6 points de couleur interpolés, de l'aube à la nuit), soleil en arc, nuages qui défilent, fenêtres éclairées après 17h48.
- **Effets** : confettis à chaque réussite, textes flottants (+points), bannières inclinées, halo pendant les rushs, vibrations.
- **Pas de clignotement des cartes** : l'animation d'entrée est une classe `enter` retirée à la fin, et le tri ne déplace que les cartes qui changent de rang.
- **Responsive** : `clamp()` sur les tailles, media queries < 370 px et hauteur < 660 px, **mode paysage** en grille (tours à gauche, tickets à droite).
- **Musique** procédurale (accords Do–La m–Fa–Sol, basse, charleston, arpège), qui passe de 102 à 140 BPM pendant les rushs et les événements. Le son et la musique se coupent séparément.

---

## 10. PWA (app installable)

- `manifest.webmanifest` : nom « Hospitality Managers Challenge », nom court « HM Challenge », `display: standalone`, `orientation: portrait`, couleurs marine.
- `sw.js` : met en cache l'interface au premier chargement. Il va chercher la version réseau d'abord (pour les mises à jour) et retombe sur le cache hors ligne, sans jamais toucher `/ws`. Le nom du cache contient le hash du commit (`RAILWAY_GIT_COMMIT_SHA`) injecté par le serveur.
- Le service worker n'est enregistré que sur Railway (`window.DUEL`).
- Balises de partage Open Graph et Twitter avec `og-image.png` pour l'aperçu sur WhatsApp, SMS et réseaux.

---

## 11. Sauvegarde (`localStorage['jeuDuHM_v1']`)

```json
{
  "S": { "day": 1, "money": 150, "score": 0, "hired": {}, "up": {"elev":0,"cafe":0,"outils":0,"tri":0,"adjoint":0},
         "started": false, "run": 1700000000000, "ch": {"day":1,"list":[{"id":"combo","n":6}]} },
  "best": 0, "bestChrono": 0, "sound": true, "music": true, "pseudo": "", "level": "deb",
  "lb": { "camp": [{"p":"Pascal","s":1234,"d":0,"run":0,"x":"Jour 3 · 🌱 Débutant"}], "chrono": [] }
}
```

---

## 12. Déploiement

| Où | Détail |
|---|---|
| **GitHub** | `wingoez-cmd/HM-Game`, branche `main` |
| **Railway** | Projet `jeu-du-hm`, service `jeu-du-hm`, environnement `production`. Build automatique (Railpack, Node) **à chaque push sur `main`** (1 à 2 min). Domaine : `hm-challenge.up.railway.app`. |
| **Artefact Claude** | « Hospitality Managers Challenge » sur claude.ai (même `index.html`, sans duel). Il est resté à la V13 et ne reçoit pas la V14. |
| **PC** | `Bureau\Projets\jeu-du-hm` |

En local : `npm install && npm start`, puis http://localhost:3000 (port pris dans `PORT`).

---

## 13. Historique des versions

| V | Apport |
|---|---|
| 1 | Jeu de base : 5 tours, 4 métiers, tickets, satisfaction, combo, boutique, jours successifs |
| 2 | Esthétique colorée, tours 3D, ciel dynamique, boutons en relief, confettis |
| 3 | Chaînes, événements surprises, râleurs, défis du jour, chrono + liens de défi, musique, responsive |
| 4 | Tri IA supprimé, palette marine et or, pictos lisibles sur les boutons indisponibles |
| 5 | Pictos de métier en chrono |
| 6 | Duel 2 joueurs (serveur WebSocket), attaques VIP et maladroit |
| 7 | Panne d'ascenseur : escalier au tap, toboggan |
| 8 | Suppression du clignotement des cartes |
| 9 | Déploiement Railway |
| 10 | Jour 1 rythmé, alerte d'embauche, PWA installable |
| 11 | Renommé « Hospitality Managers Challenge » |
| 12 | Domaine `hm-challenge`, aperçu de lien |
| 13 | 3 niveaux, demandes plus patientes |
| 14 | Rotation hebdomadaire de 9 métiers, 2 pannes d'ascenseur par semaine, renforts à la journée |

---

## 14. Pour tout recréer avec Claude

1. Donner ce fichier à Claude avec la consigne :
   *« Recrée le jeu décrit dans ce récap, en un seul `index.html` vanilla (pas de framework), plus `server.js` (Node + ws) et le dossier `public/` (PWA). Respecte exactement les valeurs d'équilibrage, la palette et le protocole du duel. »*
2. Pousser le code sur un dépôt GitHub, puis créer un service Railway lié à ce dépôt et générer un domaine.
3. Points d'attention à rappeler :
   - Ne jamais reconstruire les cartes ou les boutons à chaque image : utiliser des éléments DOM avec clé, mis à jour sur place.
   - Utiliser `pointerdown` (et non `click`) sur les boutons métier pour la réactivité mobile.
   - Ne lancer l'audio qu'après un geste de l'utilisateur.
   - Mettre `localStorage` dans un `try/catch`.
   - Tester sur des écrans de 320, 360 et 390 px de large et en paysage.
