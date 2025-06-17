## Le dossier `assets`

Le dossier `assets` va contenir des fichiers d'exports d'extensions tierces comme ACF _(Advanced Custom Fields)_, Gravity Forms WP Grid Builder afin de versioner, de sauvegarder des données qui serviront sur différents environnements de votre projet.

### Le sous-dossier `assets/conf-img`

Il existe aussi un sous-dossier `conf-img` qui sont utiles pour l'extension [Advanced Responsive Images](https://github.com/asadowski10/advanced-responsive-images) qui a pour but de cropper des images à la demande et de générer un markup HTML spécifique pour les images en front-office.

> [!NOTE]  
> Pour plus d'information sur la gestion des dimensions d'image et l'utilisation de l'extension, veuillez vous rendre à la section XX - Utiliser Advanced Responsive Images (WIP)

## Le dossier `components`

Ce dossier contient des parties de template _(template parts)_ catégorisés dans des sous-dossiers.

### Le sous-dossier `components/gutenberg`

Ce sous-dossier contiendra le rendu HTML des blocs dynamiques développés pour l'éditeur Gutenberg.
> [!NOTE]  
> Pour plus d'information sur la création d'un bloc dynamique Gutenberg avec ACF, veuillez accéder à [cette documentation](https://beapi.slack.com/archives/C02UL029WJC/p1750146097694899?thread_ts=1750145887.005879&cid=C02UL029WJC).

### Le sous-dossier `components/loops`

Ce sous-dossier contiendra le rendu HTML template parts qui se répètent à travers une boucle d'une requête WordPress _(WP Query)_.
```php

```