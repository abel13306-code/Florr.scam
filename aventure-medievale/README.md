# ⚔️ La Légende du Chevalier

Un jeu vidéo d'**aventure et d'exploration** dans un univers **médiéval**, entièrement en **français**.
Jouez à **Sire Gauvain**, un chevalier envoyé par le roi Aldric pour sauver le royaume !

Le jeu est 100 % HTML5 / JavaScript : **aucune installation**, il suffit d'ouvrir `index.html` dans un navigateur.

---

## 🏰 L'histoire

Morgane **la sorcière** a jeté un sort sur le château et son **dragon** a enlevé la **princesse Aurore**.
Le roi Aldric fait appel à vous, brave chevalier. Explorez le royaume, montez en niveau,
trouvez des trésors et délivrez la princesse !

## 🎺 La campagne des 10 niveaux (inspirée des quêtes d'Andor Junior)

Le royaume se traverse maintenant en **10 niveaux**, chacun avec sa propre quête.
Après chaque victoire, vous **avancez d'un niveau** ; vos points de vie, votre attaque
et votre épée sont **conservés** d'un niveau à l'autre. Vous commencez chaque niveau
avec **5 potions de soin**. En cas de défaite, vous réessayez le niveau en cours.

| Niveau | Titre | Quête |
|---|---|---|
| 1 | La Princesse enlevée | La chaîne originale : amulette, sorcière, clé, dragon, princesse |
| 2 | Les Loups Affamés | Chasser **8 loups** autour du village — gare au **Roi des Loups** et à ses crocs géants ! |
| 3 | L'Herbe Médicinale | Récolter **4 herbes lumineuses** et les rapporter à Pierre |
| 4 | Le Camp de Bandits | Éliminer le **chef des bandits** (forêt est) |
| 5 | La Licorne Perdue | **Escorter la licorne** jusqu'au Roi |
| 6 | Les Gors des Cavernes | Abattre le **chef des Gors** dans la grotte assombrie |
| 7 | Les Fragments de l'Étoile | Retrouver les **5 fragments d'étoile** |
| 8 | L'Assaut du Château | Abattre le **chef des Skarls** (château) |
| 9 | Le Dragon de Glace | Terrasser le **Dragon de Glace** (château) |
| 10 | La Bataille Finale | Vaincre le **Roi Sorcier** — 1 258 PV, 7 rayons d'étoiles, nova d'orbes et **phase de FURIE** en dessous de 40 % de vie ! |
| 11 | La Couronne du Roi | Trouver le **passage secret** entre les arbres (grand sud) et battre les **6 chevaliers rivaux** dans la cour cachée pour **devenir Roi** ! |

À partir du niveau 2, la porte du château est déjà ouverte : filez droit à votre quête !

## 🎮 Commandes

