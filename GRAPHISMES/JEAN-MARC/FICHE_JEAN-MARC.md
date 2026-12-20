# Fiche personnage — Jean-Marc

**État (26/11/2026) : portrait fait et intégré au jeu. Chapitre 5 : fiche de référence faite (chapitre5/), planches 2 à 7 à faire.**

Le père de Julie, un immortel qui traverse les âges. On le voit en portrait au chapitre 1, puis en personne au chapitre 5.

## Le personnage

| | |
| --- | --- |
| Rôle | Explorateur malicieux, adore les énigmes |
| Âge | Indéfinissable : un homme mûr qui ne vieillit pas |
| Taille | Taille standard (environ 88 pixels dans le jeu) |
| Tenue | Chapitre 1 (portrait) : manteau d'explorateur bleu marine, chemise blanche, cravate rouge. Chapitre 5 : les mêmes vêtements en lambeaux |
| Coiffure | Cheveux gris, regard malicieux (ou ceux de ton ami) |
| Attitude | Malicieux, théâtral |

## Animations à produire

| Fichier à enregistrer | Contenu | Images |
| --- | --- | --- |
| `portrait.png` | Le tableau du salon : buste dans un cadre doré, tenant une clé de remontage | 1 |
| `reference.png` | Fiche de référence en tenue du chapitre 5 : profil, face, dos | 3 |
| `marche.png` | Marche de profil (chapitre 5) | 6 |
| `immobile-parler.png` | Immobile (1) et parole (2) | 3 |

Portrait du salon : fait (`portrait.png`). Prompts du chapitre 5 (7 planches, en haillons) : `JeanMarc_prompts_ChatGPT.docx` dans ce dossier, à ranger dans `chapitre5/`.

## Comment s'en servir

1. Ouvre **une seule conversation ChatGPT pour ce personnage** et garde-la jusqu'au bout : c'est ce qui lui permet de rester identique d'une image à l'autre.
2. Colle le prompt 1 en joignant la photo de référence. Si le résultat ne te plaît pas, demande une correction avant de passer à la suite.
3. Colle ensuite les autres prompts un par un, dans l'ordre.
4. Enregistre chaque image dans **ce dossier**, sous le nom indiqué. Je m'occupe du découpage, du détourage et de la mise à la bonne taille.
5. Si une planche se déforme, redemande les images une par une (« dessine seulement l'image 3 de la marche »).

## Prompts

### 1. Portrait du salon (photo jointe)

```text
Peins un portrait en buste en pixel art détaillé, style jeu d'aventure point and click du début des années 90 (façon Monkey Island 2), environ 16 à 24 couleurs, contours sombres, éclairage chaud venant de la gauche, comme un tableau à l'huile accroché dans un manoir.
Le personnage s'inspire de la personne sur la photo jointe : garde la forme de son visage et ses signes distinctifs.
C'est un explorateur aux cheveux gris et au regard malicieux, en manteau bleu marine, chemise blanche et cravate rouge. Il tient fièrement une grosse clé de remontage dorée.
Le tableau est dans un cadre doré ouvragé, avec une petite plaque dorée en bas. Format carré. Pas de mur autour du cadre.
```

### 2. Fiche de référence, chapitre 5 (photo jointe)

```text
Crée une fiche de référence de personnage en pixel art détaillé, style jeu d'aventure point and click du début des années 90 (façon Monkey Island 2), environ 16 à 24 couleurs, contours sombres, éclairage chaud venant de la gauche.

Personnage : Jean-Marc, explorateur immortel, homme mûr qui ne vieillit pas, taille moyenne.
Le personnage s'inspire de la personne sur la photo jointe : garde la forme de son visage, sa coiffure et ses signes distinctifs, sauf indication contraire ci-dessous.
Tenue : manteau d'explorateur bleu marine en lambeaux, chemise blanche déchirée, cravate rouge effilochée, bottes usées ; cheveux gris un peu en bataille après des années sur une île.
Attitude : malicieux, théâtral, très à l'aise malgré les haillons.

Montre-le en pied 3 fois côte à côte : de profil tourné vers la droite, de face, de dos. Même taille et mêmes couleurs sur les 3 vues.
Fond magenta uni #FF00FF, sans ombre au sol ni décor.
```

### 3. Marche (6 images)

```text
En gardant exactement ce personnage (mêmes couleurs, mêmes proportions, même tenue), dessine un cycle de marche de 6 images, de profil tourné vers la droite.
Les 6 images sont alignées sur une seule ligne, espacées régulièrement, pieds tous sur la même ligne horizontale, même taille de personnage partout.
Le cycle doit boucler : la dernière image enchaîne naturellement sur la première. Les bras se balancent en opposition des jambes. Démarche joyeuse et légèrement théâtrale.
Fond magenta uni #FF00FF, sans ombre au sol ni décor.
```

### 4. Immobile et parler (3 images)

```text
En gardant exactement ce personnage, de profil tourné vers la droite, dessine sur une seule ligne, espacées régulièrement :
- 1 image immobile, mains sur les hanches ;
- 2 images en train de parler : bouche fermée, puis bouche ouverte avec un grand geste théâtral du bras.
Même taille de personnage sur toutes les images, pieds sur la même ligne. Fond magenta uni #FF00FF, sans ombre au sol ni décor.
```
