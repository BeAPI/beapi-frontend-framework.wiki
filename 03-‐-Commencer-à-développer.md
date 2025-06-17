## Avant de commencer

Assurez-vous d'avoir la dernière version stable de [Node JS](https://nodejs.org/en) d'installé sur votre machine ainsi que le gestionnaire de paquets [Yarn](https://yarnpkg.com/).

Dans votre terminal, placez-vous dans le dossier du thème BFF et installez les dépendances.
```bash
yarn
```

## Les commandes du `package.json`

Plusieurs commandes sont à votre disposition pour développer dans le thème.

| Commande | Description | |
|----------|-------------|-------------|
| `yarn start` | Observe les modifications de fichier dans le dossier `src` et compile un build en environnement de développement. | |
| `yarn build` | Compile un build en environnement de production. | |
| `yarn lint:css` | Vérifie si les fichiers SCSS du dossier `src` sont correctement formatés à partir de règles définies dans le fichier `.stylelintrc`. | |
| `yarn lint:js` | Vérifie si les fichiers JavaScript du dossier `src` sont correctement formatés à partir de règles définies dans le fichier `.eslintrc`. | |
| `yarn lint` | Vérifie si les fichiers JavaScript et SCSS du dossier `src` sont correctement formatés. | |
| `yarn bundle-report` | Génère un rapport de bundle afin de visualiser la taille des fichiers de sortie Webpack avec une arborescence interactive zoomable. | ![webpack bundle analyzer zoomable treemap](https://cloud.githubusercontent.com/assets/302213/20628702/93f72404-b338-11e6-92d4-9a365550a701.gif) |


***


Accéder à [04 - Structure du thème](https://github.com/BeAPI/beapi-frontend-framework/wiki/04-%E2%80%90-Structure-du-th%C3%A8me) ➡️ 