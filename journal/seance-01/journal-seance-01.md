# Journal de la séance 1 : HTML, CSS et Bootstrap

| | |
|---|---|
| **Numéro ETU** | ETU003203|
| **Nom et prénom** | RATOVOARINIRINA Laingotiana Finoana |
| **Date** | 22/12/2026|
| **Durée réelle** | |
| **Dépôt public** |https://github.com/laingotiana/m1-pret-materiel |
| **Chemin de ce journal** | `journal/seance-01/journal-seance-01.md` |
| **Dernier commit** | |

---

## 1. Avant de commencer (3 min)

Auto-évaluation de départ : cochez le niveau perçu, de 1 (jamais fait) à 4 (je pourrais l'enseigner).

| Compétence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Structure d'une page HTML | ☐ | ☐ | ☐ | ☒ |
| Formulaire HTML | ☐ | ☒ | ☐ | ☐ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | ☒ | ☐ |
| Grille Bootstrap | ☐ | ☒ | ☐ | ☐ |
| Tests responsive | ☐ | ☐ | ☒ | ☐ |

---

## 2. Journal des étapes

Une ligne par étape, remplie pendant le travail.

| Heure | Partie | Actions réalisées | Difficulté rencontrée | Solution trouvée |
|---|---|---|---|---|
|21:00| 1 |création et structuration de la page de consultation des équipements | | |
|21:34| 2 | réalisation du formulaire de demande de prêt| | |
|21:44| 3 | integration des composants Bootstrap| | |
| 22:36| 4 |verification sur les differentes tailles d'ecran | | |
| | 5 | | | |
| | 6 | | | |

### Questions posées par le TP

**Partie 1 : à quoi sert `meta viewport` ? Pourquoi séparer `thead` et `tbody` ?**

> Réponse :`meta viewport` permet de définir comment une page web doit être affichée sur les appareils mobiles. Elle aide le navigateur à adapter la largeur de la page à celle de l'écran utilisé.
>Il faut séparer `thead` et `tbody` pour avoir une structure logique des balises.

**Partie 2 : quelle différence entre `id` et `name` ? Laquelle servira à PHP ?**

> Réponse :`id` sert à identifier un élément dans la page et `name` sert à envoyer les données du formulaire.
> C'est l'attribut `name` que PHP utilise pour récupérer les données.

**Partie 4 : à quelle largeur la navigation se replie-t-elle ? Quelle classe commande ce seuil ?**

> Réponse :La navigation se replie en dessous de 992 px.
> C'est la classe navbar-expand-lg qui contrôle ce comportement

---

## 3. Journal IA

Un bloc par échange. Si aucune IA n'est utilisée, écrivez « aucun usage » et passez à la section suivante.

### Échange n° 1

- **Partie / niveau** :partie 1, niveau 1
- **Essai seul avant le prompt** (durée, résultat) :10 min. J'ai essayé de structurer mon tableau dans liste.html, mais je n'étais pas sûr de bien organiser les en-têtes et les données.
- **Prompt envoyé** :Quelle est la différence entre les balises thead et tbody dans un tableau HTML ?
- **Réponse retenue** (résumé) : thead contient les titres des colonnes et tbody contient les lignes de données du tableau.
- **Réponse rejetée ou modifiée**, avec la raison : Aucune. La réponse était claire et correspondait à mon besoin.
- **Vérification effectuée** (documentation, test dans le navigateur, validateur) :J'ai vérifié dans mon fichier liste.html en séparant les en-têtes du tableau et les informations des équipements.
- **Apprentissage** (une phrase, avec vos mots) :J'ai compris comment mieux organiser un tableau HTML.

### Échange n° 2

- **Partie / niveau** :partie 3, niveau 2
- **Essai seul avant le prompt** :15 min. J'ai essayé de centrer mon contenu avec Bootstrap, mais le résultat n'était pas comme prévu.
- **Prompt envoyé** :Comment utiliser les classes Bootstrap pour centrer un contenu et ajouter des marges verticales ?
- **Réponse retenue** :Utiliser container pour organiser le contenu, mx-auto pour le centrer et my-4 pour ajouter des marges verticales.
- **Réponse rejetée ou modifiée** :Aucune. J'ai conservé les classes proposées.
- **Vérification effectuée** :J'ai ajouté ces classes dans mon fichier HTML et vérifié le résultat directement dans le navigateur.
- **Apprentissage** :J'ai appris à utiliser les classes utilitaires Bootstrap pour améliorer la disposition de ma page.

*(Dupliquez le bloc autant de fois que nécessaire.)*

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

> 

**2. Pourquoi associer `label` et champ avec `for` et `id` ?**

> 

**3. Effet de `col-md-6` à 500 px, puis à 900 px**

> 

**4. Différence entre `container` et `container-fluid`**

> 

**5. Priorité entre `style.css` et Bootstrap pour une même propriété**

> 

**6. Intérêt et coût d'un framework CSS**

> 

---

## 7. Bilan

- **Une notion maintenant claire** :
- **Une notion encore floue** :
- **Une ligne de code que je ne saurais pas expliquer** (fichier, ligne) :
- **Part du travail assistée par l'IA** (estimation en %) :
- **Question à poser en début de séance 2** :

### Niveau perçu après la séance

| Compétence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Structure d'une page HTML | ☐ | ☐ | ☐ | ☐ |
| Formulaire HTML | ☐ | ☐ | ☐ | ☐ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | ☐ | ☐ |
| Grille Bootstrap | ☐ | ☐ | ☐ | ☐ |
| Tests responsive | ☐ | ☐ | ☐ | ☐ |

---

## 8. Liste de contrôle avant rendu

- [ ] Pages validées sans erreur
- [ ] Numéro ETU renseigné en tête de journal
- [ ] Journal placé dans `journal/seance-01/` du dépôt public
- [ ] Captures à 360, 768 et 1280 px dans `journal/seance-01/captures/`
- [ ] Sources placées dans `seance-01/`, commits poussés
- [ ] Tag `seance-01` créé et poussé
