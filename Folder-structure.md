# /!\DRAFT
# Folders
The folders structure is defined by the means of the content in it.

# Basic structure
The basic structure for the theme is like this :
```bash
├── assets
│   ├── acf
│   │   ├── json
│   │   └── php
│   ├── facetwp
│   └── searchwp
└── components
    ├── acf
    ├── blocks
    ├── loops
    ├── parts
    └── templates
└── views
```

## Assets
The assets folder contains all the static code for the configuration of the plugins like 
* ACF
* SearchWP
* FacetWP

The goal of theses folders is to handle the `.json` and `.php` files needed for the configuration.

### Naming
The files naming is for `ACF`
* JSON : `{group-slug}.json`
* PHP `{group_slug}.php`

The files naming for SearchWP
* JSON : `config.json`

The files naming for facetWP
* JSON : `config.json`

## Components
Into the components directory we add all the theme files we need, theses files are bits of code included into our theme with `get_template_part` function.

### acf
The `acf`folder contains everything that can be chunked into an acf component, like flexibles and blocks.

### blocks
The `blocks` folder contains generic parts of our code that we use accross our classic templates.
Like 
* `pagenavi.php` containing the code for displaying pagenavi with function check.
* `breadcrumb.php` containing the code for the breadcrumb and function check.
* `related-news.php` display the last news accross all the templates

