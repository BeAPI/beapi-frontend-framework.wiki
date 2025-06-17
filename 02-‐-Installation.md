## Pré-requis

Plusieurs pré-requis sont nécéssaire pour pouvoir utiliser BFF.
- Avoir [Composer](https://getcomposer.org/) installé sur sa machine.
- Avoir la dernière [version stable de Node JS](https://nodejs.org/en).
- Avoir [Advanced Custom Fields Pro](https://www.advancedcustomfields.com/pro/) d'installé sur votre projet WordPress.

## Installation via la commande CLI Composer

* Dans votre terminal, placez-vous à la racine de votre projet WordPress là où se trouve le fichier `wp-config.php`.
* Si il n'existe pas, créez un fichier `composer.json` et ajoutez le minimum pour un fichier JSON valide :
```json
{}
```
* Lancez la commande suivante : 
```bash
composer scaffold-theme mon-theme
```
_Remplacez "mon-theme" par le nom que vous souhaitez donner au dossier du thème._
* Une série de questions vous sera alors posé.
  * _**What is your theme's real name ? (for headers in style.css):**_ Indiquez le nom de votre thème qui apparaitra dans le tableau de bord WordPress dans la sélection des thèmes.
  * _**What is your theme's namespace ? (e.g: 'BEA\Theme\Framework'):**_ Indiquez le namespace de votre projet. Par convention, nous utilisons ce type de nomenclature : `Nom_client\Theme\Nom_du_theme`
    * _**You have enter Nom_client\Theme\Nom_du_theme. Is that Ok ?  (yes/no) [yes]:**_ Confirmez en saisissant "yes" ou le cas échéant "no" si vous souhaitez modifier la valeur.

Vous devriez avoir un message de confirmation. Votre thème est correctement installé.

```bash
The namespace have been added to the composer.json file !
                                                                                                                        
 [OK] Your theme is ready ! :) 
                                                                                                                  
 [OK] Run composer dump-autoload to make the autoloading work :)                                                        
                                                                                                                   
```

> [!TIP]
> Pour plus d'information sur l'utilisation de la commande CLI Composer, veuillez vous référer à la documentation Notion "Scaffold d’un thème ( avec le BFF )".


***


Accéder à  [03 - Commencer à développer](https://github.com/BeAPI/beapi-frontend-framework/wiki/03-%E2%80%90-Commencer-%C3%A0-d%C3%A9velopper) :arrow_right: