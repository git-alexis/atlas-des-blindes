# Atlas des Blindés

## Présentation

Atlas des Blindés est une application web documentaire consacrée à l'histoire, aux caractéristiques techniques et au patrimoine des véhicules blindés.

Le projet vise à centraliser des informations historiques et techniques, à faciliter la découverte des véhicules et à valoriser les lieux de conservation et d'exposition du patrimoine militaire.

Ce projet est réalisé dans le cadre d'un projet de fin de spécialisation en développement web, associé au titre RNCP de niveau 6 Concepteur développeur d'applications.

**Auteur :** Alexis BILLEMONT

## Fonctionnalités prévues

- Catalogue de véhicules blindés.
- Recherche et filtrage des véhicules.
- Fiches historiques et techniques détaillées.
- Comparaison des caractéristiques techniques.
- Visualisation interactive de modèles 3D.
- Cartographie des lieux patrimoniaux.
- Création de comptes utilisateurs.
- Gestion des véhicules et lieux favoris.
- Administration et modération des contenus.
- Gestion des sources historiques et des crédits.

## Stack technique

| Technologie | Utilisation |
|---|---|
| PHP 8.4 | Développement serveur |
| Drupal 11 | CMS et framework applicatif |
| Symfony 7.4 | Composants applicatifs intégrés à Drupal |
| Twig | Moteur de templates |
| MySQL 8.4 | Base de données relationnelle |
| JavaScript | Interactions côté client |
| HTML5 / CSS3 | Interface utilisateur |
| Composer | Gestion des dépendances PHP |
| Drush | Administration Drupal en ligne de commande |
| Docker | Conteneurisation |
| DDEV | Environnement de développement local |
| Nginx | Serveur HTTP |
| Git | Gestion de versions |
| YAML | Gestion de la configuration Drupal |

## Prérequis

- Git
- Docker
- DDEV
- mkcert pour les certificats HTTPS locaux

PHP, MySQL, Composer et Drush sont utilisés depuis l'environnement DDEV.

## Installation locale

La procédure de reconstruction complète depuis un dépôt vierge reste à valider.

Depuis la racine du projet :

```bash
ddev start
ddev composer install
```

Pour une nouvelle installation uniquement, Drupal pourra être installé à partir de la configuration versionnée :

```bash
ddev drush site:install --existing-config
```

Attention : cette commande ne doit pas être exécutée sur une installation existante contenant des données à conserver.

Accès à l'application :

```bash
ddev launch
```

URL locale :

https://atlas-des-blindes.ddev.site

## Structure du projet

```text
atlas-des-blindes/
├── .ddev/
├── config/
│   └── sync/
├── recipes/
├── vendor/
├── web/
│   ├── core/
│   ├── modules/
│   ├── themes/
│   └── sites/
├── .gitignore
├── composer.json
├── composer.lock
└── README.md
```

Les futurs développements spécifiques seront placés dans `web/modules/custom/` et `web/themes/custom/`.

## Gestion de la configuration Drupal

La configuration active de Drupal est stockée dans MySQL.

Les fichiers de configuration exportés sont versionnés dans `config/sync/`, en dehors du document root.

Exporter la configuration :

```bash
ddev drush cex
```

Consulter les différences :

```bash
ddev drush config:status
```

Importer la configuration :

```bash
ddev drush cim
```

Reconstruire les caches :

```bash
ddev drush cr
```

Les exports YAML ne constituent pas une sauvegarde des contenus, des comptes utilisateurs ou des fichiers téléversés.

## Modules communautaires

- Admin Toolbar
- Admin Toolbar Search
- Admin Toolbar Extra Tools
- Token
- Pathauto

Les modules supplémentaires seront sélectionnés selon les besoins fonctionnels et techniques du projet.

## Sécurité et gestion des dépendances

Les dépendances PHP sont déclarées dans `composer.json` et verrouillées dans `composer.lock`.

Vérifier les vulnérabilités connues :

```bash
ddev composer audit
```

Valider la configuration Composer :

```bash
ddev composer validate
```

Vérifier les prérequis techniques :

```bash
ddev composer check-platform-reqs
```

Les paramètres spécifiques aux environnements et les secrets ne doivent pas être versionnés.

Le fichier `settings.php` contient la configuration commune. Les fichiers `settings.ddev.php` et `settings.local.php` sont exclus du versionnement.

## Commandes utiles

| Commande | Description |
|---|---|
| `ddev start` | Démarrer l'environnement |
| `ddev stop` | Arrêter l'environnement |
| `ddev describe` | Consulter les services |
| `ddev launch` | Ouvrir le site |
| `ddev drush status` | Vérifier l'état de Drupal |
| `ddev drush uli` | Générer un lien de connexion à usage unique |
| `ddev drush cr` | Reconstruire les caches |
| `ddev mailpit` | Consulter les e-mails locaux |
| `ddev snapshot` | Créer un instantané de la base locale |

## Statut du projet

Projet en cours de conception et de développement.
