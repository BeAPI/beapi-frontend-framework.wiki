Il est possible de simplement ajouter du style sur la page de connexion du tableau de bord de WordPress via le fichier `/src/scss/login.scss`. À la compilation, le fichier CSS généré sera `/dist/login.css`.

```php
/**
 * @param Service_Container $container
 */
public function boot( Service_Container $container ): void {
	/**
	 * Add hooks for the scripts and styles to hook on
	 */
	add_filter( 'wp_login_page_theme_css', [ $this, 'login_stylesheet_uri' ] );
}

/**
 * Change login CSS URL
 * @return string
 */
public function login_stylesheet_uri(): string {
	return $this->is_minified() ? 'dist/' . $this->get_min_file( 'login' ) : 'dist/login.css';
}
```


***

Accéder à [07 - Ajouter des polices](https://github.com/BeAPI/beapi-frontend-framework/wiki/07-%E2%80%90-Ajouter-des-polices) ➡️ 