| Touche | Action |
|---|---|
| `ZQSD` / `WASD` / `Flèches` | Se déplacer |
| `ESPACE` | Attaquer à l'épée |
| `E` | Parler aux PNJ / ouvrir les coffres / monter ou descendre du cheval |
| `C` | Tirer un carreau d'arbalète (une fois l'arbalète obtenue) |
| `H` | Lancer un harpon (munitions infinies, une fois reçu d'Éloi) |
| `L` | Lancer la canne à pêche : visez l'eau pour pêcher ! |
| `M` | Changer d'arme en main : ⚔ épée (rapide) / 🔱 harpon (longue portée) |
| `F` | Manger (utilise le meilleur aliment) |
| `P` | Boire une potion de soin |
| `ENTRÉE` | Passer au niveau suivant après une victoire |

📱 Sur mobile : boutons tactiles affichés automatiquement.

## 🏠 Les portails des maisons et les salles au trésor

**Touchez la porte d'une maison** : un **portail magique** vous téléporte dans une
**salle au trésor** cachée (4 salles secrètes) ! Chaque salle contient :

- 🧰 **2 coffres** : potions, **Cœur de vitalité** (+6 PV max), **Gemme de force** (+2 attaque), **Gemme précieuse** (+60 XP)
- 🙋 Un **villageois réfugié** qui donne une **quête supplémentaire** :
  chasser des loups (→ 3 potions), terrasser des ogres (+6 PV max),
  débarrasser sa salle des gnomes (**+5 attaque**), faire fuir des bandits (**+2 défense**)
- 🌀 Un **portail de retour** violet pour ressortir de la maison

## ❄️ Le Dragon de Glace et ses boules de glace

Le Dragon de Glace (niveau 9) tire maintenant une **boule de glace dirigée vers vous** :
elle fait des dégâts **et vous gèle pendant 2 secondes** (impossible de bouger ou
d'attaquer). Esquivez-la à tout prix !

## 👻 La Lande Maudite

Au sud-ouest du royaume s'étend la **Lande Maudite** : une vaste zone (36 × 11 cases)
enveloppée d'un **brouillard permanent et tourbillonnant**, parsemée d'étangs noirs.
**Douze fantômes de chevaliers** translucides y dérivent — approchez-vous et ils vous
poursuivent (plus vite qu'ailleurs !) et crachent des **orbes d'âme glaciale**.
Sortez du brouillard ou foncez au corps à corps : ils sont tuables à l'épée,
et le **talisman esquive 50 % de leurs orbes** !

## 👑 La 11ᵉ quête : la Couronne du Roi

Après la victoire sur le Roi Sorcier, une dernière épreuve attend Sire Gauvain :
les **chevaliers du royaume** contestent sa gloire ! Le **Roi Aldric** vous le dira
lui-même : pour devenir **chevalier du Roi**, vous devez **défier les chevaliers du royaume**.
Un **passage secret de 36 blocs**, dissimulé **entre les arbres** au nord des grandes
terres de l'ouest, descend et **sort carrément des frontières de la carte habituelle**
(la carte a été étendue à 128 × 114 cases). Là, dans une forêt inconnue au-delà des
limites du royaume, s'ouvre la **cour cachée d'un château** — une enceinte close où campent **5 chevaliers
rivaux** en armure bleu acier et le redoutable **Champion du Roi** en or
(qui charge, épée au clair !). Battez-les tous et le roi Aldric vous remettra
**la couronne** : 👑 **vous deviendrez Roi du royaume !**

## 👑 Les chefs et leurs attaques spéciales

Tous les **chefs** ont une attaque supplémentaire :

| Chef | Attaque spéciale |
|---|---|
| 🐺 **Roi des Loups** (niveau 2) | **Crocs géants** : il bondit sur vous à toute vitesse |
| 🗡️ **Chef des Bandits** (niveau 4) | **Volée de couteaux** en éventail |
| 👹 **Chef des Gors** (niveau 6) | **Charge furieuse** |
| 🪖 **Chef des Skarls** (niveau 8) | **Lame de fer** projetée |
| 🧌 **Boss Ogre** (sud) | **Coup de masse dévastateur** (charge) |
| 🕷️ **Reine Araignée** (désert) | **Crache une toile** : paralysie de 2 secondes ! |

## 🏜️ Le désert de l'est et le grand sud

Un vaste **désert** s'étend à l'est du royaume (et au sud-est) : dunes de sable,
cactus épars, **slimes**, **araignées** rapides et leur redoutable
**Reine Araignée** (180 PV de base) qui lance des **toiles paralysantes** :
si elle vous touche, vous êtes **collé pendant 2 secondes** !

La carte s'est encore agrandie (**128 × 100 cases**) :
- 🏜️ le **désert lointain de l'est** (gnomes, slimes, araignées, coffre de gemme) le long de la grande route du désert,
- 🌲 le **grand sud** : une immense forêt profonde sous le Boss Ogre, avec de nouveaux ogres, loups, un villageois perdu (quête → +2 défense) et un coffre,
- 🛣️ de nouvelles **routes** relient le village au grand sud et au désert lointain.

## 🐉 Les gardiens du château

**Deux dragons gardent la princesse** dans le château à chaque niveau. Ils restent
calmes tant que vous restez loin, mais approchez-vous d'elle et ils font **exploser
leurs 5 boules de feu** ! Mieux vaut les affronter (ou les éviter habilement) avant
de délivrer la princesse.

## 🐴 Le cheval

Un **cheval** vous attend près du village (et à chaque niveau). Approchez-vous et
appuyez sur `E` pour **monter en selle** : vous allez **presque deux fois plus vite**
! Appuyez à nouveau sur `E` pour descendre.

## 🙋 Les villageois perdus et leurs récompenses

Trois **villageois perdus** (marqués d'un « ! ») errent dans les terres sauvages de
l'est et du sud. Parlez-leur avec `E` pour accepter leurs **quêtes secondaires** :

| Villageois | Quête | Récompense |
|---|---|---|
| Terres de l'est (nord) | Éliminer **5 gnomes** | 🧿 **Talisman** : esquive **50 % des projectiles** (boules de feu, glace, couteaux, orbes, toiles…) |
| Sud profond | Abattre **3 ogres** | ✨ **Enchantement** : **+5 attaque** permanente |
| Terres de l'est (sud) | Chasser **4 bandits** | 🏹 **Arbalète** : tirez des carreaux avec `C` ! (objet seul) |

Ils vous **remercient** en vous offrant l'objet, qui reste acquis pour toute la
campagne (même en changeant de niveau). Les quêtes **d'attaque** (enchantement,
charme de puissance) donnent **+5 attaque** ; les quêtes de **défense** (charme
protecteur) donnent **+2 défense** ; le **talisman** et l'**arbalète** sont des
objets spéciaux (aucun bonus d'attaque/défense).

💡 Bon à savoir : les monstres vaincus **comptent même si vous n'avez pas encore
rencontré le villageois** — la récompense vous attend dès votre retour.

## 👹 Ennemis

- 🟢 **Slimes** — faibles mais nombreux, parfaits pour gagner de l'expérience
- 🗡️ **Bandits** — ils patrouillent dans la forêt de l'est
- 🐺 **Loups** — rapides, ils chassent en meute autour du village
- 👑 **Le Roi des Loups** — un loup couronné aux crocs géants qui bondit sur sa proie
- 👹 **Gors** — créatures cornues des cavernes, lentes mais coriaces
- 🪖 **Skarls** — soldats casqués d'or qui gardent le château
- 🧌 **Ogres** — brutes à la massue qui rôdent dans la forêt profonde du sud…
- 🎩 **Gnomes** — petits, rapides et agaçants, dans les terres de l'est et du sud
- 🕷️ **Araignées** — elles rôdent dans le désert de l'est
- 👑 **Reine Araignée** — sa toile vous paralyse 2 secondes
- 👻 **Fantômes de chevaliers** — ils hantent la Lande Maudite et crachent des **orbes d'âme glaciale**
- 👑 **Le Boss Ogre** — un gros ogre couronné protège sa clairière au sud du royaume
- 🔮 **Morgane la sorcière** — elle lance des boules de feu depuis sa grotte
- 🐉 **Le Dragon** — il fait maintenant **exploser 5 boules de feu tout autour de lui** !
- ❄️ **Le Dragon de Glace** — version glacée et plus rapide du dragon
- 👑 **Le Roi Sorcier** — boss final, pluie d'étoiles en éventail

## 📈 Progression

Chaque monstre vaincu rapporte de l'**expérience**. En montant de **niveau**, vous gagnez
des points de vie et de l'attaque. L'**amulette** rendue à Pierre donne des bonus,
l'**épée enchantée** augmente vos dégâts (+3 attaque). Votre torche éclaire de mieux
en mieux au fil des niveaux et des quêtes.

⚠️ Toutes les créatures ont **1,5× plus de vie** qu'avant : les combats sont plus longs
et épiques !

## ⛵ La barque, les harpons et les deux armes (v5.13)

- **⛵ Barque navigable** : approchez-vous de la barque amarrée près du Pêcheur Éloi et appuyez sur `E` pour embarquer ! Naviguez librement sur la mer (également sur le sable pour accoster). Pour débarquer, longez la plage et appuyez sur `E`.
- **🔱 Harpons illimités (`H`)** : lancez des harpons dans la direction où vous regardez, avec des **munitions infinies** ! Ils volent au-dessus de l'eau et infligent +4 dégâts aux poissons et au Poisson-Lune.
- **🎣 Canne à pêche lancée (`L`)** : appuyez sur `L` pour lancer votre ligne. Si l'hameçon tombe dans l'eau, vous remontez un poisson en quelques secondes. Sur la terre ferme, la ligne revient vide !
- **⚔/🔱 Deux armes en main (`M`)** : alternez entre l'**épée** (coups rapides, portée courte) et le **harpon** (longue portée, coups plus lents, redoutable sur les poissons). L'arme équipée est visible dans le HUD et dans la main du chevalier.
- **🗡️ Correction importante** : les ennemis qui se collent au chevalier (comme la sorcière Morgane qui poursuit) sont désormais correctement touchés par les coups d'épée, même au contact.

## 🌊 La Mer de l'Est, la pêche et la faim (v5.12)

- **Nouvelle carte 150 × 114** : au-delà du désert de l'est, une **plage de sable**
  puis l'immense **Mer de l'Est** (passage ouvert dans la côte à mi-hauteur).
- **Le Pêcheur Éloi** et sa **barque** vous accueillent sur la plage : parlez-lui (E)
  pour recevoir le **HARPOON** (portée allongée, +4 dégâts sur les poissons) et la
  **CANNE À PÊCHE** (restez au bord de l'eau : elle pêche toute seule !).
- **12 poissons** nagent dans la mer et s'approchent curieux quand vous êtes sur la plage.
- **Le Poisson-Lune** 🌕 boss des mers : une lune vivante qui **roule** comme un tonneau
  et vous charge ! Vainquez-le pour 3 diamants et 3 poissons.
- **Barre de faim** (sous la barre d'XP) : elle baisse avec le temps ; à 0 vous perdez
  des PV ! Appuyez sur **F** pour manger :
  🍖 **viande** (loups, +25) · 🍒 **fruits** (brigands, +15) · 🍎 **pommes magiques**
  (gnomes, +30) · 🐟 **poisson** (+35, pêche ou poissons vaincus).
- **💎 Diamants** : chaque **roi ou boss** vaincu rapporte **3 diamants**.
  **Troc** avec les paysans du marché du château (à côté de la princesse) :
  1 diamant = 2 potions + 2 fruits + 1 viande.
- **Tutoriel** : chaque nouvelle partie commence dans une **clairière séparée** avec des
  panneaux explicatifs (déplacement, attaque, action, faim) et un **portail bleu** vers le village.

## 🔓 Code triche (salle secrète aux torches)

Un **cheat code** est caché dans le château :

1. Derrière la **princesse Aurore** (dans la salle du haut du château) se trouve une
dalle sombre : **le bloc manquant**. Marchez dessus.
2. Vous êtes téléporté dans une **salle secrète éclairée par des torches**, avec des
**nombres dorés écrits au sol** : 2, 3, 4, 5, 6, 7, 8, 9, 10 et 11.
3. **Restez 5 secondes** immobile sur un chiffre (une barre dorée se remplit au-dessus
de vous) : vous **sautez directement au niveau indiqué**, quêtes comprises !
Exemple : restez sur le **5** → vous commencez le niveau 5 (La Licorne Perdue).
4. Le **portail violet** en bas de la salle vous ramène dans le château à tout moment.

⚠️ Si vous quittez le chiffre avant la fin des 5 secondes, le compteur se remet à zéro.

## ▶️ Comment jouer

1. Ouvrez le fichier `index.html` dans votre navigateur (double-clic suffit).
2. Ou jouez en ligne avec **GitHub Pages** : `https://abel13306-code.github.io/Florr.scam/aventure-medievale/`
   (si le jeu semble ancien, videz le cache avec `Ctrl+Maj+R`).

## 🛠️ Technique

- HTML5 Canvas, JavaScript vanilla (aucune dépendance, aucun build)
- Carte de 150 × 114 cases (le passage secret sort des anciennes frontières au sud, la mer s'étend à l'est !) :
  village, forêt, lac avec pont (trésor sur la rive est !),
  grotte de la sorcière, **grand château agrandi avec ses étals de paysans**, château du dragon gardé par 2 dragons, territoires sauvages,
  la **forêt profonde du sud** avec sa clairière du Boss Ogre,
  les **grandes terres** de l'est et du sud (gnomes et villageois perdus),
  le **désert de l'est** étendu et le **désert lointain** (slimes, araignées, Reine Araignée),
  le **grand sud** boisé (ogres, loups, villageois perdu),
  la **Lande Maudite** brumeuse étendue (12 fantômes de chevaliers),
  le **passage secret** et la **cour cachée du château** (11ᵉ quête),
  la **salle du cheat code** (torches et chiffres 2-11, cachée derrière la princesse),
  et **4 salles au trésor secrètes** accessibles par les portails des maisons
- Systèmes : dialogues, quêtes (récompenses renforcées : +5 attaque / +2 défense), combat, XP/niveaux, coffres, potions (5 au début de chaque niveau),
  éclairage progressif (torche), faim & nourriture, pêche, diamants & troc, effets sonores (Web Audio) — version 5.12
- Génération déterministe de la carte (graine fixe) : le royaume est identique à chaque partie
