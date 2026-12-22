# Journal de la séance 1 : HTML, CSS et Bootstrap

| | |
|---|---|
| **Numéro ETU** | ETU003133 |
| **Nom et prénom** | RAHANTAMALALA Elyance |
| **Date** | 22/12/2026 |
| **Durée réelle** | |
| **Dépôt public** | https://github.com/Elyance/pret-materiel.git |
| **Chemin de ce journal** | `journal/seance-01/journal-seance-01.md` |
| **Dernier commit** | |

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

### Questions posées par le TP

**Partie 1 : à quoi sert `meta viewport` ? Pourquoi séparer `thead` et `tbody` ?**

> Réponse : sans viewport la taille de la page affichée dans le navigateur sera celle affichée dans la version mobile aussi. Séparer le thead et le tbody permettra de personnaliser le style de head seperement des contenus

**Partie 2 : quelle différence entre `id` et `name` ? Laquelle servira à PHP ?**

> Réponse : id s'occupe de la connection entre les champs et les styles coté HTML et CSS. Or name sera celle utilisé pour stocker la valeur entrée par l'utilisateur. name sera utilisé par PHP

**Partie 4 : à quelle largeur la navigation se replie-t-elle ? Quelle classe commande ce seuil ?**

> Réponse :

---

## 3. Journal IA

Un bloc par échange. Si aucune IA n'est utilisée, écrivez « aucun usage » et passez à la section suivante.

### Échange n° 1

- **Partie / niveau** : partie 3/ niveau 2
- **Essai seul avant le prompt** (durée, résultat) : 30 minutes, toujours pas trouvé le style approprié
- **Prompt envoyé** :  je veux centrer le contenus de page en utilisant bootstrap avec des marges verticale coherent
- **Réponse retenue** (résumé) : 
- **Réponse rejetée ou modifiée**, avec la raison :
- **Vérification effectuée**  : j'qi fait un test dans le navigateur
- **Apprentissage** (une phrase, avec vos mots) : pour la marge on stylise le div principal ie <main> et pour centrer on centre 1 par un les elements: titre et le div du formulaire

### Échange n° 2

- **Partie / niveau** : partie 3/ niveau 2
- **Essai seul avant le prompt** : 10 minutes
- **Prompt envoyé** : et pour le formulaire est ce que c'est le meme
- **Réponse retenue** : oui; meme style que sur les div de la liste pour centrer le elements
- **Réponse rejetée ou modifiée** :
- **Vérification effectuée** : Teste dans le navigateur
- **Apprentissage** : 


---

## 4. Erreurs et corrections

| Symptôme ou message | Cause trouvée | Correction | Comment l'éviter |
|---|---|---|---|
| | | | |

---

## 5. Défi de niveau 3 (si réalisé)

- **Défi choisi** (A, B, C ou D) :
- **Démarche suivie** :
- **Résultat** (captures dans `journal/seance-01/captures/`) :
- **Limites constatées** :

Pour le défi C (Tailwind), complétez la comparaison :

| Critère | Bootstrap | Tailwind |
|---|---|---|
| Nombre de classes sur la page liste | | |
| Lisibilité du HTML | | |
| Rapidité pour obtenir un premier résultat | | |
| Liberté de personnalisation | | |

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

> 

**6. Intérêt et coût d'un framework CSS**

> un framework CSS comme booststrap nous permet de gagner du temps; avoir un affichage soigne. Mais ce sont des CSS basique et peut ne pas etre à notre gout personnel

---

## 7. Bilan

- **Une notion maintenant claire** : notion de viewport, la creation d'un navbar.
- **Une notion encore floue** : la notion de charset, les classes mb-3: je ne comprends pas son utilisation, la notion de responsivite depend-elle des conditions ou il y a des classes qui s'en occupent?
- **Une ligne de code que je ne saurais pas expliquer** (fichier, ligne) : formulaire.html, 38
- **Part du travail assistée par l'IA** (estimation en %) : 10%
- **Question à poser en début de séance 2** : comment on va eviter toutes les repetitions dans le code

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
