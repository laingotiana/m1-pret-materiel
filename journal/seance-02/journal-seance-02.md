# Journal de la séance 2 : PHP à l'ancienne et SQLite

| | |
|---|---|
| **Numéro ETU** | ETU003203|
| **Nom et prénom** | RATOVOARINIRINA Laingotiana Finoana |
| **Date** | 23/12/2026|
| **Durée réelle** | |
| **Dépôt public** | https://github.com/laingotiana/m1-pret-materiel|
| **Chemin de ce journal** | `journal/seance-02/journal-seance-02.md` |
| **Dernier commit** | |
| **Système et version de PHP** | |

---

## 1. Avant de commencer (3 min)

Auto-évaluation de départ : cochez le niveau perçu, de 1 (jamais fait) à 4 (je pourrais l'enseigner).

| Compétence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Écrire du SQL (CREATE, INSERT, SELECT) | ☐ | ☐ | ☒ | ☐ |
| Connexion et requêtes avec PDO | ☐ | ☒ | ☐ | ☐ |
| Requêtes préparées | ☐ | ☒ | ☐ | ☐ |
| Traitement d'un formulaire POST | ☐ | ☐ | ☒ | ☐ |
| Échappement et failles XSS | ☒ | ☐ | ☐ | ☐ |

---

## 2. Journal des étapes

| Heure | Partie | Actions réalisées | Difficulté rencontrée | Solution trouvée |
|---|---|---|---|---|
| 21:00| 1 | Compléter les trous dans les fichiers schema.sql, inc/db.php et init.php.
Exécution de php init.php pour créer la base de données SQLite et vérifier que les 4 équipements sont bien enregistrés.
Vérification que le fichier pret.sqlite n'est pas suivi par Git.
Relancer le script une deuxième fois pour vérifier son comportement.|Difficulté à comprendre certaines instructions PDO et le fonctionnement de la création de la base de données. |Relecture des exemples du TP et vérification du rôle des différentes méthodes PDO |
|21:25 | 2 | Modification du fichier liste.php pour récupérer les équipements depuis la base de données.
Remplacement des données statiques par les données récupérées avec une requête SQL.
Ajout de l'affichage de l'état des équipements avec une pastille de couleur.| Difficulté à comprendre comment parcourir les résultats de la requête et afficher chaque équipement dans le tableau HTML.|Utilisation de foreach pour parcourir les équipements et ajout de conditions pour afficher une pastille selon l'état de chaque équipement. |
| 21:45| 3 | Création du fichier formulaire.php et préparation du formulaire de prêt.
Ajout des champs pour le nom de l'emprunteur, l'adresse e-mail, les dates et les remarques.
Récupération des équipements disponibles depuis la base de données pour remplir la liste déroulante.|Difficulté à organiser le traitement du formulaire et à comprendre la différence entre les données envoyées avec GET et POST. |Relecture des explications du TP et utilisation de $_GET pour récupérer les paramètres de l'URL et de $_POST pour traiter les données du formulaire. |
| 22:00| 3 |Mise en place de la présélection de l'équipement à partir du paramètre equipement dans l'URL.
Ajout de la vérification pour conserver l'équipement sélectionné dans la liste déroulante. |Difficulté à faire correspondre l'identifiant reçu dans l'URL avec celui des équipements disponibles. | Comparaison de l'identifiant reçu avec celui de chaque équipement lors du parcours de la liste.|
|22:30 | 3 | Mise en place des validations du formulaire : vérification du nom, de l'adresse e-mail, des dates et de la disponibilité de l'équipement.
Préparation de l'affichage des messages d'erreur en cas de saisie incorrecte.| Difficulté à regrouper toutes les erreurs de validation et à conserver les valeurs déjà saisies après l'envoi du formulaire.| Utilisation d'un tableau pour stocker les erreurs et récupération des anciennes valeurs avec $_POST afin de les réafficher dans le formulaire.|
| 22:45| 3 | Mise en place de la redirection vers liste.php après l'enregistrement réussi du prêt.
Préparation des tests du formulaire pour vérifier les différents cas de saisie.| Difficulté à comprendre pourquoi il faut rediriger après l'envoi du formulaire et comment éviter un nouvel envoi des mêmes données lors de l'actualisation.| Utilisation de header('Location: liste.php') après la validation et l'enregistrement du prêt.|
|23:10 | 4 | Envoi de l'ID de l'équipement pour voir les détails de l'équipement| | |
|23:20 | 4 | Ajout de la requête pour prendre l'historique des prêts d'un équipement et affichage de ce dernier  | | |
|23:45 | 4      | Affichage d'erreur 404 si l'id n'existe pas<br>Ajout d'une condition où le bouton "Emprunter" s'affiche que lorsque l'équipement est disponible<br>Requête préparée et affichage échappée  
| 14:45 | 5    | Création de `header.php` et `footer.php` pour mettre la navigation et le footer<br>Include de ces derniers dans les fichiers pour les utiliser<br>Garder les pages actives 
|15:00 | 6    | Ajout d'une fonctionnalité de recherche dans la liste des équipements.\<br>Modification de la requête SQL et comparaison entre une recherche par concaténation et une recherche utilisant une requête préparée.
| 16: 00 | 7 | Mise à jour de la requête SQL pour la recherche.<br>Ajout d'un menu déroulant permettant de filtrer les équipements selon leur état.<br>Vérification du fonctionnement de la recherche avec les différents critères.<br>Finalisation du journal de séance et ajout des captures d'écran. |
 

### Questions posées par le TP

**Partie 1 : quelle différence de comportement entre `php init.php` lancé une première fois et une seconde fois ? Quel rôle joue `PDO::ERRMODE_EXCEPTION` ? Pourquoi le fichier `.sqlite` n'est-il pas versionné ?**

> Réponse :À la première exécution, le script crée la base de données et insère les équipements et les prêts de départ. À la deuxième exécution, les tables sont supprimées puis recréées grâce à DROP TABLE IF EXISTS, donc les données sont réinitialisées.
>PDO::ERRMODE_EXCEPTION permet de déclencher une exception lorsqu'une erreur se produit pendant une opération PDO.
>Le fichier .sqlite n'est pas versionné parce qu'il est ajouté dans le .gitignore. Cela évite d'envoyer le fichier de base de données sur Git, contrairement aux fichiers SQL qui permettent de la recréer.

**Partie 2 : quelle différence entre `<?= ... ?>` et `<?php echo ... ?>` ? Pourquoi `(int)` devant `$eq['id']` ?**

> Réponse :Il n'y a pas de différence de résultat entre les deux écritures. <?= ... ?> est une forme raccourcie de <?php echo ... ?>, utilisée pour afficher directement une valeur.
> On utilise (int) devant $eq['id'] pour convertir la valeur en entier avant de l'afficher dans le lien.

**Partie 3 : que se passe-t-il à l'actualisation (F5) après un enregistrement ? Le résultat serait-il le même sans redirection ?**

> Réponse :Après un enregistrement réussi, la redirection vers liste.php permet d'afficher la liste sans renvoyer le formulaire. Si on actualise la page avec F5, la page est simplement rechargée.
> Sans redirection, le navigateur pourrait proposer de renvoyer les données du formulaire POST. Cela pourrait provoquer un deuxième enregistrement du même prêt.

**Partie 5 : combien de lignes étaient identiques entre vos pages avant la factorisation ? Quelle différence entre `include` et `require` ? Qu'y a-t-il de fragile dans le partage de variables entre fichiers ?**

> Réponse :
>En-tête : 7 lignes
> Navigation : 24 lignes
> Pied de page : 5 lignes
> La différence entre `include` et `require` c'est que require est vraiment un besoin de la page, si le fichier dans `require` a des erreurs alors toute la page ne fonctionnera pas. Mais si `include` plante, ca n'affecte pas totalement la page. (ca ne bloque pas la page)
> Si le projet grandit, il devient difficile de savoir d'ou proviennent les variables, et ou vont les variables, leurs utilites dans le code etc... donc ce sera difficile de debugger à un certain moment

**Partie 6 : une requête préparée suffit-elle à elle seule à protéger l'application ? L'échappement HTML et la requête préparée sont-ils interchangeables ?**

> Réponse :

---

## 3. Tests du formulaire (partie 3)

| Test                                                                             | Résultat observé                                                                                                                                                                                                                                        | Conforme au cahier des charges ? |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| Formulaire vide                                                                  | Le navigateur me dit de compléter le champ du Nom de l'emprunteur (plus exactement : Veuillez compléter ce champ)                                                                                                                                       | Oui                              |
| E-mail invalide                                                                  | Le navigateur me dit : "Veuillez saisir une adresse e-mail valide"                                                                                                                                                                                      | Oui                              |
| Retour antérieur à la sortie                                                     | L'exception que j'ai écrit est levée : "La date de retour ne peut pas être antérieure à la date de sortie."                                                                                                                                             | Oui                              |
| Prêt valide : prêt enregistré, état de l'équipement modifié                      | Cela marche très bien, sans aucune erreur                                                                                                                                                                                                               | Oui                              |
| Actualisation (F5) après enregistrement                                          | Il n'y a aucun changement, le résultat reste le même                                                                                                                                                                                                    | Oui                              |
| Équipement déjà prêté, valeur du champ modifiée dans les outils de développement | Je ne vois que les équipements disponible alors je ne peux pas choisir un équipement déjà prêté, mais lorsque je change la valeur du champ dans les outils de développement, mon exception est levée : "L'équipement sélectionné n'est pas disponible." | Oui                              |

---

## 4. Expériences de sécurité (partie 6)

### Expérience A : injection SQL

- **Requête avec concaténation :**  
 '$sql = "SELECT * FROM equipements WHERE designation LIKE '%" . $q . "%' ORDER BY reference";' 

- **Recherche normale :**  
  En saisissant « Cam », la liste affiche l'équipement correspondant, c'est-à-dire la caméra.

- **Recherche avec `' OR '1'='1` :**  
  La requête SQL est modifiée par la saisie de cette valeur. Cela peut entraîner l'affichage de tous les équipements au lieu de filtrer uniquement les résultats correspondants.

- **Correction appliquée :**  
  Remplacement de la concaténation par une requête préparée afin de sécuriser la recherche.
  ```php
  $sql = "SELECT * FROM equipements WHERE designation LIKE :q ORDER BY reference";

  $stmt = $pdo->prepare($sql);
  $stmt->execute(['q' => '%' . $q . '%']);
  ```

- **Résultat après correction :**  
  Après avoir effectué la même recherche avec `' OR '1'='1`, aucun équipement ne correspond à cette valeur. La liste reste donc vide et le message « Aucun équipement » s'affiche.

### Expérience B : faille XSS

- **Ligne de code sans échappement** :
- **Valeur enregistrée** :
- **Comportement observé dans la page** :
- **Explication** :
- **Correction appliquée et résultat** :

---

## 5. Journal IA

Un bloc par échange. Si aucune IA n'est utilisée, écrivez « aucun usage » et passez à la section suivante.

### Échange n° 1

- **Partie / niveau** :
- **Essai seul avant le prompt** (durée, résultat) :
- **Prompt envoyé** :
- **Réponse retenue** (résumé) :
- **Réponse rejetée ou modifiée**, avec la raison :
- **Vérification effectuée** (documentation PHP, test dans le navigateur, relecture du code) :
- **Apprentissage** (une phrase, avec vos mots) :

### Échange n° 2

- **Partie / niveau** :
- **Essai seul avant le prompt** :
- **Prompt envoyé** :
- **Réponse retenue** :
- **Réponse rejetée ou modifiée** :
- **Vérification effectuée** :
- **Apprentissage** :

*(Dupliquez le bloc autant de fois que nécessaire.)*

---

## 6. Erreurs et corrections

Message d'erreur PHP ou SQL copié exactement, avec le fichier et la ligne indiqués.

| Message d'erreur exact | Cause trouvée | Correction | Comment l'éviter |
|---|---|---|---|
| | | | |

---

## 7. Défi de niveau 3 (si réalisé)

- **Défi choisi** (A, B, C ou D) : B
- **Démarche suivie** : 
	- J'ai commencé par adapter la requête SQL afin de permettre une recherche selon la désignation et l'état de l'équipement.
		```sql
		SELECT * FROM equipements WHERE designation LIKE :q AND etat LIKE :etat ORDER BY reference
		```
	- J'ai ensuite modifié la méthode execute() pour transmettre les deux critères de recherche.
		```php
		$stmt->execute(['q'=> '%'. $q .'%', 'etat' => '%'. $etat .'%']);
		```
	- $stmt->execute(['q' => '%' . $q . '%', 'etat' => '%' . $etat . '%']);

  - J'ai ajouté un menu déroulant (select) contenant les différents états des équipements
	- Enfin, j'ai effectué des tests pour vérifier le bon fonctionnement de la recherche
- **Résultat** (captures dans `journal/seance-02/captures/`) :
La recherche fonctionne correctement en utilisant les critères de désignation et d'état. Les captures d'écran sont enregistrées dans journal/seance-02/captures/.
- **Limites constatées** :Les différents états des équipements sont encore définis directement dans le code. Ils ne sont pas récupérés automatiquement depuis la base de données.


---

## 8. Auto-évaluation finale (sans IA, de mémoire)

**1. Différence entre GET et POST, avec un usage de chacun dans l'application**

> GET permet de récupérer ou de transmettre des informations à travers l'URL. Par exemple, dans liste.php, le champ de recherche envoie sa valeur à la même page, qui peut ensuite la récupérer avec $_GET.
> POST permet d'envoyer des données de manière plus discrète, sans les afficher dans l'URL. Dans formulaire.php, il est utilisé pour transmettre les informations saisies par l'utilisateur afin d'enregistrer un nouveau prêt dans la base de données.

**2. Pourquoi une requête préparée plutôt qu'une concaténation ?**

> Une requête préparée permet de sécuriser les échanges avec la base de données et de limiter les risques d'injection SQL. Les valeurs saisies par l'utilisateur sont traitées comme des données et non comme des instructions SQL.

**3. Rôle de `htmlspecialchars`, et faille évitée**

> htmlspecialchars permet de convertir certains caractères spéciaux en entités HTML. Ainsi, une saisie comme <h1>Hello !</h1> est affichée comme du texte au lieu d'être interprétée comme une véritable balise HTML par le navigateur. Cela permet notamment d'éviter les attaques XSS.

**4. Pourquoi rediriger après un POST réussi ?**

> La redirection permet d'éviter que les données du formulaire soient envoyées une deuxième fois lorsque l'utilisateur actualise la page. Après l'enregistrement, l'utilisateur est redirigé vers une autre page, par exemple liste.php.

**5. Différence entre `include` et `require`**

> include permet d'intégrer un autre fichier dans une page. Si le fichier est introuvable, PHP affiche un avertissement, mais continue généralement l'exécution du programme.
>require fonctionne de manière similaire, mais si le fichier nécessaire est introuvable, PHP génère une erreur qui interrompt l'exécution du programme.

**6. Deux défauts de l'organisation actuelle du code (une page, un fichier)**

> Les requêtes SQL sont directement écrites dans les pages PHP. Cela peut rendre le code difficile à organiser et à maintenir, surtout lorsque le projet devient plus grand.
>Dans formulaire.php, le traitement et l'affichage du formulaire sont regroupés dans le même fichier. Cela peut rendre la page plus difficile à lire et à modifier.

---

## 9. Bilan

- **Une notion maintenant claire** : Les requêtes prépares 
- **Une notion encore floue** : Les syntaxes pour la connexion avec PDO.
- **Une ligne de code que je ne saurais pas expliquer** (fichier, ligne) : db.php, ligne 7
	db.php, ligne 9
- **Part du travail assistée par l'IA** (estimation en %) : 30%
- **Trois répétitions ou défauts repérés dans mon code actuel** (pour la séance 3) :
  1. Les requêtes SQL directement dans la page
  2. Les pages qui traitent eux-mêmes les traitements d'un formulaire. 
  3. La connexion PDO reste toujours ouvert.
- **Question à poser en début de séance 3** :

### Niveau perçu après la séance

| Compétence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Écrire du SQL (CREATE, INSERT, SELECT) | ☐ | ☐ | ☒ | ☐ |
| Connexion et requêtes avec PDO | ☐ | ☐ | ☒ | ☐ |
| Requêtes préparées | ☐ | ☒ | ☐ | ☐ |
| Traitement d'un formulaire POST | ☐ | ☐ | ☐ | ☒ |
| Échappement et failles XSS | ☐ | ☒ | ☐ | ☐ |

---

## 10. Liste de contrôle avant rendu

- [x] `php init.php` recrée la base sans erreur
- [x] Numéro ETU renseigné en tête de journal
- [x] Journal placé dans `journal/seance-02/` du dépôt public
- [x] Captures dans `journal/seance-02/captures/`
- [x] Sources placées dans `seance-02/`, fichier `.sqlite` non versionné, commits poussés
- [ ] Tag `seance-02` créé et poussé
