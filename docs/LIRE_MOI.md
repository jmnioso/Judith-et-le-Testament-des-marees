# Judith et le Testament des Marées

Jeu d'aventure point and click façon LucasArts (Monkey Island 2). Héroïne : Judith.
Projet : LARA JM ADVENTURE. Dernière mise à jour : 19 décembre 2026.

## Pour jouer

Ouvre **lara_testament.html** dans un navigateur (double-clic). Le jeu tient dans ce seul fichier : images et sons sont intégrés, aucune connexion n'est nécessaire.

- **Menu principal**
  - **Jouer** : nouvelle partie (prologue).
  - **Reprendre** : repart de la dernière sauvegarde (grisé s'il n'y en a pas).
  - **Spectateur ▸** : le jeu se joue tout seul (tout le jeu, un acte, l'épilogue ou le générique).
  - **Rejouer un acte terminé** : les actes se débloquent quand on les termine en jouant (mémorisé dans le navigateur).
- **En jeu** : choisis un verbe, puis touche un objet ou un personnage. Le bouton ≡ en bas à droite (ou Échap) ouvre le menu Pause, d'où l'on revient au menu principal. La partie est sauvegardée automatiquement.
- **En mode spectateur** : le bouton ✕ en bas à droite ramène au menu.

## Le jeu en bref

| Partie | Lieux | Contenu principal |
| --- | --- | --- |
| Prologue | Chambre de Judith | La lettre du notaire, l'homme en noir sous la pluie |
| Acte 1 | Salon, bureau secret, garage | Les deux testaments, Thierry et son contrat, la moto de Jean-Marc, Paul et le pari |
| Acte 2 | Route, cul-de-sac, belvédère, port | Départ de la course par The Rider (moto fluo), mouette voleuse, longue-vue au thé, silhouette de JC, panne et réparation à deux, Philippe et le chef de chantier |
| Acte 3 | Cabine de L'Alouette, chambre noire, quai | L'histoire de Philippe, le second testament, le développement du tirage, les aveux de JC, Paul face à Thierry |
| Acte 4 | Pont de nuit en mer, salle des cartes, quai au crépuscule | Navigation aux repères, la niche (3 solutions), les épaules de Paul, le journal, le canot de Thierry, « Un rendez-vous », le baiser au lever du soleil |
| Épilogue | Étang du manoir, de nuit | Jean-Marc en fantôme, la conversation près du feu, la médaille sur la pierre, Thierry qui passe en courant, THE END |
| Générique | Scène de théâtre | Les personnages se présentent un par un sous la poursuite (dont Arthur et Violette, Odette de Bournazel), toast final |
| Ajouts | Amsterdam, opéra, bout du port | Flash-back d'Amsterdam (Arthur et Violette), souvenir d'Odette à l'opéra depuis le belvédère, baiser au bout du port avec la voiture bleue |

Le scénario complet, à jour, est dans **09_Testament_des_Marees_scenario_v2.txt**.

## Contenu du dossier

| Élément | Contenu |
| --- | --- |
| lara_testament.html | **Le jeu complet** (à ouvrir pour jouer) |
| Judith_et_le_Testament_des_Marees.zip | Le projet complet à partager : le jeu à la racine, puis SCENARIO/, DOCUMENTATION/ (ce fichier, les décisions, les prompts des musiques) et GRAPHISMES/ |
| Testament_des_Marees_decisions.md | Les décisions prises sur l'histoire et les personnages |
| 09_Testament_des_Marees_scenario_v2.txt | Scénario de référence |
| LIRE_MOI.md | Ce fichier |
| GRAPHISMES/ | Planches et décors d'origine : un dossier par personnage, plus DECORS et OBJETS |
| SONS/ | Prompts des musiques (les bruitages sont fabriqués par le code) |
| ARCHIVES/ancien_projet_LARA/ | Ancienne histoire en 5 chapitres (« LARA DREAM ADVENTURE »), anciens prototypes, sauvegarde du 26/11 |
| ARCHIVES/prototypes_testament/ | Premier scénario du Testament (v1) et prototype de l'acte 1 |

## Graphismes

Méthode : les planches sont générées sur fond magenta (#FF00FF) d'après des prompts en anglais, puis découpées, détourées, mises à l'échelle et intégrées dans le jeu.

| Dossier | Contenu récent |
| --- | --- |
| DECORS/testament/ | Chambre, garage v2, belvédère v2, cul-de-sac, cabine (coffre fermé et ouvert), chambre noire, tirage complet, pont de nuit, quai au crépuscule, journal, étang de nuit avec feu, calque de brume, vue de la longue-vue, baiser au lever du soleil |
| JUDITH/ | Judith : marche, face, dos, réparation à deux, longue-vue, assise, sur les épaules de Paul |
| BAISER/ | Planches et prompts de la scène du baiser |
| PAUL/ | Paul : marche, lanterne, réactions, moto |
| JOKE/nouveau_look/ | The Rider sur sa moto fluo |
| THIERRY/ | Thierry (planches d'origine) et Thierry dans son canot |
| JEAN-MARC/ | Portrait, Jean-Marc assis, Jean-Marc qui marche |
| CHEF-CHANTIER/ | Fiche et marche du chef |
| OBJETS/testament/ | Objets du prologue, mouette, médaille (petite et gros plan) |
| PHILIPPE/ | Philippe : marche, rhum, barre, regard au loin, nœud |
| ARTHUR/, VIOLETTE/ | Frère et sœur de Judith : bagarre, marche, générique |
| ODETTE/ | Odette de Bournazel : fiche, chant, générique |
| AMSTERDAM/ | Décor du quai d'Amsterdam |
| MOTOS/ | Kassandra (garée, bâchée), moto de Paul |
| DECORS/ (ajouts) | Chambre avec l'affiche d'Odette, bout du port, opéra, voiture bleue |

Les anciens dossiers (JULIE, JOHNNY, PEREZ, LEE-HAREN, CHEF, RIDER) sont dans ARCHIVES/graphismes_anciens.

## Pistes possibles

- Planche d'icônes 2 (prompt déjà fourni).
- The Rider à moto : la planche lui donne un visage jeune ; à regénérer avec sa référence si besoin.
- Taille du jeu : 14,1 Mo pour une limite de 16,8 Mo (version en ligne). Avant d'ajouter des images, recompresser les anciens décors.
