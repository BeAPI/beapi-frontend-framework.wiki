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
<?php
if ( have_posts() ) :
	while ( have_posts() ) :
		the_post();
		get_template_part( 'components/loops/card-post' );
	endwhile;
endif;
?>
```

### Le sous-dossier `components/parts`

Ce sous-dossier contient les rendus HTML qui ne rentrent pas dans les deux premières catégories. Vous êtes libre d'organiser comme vous souhaitez ce dossier. Par défaut, il y a un dossier `common` contenant un fichier `breadcrumb.php`; ce dossier a pour principe de contenir les template part qui sont communs à plusieurs modèles de pages.

## Le dossier `config`

Sans rentrer dans les détails, ce dossier contient les fichiers de configuration pour le bon fonctionnement du module bundler Webpack.

## Le dossier `inc`

Ce dossier contient des outils, des helpers et des services dans le but de simplifier le développement.

> [!NOTE]  
> Pour plus d'information sur l'utilisation des services, helpers ou outils, veuillez vous rendre aux sections
> - XX - Les helpers (WIP)
> - XX - Les services (WIP)
> - XX - Les outils (WIP)

## Le dossier `languages`

Ce dossier contient les fichiers de traductions de votre thème si vous souhaitez avoir plusieurs langues dans votre thème.
> [!NOTE]  
> Pour plus d'information sur la gestion des traductions, veuillez vous rendre à la section XX - Gestion des traductions (WIP)

## Le dossier `patterns`
Ce dossier contient les fichiers PHP des compositions qui apparaissent dans l'éditeur Gutenberg.
![Pattern library in the WordPress site editor, which shows a 4-column grid of all available patterns.](https://i0.wp.com/developer.wordpress.org/files/2024/04/pattern-libary.jpg)

> [!NOTE]  
> Pour plus d'information sur la création d'une composition, veuillez vous rendre à la section XX - Création d'une composition (WIP)

## Le dossier `src`

Ce dossier contient toutes les resources du thème (images, typographies, feuilles de styles, scripts) qui servent le rendu graphique du projet.

### Le sous-dossier `src/img/icons/`

Ce sous-dossier contient d'autres sous-dossier contenant eux même des icônes SVG. À la compilation, ces icônes seront concaténés en un seul fichier SVG appelé "Sprite SVG" et qui pourront être utilisé avec le helper `<?php the_icon(); ?>`. Par défaut, nous avons un dossier `social` et `sprite` et à la compilation sera généré un fichier `social.svg` et `sprite.svg` dans le dossier `dist/icons/`

> [!NOTE]  
> Pour plus d'information sur la gestion et l'utilisation des sprites SVG, veuillez vous rendre à la section XX - Afficher des icônes (WIP)

### Le sous-dossier `src/img/static/`

Ce sous-dossier est dédié aux images statiques du thème, c'est-à-dire aux ressources graphiques qui ne sont pas modifiables par les utilisateurs via l'interface d'administration WordPress. Ces images font partie intégrante du design du thème et restent constantes, comme les éléments de design ou les images de fond.

***

Accéder à [05 - Gérer les styles](https://github.com/BeAPI/beapi-frontend-framework/wiki/05-%E2%80%90-G%C3%A9rer-les-styles) ➡️ 