# Préparation de la séance 2 : installation de PHP

| | |
|---|---|
| **Numéro ETU** | ETU003133 |
| **Système** (Windows, macOS, Linux et version) | Windows |
| **Méthode d'installation** | Via depot officiel de php |
| **Durée de l'installation** | 1 heure |

## Résultats des tests

**Test 1, `php -v` :**

PHP 8.6.1 (cli) (built: Dec 15 2026 21:34:17) (NTS Visual C++ 2026 x64)
Copyright © The PHP Group and Contributors
Built by The PHP Group
Zend Engine v4.6.1, Copyright © Zend by Perforce
    with Zend OPcache v8.6.1, Copyright ©, by Zend by Perforce

**Test 2, extensions :**

mbstring
pdo_sqlite
sqlite3

**Test 3, `php test.php` :**

PHP 8.6.1 fonctionne
SQLite OK : Aina

**Test 4, serveur intégré** (fonctionne : oui ou non) : oui

## Difficultés rencontrées

| Message d'erreur exact | Cause trouvée | Solution appliquée |
|---|---|---|
| Couldn't install Visual C++ redistributable | j'ai installe ARM x64 ce qui ne correspondait pas a mon PC | installe dist x64 |

## Usage de l'IA (si utilisée)

Prompt envoyé, réponse retenue, vérification effectuée :
J'ai envoyer la capture d'ecran de l'erreur, elle ne correspondait pas à la distribution de mon PC. Et j'ai verifié avec php -v après.
