# Journal de la séance 1 : HTML, CSS et Bootstrap

| | |
|---|---|
| **Numéro ETU** | ETU003133 |
| **Nom et prénom** | RAHANTAMALALA Elyance |
| **Date** | 22/12/2026 |
| **Durée réelle** | 7 heures |
| **Dépôt public** | https://github.com/Elyance/pret-materiel.git |
| **Chemin de ce journal** | `journal/seance-01/journal-seance-01.md` |
| **Dernier commit** | 24/12/2026 à 4h50 |

---

## 1. Avant de commencer (3 min)

Auto-évaluation de départ : cochez le niveau perçu, de 1 (jamais fait) à 4 (je pourrais l'enseigner).

| Compétence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Structure d'une page HTML | ☐ | ☐ | ☒ | ☐ |
| Formulaire HTML | ☐ | ☐ | ☐ | ☒ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | ☒ | ☐ |
| Grille Bootstrap | ☐ | ☐ | ☒ | ☐ |
| Tests responsive | ☐ | ☒ | ☐ | ☐ |

---

## 2. Journal des étapes

Une ligne par étape, remplie pendant le travail.

| Heure | Partie | Actions réalisées | Difficulté rencontrée | Solution trouvée |
|---|---|---|---|---|
| 2:33 | 1 | La page HTML de la liste de pret: rempli 11 trous, recherche sur les parties non comprises, ajouts des 3 autres équipements, teste de site de vérification | Le site de validation est inaccessible | |
| 03:07 | 2 | Mise en place de la page HTML du formulaire d'enregistrement de pret, remplissage des 4 trous, ajout des autres equipements dans le select, test de focus passé; teste de validation passé | | |
| 03:16 | 3 | Style pour la navigation. Centrer le contenu dans un conteneur. Ligne raye, survol et statut en pastille pour les elements du tabeau. Largeur des champs du formulaire avec le style bootstrap, les deux dates cote a cote. Le bouton principal Enregistrer le pret. Centrer le pied de page | J-ai pas pu trouver la gestion d'alignement dans la documentation de bootstrap | Demande d'aide a l'IA |
| 08:15 | 4 | captures d'ecran de teste de reponsivite, ajout des captures d'ecran dans le dossier des captures d'ecran | je n'ai remarqué aucun debordement du tableau dans la version mobile|  |
| 08:30 | 5 | création du socle de la page detail avec ajout de style boootstrap; bonne redirection des boutons depuis la liste | je n'ai pas trouvé d'icone pour le retour à la liste|  |

### Questions posées par le TP

**Partie 1 : à quoi sert `meta viewport` ? Pourquoi séparer `thead` et `tbody` ?**

> Réponse : sans viewport la taille de la page affichée dans le navigateur sera celle affichée dans la version mobile aussi. Séparer le thead et le tbody permettra de personnaliser le style de head seperement des contenus

**Partie 2 : quelle différence entre `id` et `name` ? Laquelle servira à PHP ?**

> Réponse : id s'occupe de la connection entre les champs et les styles coté HTML et CSS. Or name sera celle utilisé pour stocker la valeur entrée par l'utilisateur. name sera utilisé par PHP

**Partie 4 : à quelle largeur la navigation se replie-t-elle ? Quelle classe commande ce seuil ?**

> Réponse : a 360 et 768 px elle se replit et apres teste elle se replit a partir de 991px. la classe navbar-expand-lg commande ce seuil.

---

## 3. Journal IA

### Échange n° 1

- **Partie / niveau** : partie 3/ niveau 2
- **Essai seul avant le prompt** (durée, résultat) : 30 minutes, toujours pas trouvé le style approprié
- **Prompt envoyé** :  je veux centrer le contenus de page en utilisant bootstrap avec des marges verticale coherent
- **Réponse retenue** (résumé) : 
- **Réponse rejetée ou modifiée**, avec la raison :
- **Vérification effectuée**  : j'ai fait un test dans le navigateur
- **Apprentissage** (une phrase, avec vos mots) : pour la marge on stylise le div principal ie <main> et pour centrer on centre 1 par un les elements: titre et le div du formulaire

### Échange n° 2

- **Partie / niveau** : partie 3/ niveau 2
- **Essai seul avant le prompt** : 10 minutes
- **Prompt envoyé** : et pour le formulaire est ce que c'est le meme
- **Réponse retenue** : oui; meme style que sur les div de la liste pour centrer le elements
- **Réponse rejetée ou modifiée** :
- **Vérification effectuée** : Teste dans le navigateur
- **Apprentissage** : 

### Échange n° 3

- **Partie / niveau** : partie 4/ niveau 2
- **Essai seul avant le prompt** : 10 minutes
- **Prompt envoyé** : col-12 col-md-8 col-lg-6 que fait cette classe?
- **Réponse retenue** : elle definit la taille du contenu  pour les differents taille d'écran
- **Réponse rejetée ou modifiée** :
- **Vérification effectuée** : Teste dans le navigateur
- **Apprentissage** : j'ai eu une notion sur le breakpoints et lq correspondance avec les classes sm; md; lg; xl; xxl

### Échange n° 4

- **Partie / niveau** : partie 4/ niveau 2
- **Essai seul avant le prompt** : 10 minutes
- **Prompt envoyé** : comment je fais pour changer la taille d'un bouton de bootstrap
- **Réponse retenue** : btn-sm, btn-lg pour la taille en générale. pour la largeur (ex: w-25 pour 25% du parent); d-grid pour occuper toute la largeur
- **Réponse rejetée ou modifiée** :
- **Vérification effectuée** : Teste dans le navigateur
- **Apprentissage** : les classes dans bootstrqp sont assez co,prehensive ex: w pour width; mt: margin-top; p-3 padding tout autour avec 3 px; px et py dépendqnt de la dimension:

### Échange n° 5

- **Partie / niveau** : partie 4/ niveau 2
- **Essai seul avant le prompt** : 10 minutes
- **Prompt envoyé** : comment je fais pour changer la couleur d'un bouton de bootstrap
- **Réponse retenue** : il y a les couleurs par défaut et si la couleur que vous voulez n'y est pas il faut créer une classe perso avec CSS; et on utilise outline pour juste colorer la bordure du bouton 
- **Réponse rejetée ou modifiée** :
- **Vérification effectuée** : Teste dans le navigateur
- **Apprentissage** : revue de la définition d'une classe dans CSS
---

## 4. Erreurs et corrections

| Symptôme ou message | Cause trouvée | Correction | Comment l'éviter |
|---|---|---|---|
| | | | |

---

## 5. Défi de niveau 3 (si réalisé)

- **Défi choisi** (A, B, C ou D) : A
- **Démarche suivie** : on verifie le theme actuel de la page et on change au clic du bouton. Pour se souvenir du theme apres rechargement on le stock dans localStorage. on modifie le texte du bouton en fonction du theme actuel
- **Résultat** (captures dans `journal/seance-01/captures/`) : quand on clique sur le bouton le theme de la page changeet le texte dans le bouton aussi est modifie
- **Limites constatées** : il y a des couleurs non lisible au switch vers le theme sombre

| Critère | Theme sombre | Theme claire |
|---|---|---|
| Lisibilité du HTML | pas tres bon | tres lisble |

---

## 6. Auto-évaluation finale (sans IA, de mémoire)

**1. Quatre balises sémantiques de structure et leur rôle**

> header: en tete de la page; main: contenu principal de la page; footer: pour le pied de page; h2: pour les titres de niveau 2

**2. Pourquoi associer `label` et champ avec `for` et `id` ?**

> c'est un repère pour les styles

**3. Effet de `col-md-6` à 500 px, puis à 900 px**

> à 500px elle occupe la moitié de la page et à 900px elle occupe toujours la moitié

**4. Différence entre `container` et `container-fluid`**

> container: la disposition de son contenu reste le meme malgré le changement d'écran; container-fluid: la disposition de son contenu peut changer

**5. Priorité entre `style.css` et Bootstrap pour une même propriété**

> style.css le remporte car elle est déclarer après bootstrap; si j'échange leur place bootstrap le remportera

**6. Intérêt et coût d'un framework CSS**

> un framework CSS comme booststrap nous permet de gagner du temps; avoir un affichage soigne. Mais ce sont des CSS basique et peut ne pas etre à notre gout personnel

---

## 7. Bilan

- **Une notion maintenant claire** : notion de viewport, notion des grid de bootstrap, condition de collapse avec utilisation de id.
- **Une notion encore floue** : la notion de charset
- **Une ligne de code que je ne saurais pas expliquer** (fichier, ligne) : formulaire.html, 38
- **Part du travail assistée par l'IA** (estimation en %) : 10%
- **Question à poser en début de séance 2** : comment on va éviter toutes les répétitions dans le code

### Niveau perçu après la séance

| Compétence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Structure d'une page HTML | ☐ | ☐ | ☐ | ☒ |
| Formulaire HTML | ☐ | ☐ | ☐ | ☒ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | ☒ | ☐ |
| Grille Bootstrap | ☐ | ☐ | ☐ | ☒ |
| Tests responsive | ☐ | ☐ | ☒ | ☐ |

---

## 8. Liste de contrôle avant rendu

- [ x ] Pages validées sans erreur
- [ x ] Numéro ETU renseigné en tête de journal
- [ x ] Journal placé dans `journal/seance-01/` du dépôt public
- [ x ] Captures à 360, 768 et 1280 px dans `journal/seance-01/captures/`
- [ x ] Sources placées dans `seance-01/`, commits poussés
- [ x ] Tag `seance-01` créé et poussé
