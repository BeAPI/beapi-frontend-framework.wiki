## File

Create a new file named like your service (exemple : `template.php`) in `inc/services` folder.
```
<?php

namespace Beapi\Theme\Purch_Uas\Services;

use Beapi\Theme\Purch_Uas\Service;
use Beapi\Theme\Purch_Uas\Service_Container;


class Template implements Service {

	/**
	 * @param Service_Container $container
	 */
	public function register( Service_Container $container ) {
	}

	/**
	 * @param Service_Container $container
	 */
	public function boot( Service_Container $container ) {

	}

	public function hello() {
		echo 'hello';
	}

	/**
	 * @return string
	 */
	public function get_service_name() {
		return 'template';
	}

}
```

## Register the service 
Open and edit the `inc/framwork.php` file 
```
/**
 * @var $services
 */
protected static $services = [
	// Services
	\Beapi\Theme\Purch_Uas\Services\Theme::class,
	\Beapi\Theme\Purch_Uas\Services\Assets::class,
	\Beapi\Theme\Purch_Uas\Services\Assets_CSS_Async::class,
	\Beapi\Theme\Purch_Uas\Services\Assets_JS_Async::class,
	\Beapi\Theme\Purch_Uas\Services\SVG::class,
	\Beapi\Theme\Purch_Uas\Services\Favicons::class,
	\Beapi\Theme\Purch_Uas\Services\Acf::class,
	\Beapi\Theme\Purch_Uas\Services\Sidebar::class,
	\Beapi\Theme\Purch_Uas\Services\Menu::class,

	// Services as Tools
	\Beapi\Theme\Purch_Uas\Tools\Body_Class::class,
	\Beapi\Theme\Purch_Uas\Tools\Template_Parts::class,

	// Custom services
	\Beapi\Theme\Purch_Uas\Services\Template::class,
];
```
## Usage 
```
<?php
$template = \Beapi\Theme\Purch_Uas\Framework::get_container()->get_service( 'template' );
$template->hello();
?>
```
