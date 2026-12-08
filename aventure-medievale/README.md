# ⚔️ La Légende du Chevalier

Un jeu vidéo d'**aventure et d'exploration** dans un univers **médiéval**, entièrement en **français**.
Jouez à **Sire Gauvain**, un chevalier envoyé par le roi Aldric pour sauver le royaume !

Le jeu est 100 % HTML5 / JavaScript : **aucune installation**, il suffit d'ouvrir `index.html` dans un navigateur.

---

## 🏰 L'histoire

Morgane **la sorcière** a jeté un sort sur le château et son **dragon** a enlevé la **princesse Aurore**.
Le roi Aldric fait appel à vous, brave chevalier. Explorez le royaume, montez en niveau,
trouvez des trésors et délivrez la princesse !

## 🗺️ Les quêtes

| Quête | Description |
|---|---|
| ⚔️ **Quête principale** | Tuer la **sorcière Morgane** dans sa grotte à l'ouest et reprendre la **Clé du Château** |
| 🐉 **Quête principale** | Entrer dans le château au nord, terrasser le **dragon** et **sauver la princesse Aurore** |
| ✨ **Objet magique** | Trouver l'**Épée Enchantée** cachée dans la grotte de la sorcière (+5 attaque) |
| ✦ **Quête secondaire** | Retrouver **l'Amulette magique** de Pierre le paysan, perdue dans la forêt de l'est |
| 🧪 **Trésors** | Coffres de **potions de soin** dispersés dans le royaume |

## 🎮 Commandes

| Touche | Action |
|---|---|
| `ZQSD` / `WASD` / `Flèches` | Se déplacer |
| `ESPACE` | Attaquer à l'épée |
| `E` | Parler aux PNJ / ouvrir les coffres |
| `P` | Boire une potion de soin |

📱 Sur mobile : boutons tactiles affichés automatiquement.

## 🧙 Enemies

- 🟢 **Slimes** — faibles mais nombreux, parfaits pour gagner de l'expérience
- 🗡️ **Bandits** — ils patrouillent dans la forêt de l'est
- 🔮 **Morgane la sorcière** — elle lance des boules de feu depuis sa grotte
- 🐉 **Le Dragon** — triple boule de feu, 95 points de vie... bonne chance !

## 📈 Progression

Chaque monstre vaincu rapporte de l'**expérience**. En montant de **niveau**, vous gagnez
des points de vie et de l'attaque. L'**amulette** rendue à Pierre donne des bonus,
l'**épée enchantée** augmente fortement vos dégâts.

## ▶️ Comment jouer

1. Ouvrez le fichier `index.html` dans votre navigateur (double-clic suffit).
2. Ou mettez le jeu en ligne gratuitement avec **GitHub Pages** :
   - `Settings` → `Pages` → Source : `Deploy from a branch` → branche `main` / dossier `/ (root)` → `Save`.
   - Le jeu sera accessible à l'adresse `https://<votre-compte>.github.io/<nom-du-depot>/`.

## 🛠️ Technique

- HTML5 Canvas, JavaScript vanilla (aucune dépendance, aucun build)
- Carte de 60 × 44 cases : village, forêt, lac avec pont (trésor sur la rive est !), grotte de la sorcière, château du dragon, et nouveaux territoires sauvages à l'est et au sud
- Systèmes : dialogues, quêtes, combat, XP/niveaux, coffres, potions, effets sonores (Web Audio)
