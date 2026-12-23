# Préparation de la séance 2 : installation de PHP

| | |
|---|---|
| **Numéro ETU** | ETU003203 |
| **Système** (Windows, macOS, Linux et version) | Linux Ubuntu 24.04.3 LTS |
| **Méthode d'installation** | Gestionnaire de paquets de la distribution |
| **Durée de l'installation** | 10 min |

## Résultats des tests

**Test 1, `php -v` :**

PHP 8.3.6 (cli) (built: Oct 19 2026 15:16:58) (NTS)
Copyright (c) The PHP Group
Zend Engine v4.3.6


**Test 2, extensions :**

finoana@finoana-Latitude-5520:~$ php -m | grep -i -E "pdo_sqlite|sqlite3|mbstring"
mbstring
pdo_sqlite
sqlite3


**Test 3, `php test.php` :**

PHP 8.5.4 fonctionne
SQLite OK : Finoana


**Test 4, serveur intégré** (fonctionne : oui ou non) : Oui

## Difficultés rencontrées

| Message d'erreur exact | Cause trouvée | Solution appliquée |
|---|---|---|
| | | |

## Usage de l'IA (si utilisée)

Prompt envoyé, réponse retenue, vérification effectuée :
