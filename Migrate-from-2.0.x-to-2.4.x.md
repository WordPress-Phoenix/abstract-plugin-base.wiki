Migration ain't bad!

1) Make sure your main plugin file has something looking like this -- shouldn't need manual `require`'s or other safety checks anymore.
```
require_once 'vendor/autoload.php';
require_once 'app/class-plugin.php';
WordPress Phoenix\Example\Plugin::run( __FILE__ );
```

2) Update the `run()` method in extension class with `__FILE__` constant as param.

3) Update any references to old namespace
```WPAZ_Plugin_Base\V_2_0\Abstract_Plugin``` to ```WPAZ_Plugin_Base\V_2_4\Abstract_Plugin```