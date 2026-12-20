# Fiche décors

**État (26/11/2026) : chapitre 1 fait. Décors et éléments intégrés au jeu ; prompts à jour dans Decors_objets_chapitre1_prompts_ChatGPT.docx.**

3 décors pour le chapitre 1, au format 640 × 288 pixels dans le jeu (ChatGPT les fera plus grands, je les réduis). Chaque décor se dessine **vide** de tout ce qui peut disparaître ou bouger ; ces éléments se font à part, sur fond magenta.

## Fichiers à enregistrer

| Fichier | Contenu |
| --- | --- |
| `salon.png` | Grand salon, sans personnages ni objets mobiles |
| `salon-elements.png` | Éléments séparés du salon |
| `bureau.png` | Bureau secret, éclairé, sans personnages ni objets mobiles |
| `bureau-elements.png` | Éléments séparés du bureau |
| `grille.png` | La grille du manoir, la nuit |

## Comment s'en servir

1. Une conversation ChatGPT pour tous les décors, pour garder le même style.
2. Pour le salon et le bureau, joins la capture du prototype (`reference_salon.png` ou `reference_bureau.png`, rangées dans ce dossier) : les objets cliquables doivent rester à la même place.
3. Enregistre les images dans ce dossier, sous le nom indiqué.

## Prompts

### 1. Salon (joindre reference_salon.png)

```text
Redessine ce décor de jeu d'aventure en pixel art détaillé, style jeu d'aventure point and click du début des années 90 (façon Monkey Island 2), environ 16 à 24 couleurs, contours sombres, éclairage chaud venant de la gauche, format paysage 20:9, plus détaillé que l'image jointe.
Garde exactement la même composition : chaque meuble et chaque objet reste à la même place et à la même taille que sur l'image jointe.
Ambiance : grand salon victorien d'un manoir, après-midi d'orage, pluie à la fenêtre, lumière chaude de la cheminée.
Éléments : fenêtre à rideaux rouges, cheminée en pierre avec seulement des braises, portrait d'un explorateur aux cheveux gris tenant une clé de remontage au-dessus de la cheminée, petite photo encadrée sur la cheminée, porte en bois fermée, horloge comtoise sans balancier visible, table à thé avec théière, fauteuil rouge, téléphone à cadran sur un guéridon, grande bibliothèque à droite, tapis rouge, table basse vide, panier de chat vide.
N'inclus aucun personnage, pas de chat, pas de journal sur la table, pas de tisonnier, pas de flammes.
```

### 2. Éléments séparés du salon

```text
Dans le même style que ce salon, dessine séparément, sur fond magenta uni #FF00FF, chaque élément bien espacé :
4 images de flammes de cheminée pour une animation qui boucle ; le balancier doré de l'horloge ; un tisonnier en fer debout ; un journal plié posé à plat ; une manivelle en laiton posée au sol ; la bibliothèque pivotée qui révèle un passage sombre ; la porte ouverte avec une avalanche de factures qui tombe ; la fenêtre illuminée par un éclair.
```

### 3. Bureau secret (joindre reference_bureau.png)

```text
Redessine ce décor de jeu d'aventure en pixel art détaillé, style jeu d'aventure point and click du début des années 90 (façon Monkey Island 2), environ 16 à 24 couleurs, contours sombres, éclairage chaud venant de la gauche, format paysage 20:9, plus détaillé que l'image jointe.
Garde exactement la même composition : chaque meuble et chaque objet reste à la même place et à la même taille que sur l'image jointe.
Ambiance : pièce ronde en pierre sans fenêtre, bureau secret d'un explorateur, éclairée par une lampe à huile.
Éléments : plafond peint en carte du ciel avec une seule étoile dorée, passage éclairé à gauche, mappemonde sur pied, phonographe à pavillon doré, bureau en chêne, lampe à huile éteinte, vitrine de reliques avec étiquettes, coffre-fort peint en trompe-l'œil sur le mur.
N'inclus aucun personnage, pas de tapis au sol, pas de boîte sur le bureau.
```

### 4. Éléments séparés du bureau

```text
Dans le même style que ce bureau, dessine séparément, sur fond magenta uni #FF00FF, chaque élément bien espacé :
un tapis persan bleu à plat vu en perspective ; le même tapis replié sur le côté ; une ancre gravée dans le parquet ; la mappemonde tournée qui montre un soleil peint ; une boîte cubique en laiton à 3 molettes, fermée puis ouverte ; 2 images de petite flamme de lampe à huile.
```

### 5. La grille du manoir, la nuit

```text
Dessine un décor de jeu d'aventure en pixel art détaillé, style jeu d'aventure point and click du début des années 90 (façon Monkey Island 2), environ 16 à 24 couleurs, contours sombres, éclairage chaud venant de la gauche, format paysage 20:9 : un manoir victorien en silhouette sous la lune, la nuit, sous la pluie. Une seule fenêtre est allumée en jaune. Au premier plan à droite, une grande grille en fer forgé. Aucun personnage.
```

## Chapitres suivants

| Chapitre | Décors |
| --- | --- |
| 2 | Port exotique, île maudite (camp ennemi) |
| 3 | Entrée du temple dans la jungle, salle à pièges et miroirs, salle de la découverte |
| 4 | Salle de l'horloge ancienne, lieu de rencontre avec Johnny, décor de la poursuite |
| 5 | Port de contrebandiers, navire fantôme échoué dans la tempête, chambre au trésor |

Je préparerai leurs prompts quand on attaquera ces chapitres.
