### Remove styling:
```
add_filter( 'ddwlib_plir/filter/installer_styles', '__return_true' );
```

### Make strings translateable:
```
add_filter( 'ddwlib_plir/filter/strings/plugin_installer', 'plir_custom_strings_plugin_installer' );
/**
 * Optionally, make strings translateable for included library "DDWlib Plugin
 *   Installer Recommendations".
 *   Strings:
 *    - "Newest" --> tab in plugin installer toolbar
 *    - "Version:" --> label in plugin installer plugin card
 *
 * @param  array $strings Holds all filterable strings of the library.
 * @return array Array of tweaked translateable strings.
 */
function plir_custom_strings_plugin_installer( $strings ) {

	$strings[ 'newest' ] = _x(
		'Newest',
		'Plugin installer: Tab name in installer toolbar',
		'my-custom-textdomain'
	);

	$strings[ 'version' ] = _x(
		'Version:',
		'Plugin card: plugin version',
		'my-custom-textdomain'
	);

	return $strings;

}  // end function
```