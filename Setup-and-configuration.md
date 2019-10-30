Bind the Rootstrap Devices Manager within a Hybrid\Tools\ServiceProvider class. 

Example Provider:

```
<?php
use Hybrid\Tools\ServiceProvider;
use Rootstrap\Rootstrap;
use Rootstrap\Devices\Devices as RootstrapDevices;
use Rootstrap\Devices\Manager as RootstrapDevicesManager;

/**
 * Rootstrap service provider.
 *
 * @since  1.0.0
 * @access public
 */
class RootstrapProvider extends ServiceProvider {

    /**
     * Register classes and bind to the container
     *
     * @since  1.0.0
     * @access public
     * @return void
     */
    public function register() {

        /**
         * Rootstrap Core
         */
        $this->app->singleton( 'rootstrap', Rootstrap::class );

        /**
         * Devices Manager
         */
        $this->app->singleton( 'rootstrap/devices',
            new RootstrapDevicesManager(
                // devices instance
                new RootstrapDevices()
            )
        );        
    }

    /**
     * Boot Modules
     *
     * @since  1.0.0
     * @access public
     * @return void
     */
    public function boot() {
        $this->app->resolve('rootstrap')->boot();
        $this->app->resolve('rootstrap/devices')->boot();
    }
}

```
The devices module will now run. No further actions are necessary. 

## Configuration Options

Rootstrap Devices can have configuration data passed in upon instantiation. If not passed in, the class will use default values, which can be seen in the following example. 

```
/**
 * Devices Manager with explicit devices defined
 */
$this->app->singleton( 'rootstrap/devices',
    new RootstrapDevicesManager(
        // devices instance
        new RootstrapDevices([
            'mobile' => [
                'min' => '',
                'max' => '767px',
                'icon' => '"\\f470"',
                'preview_width' => '375px',
                'preview_height' => '677px'
            ],
            'tablet' => [
                'min' => '768px',
                'max' => '1024px',
                'icon' => '"\\f471"',
                'preview_width' => '768px',
                'preview_height' => '100%'
            ],
            'desktop' => [
                'min' => '1025px',
                'max' => '',
                'icon' => '"\\f472"',
                'preview_width' => '100%',
                'preview_height' => '100%'
            ]
        ])
    )
); 
```

### Device Attributes

The RootstrapDevices class accepts a multidimensional array that defines the devices to use in the Customizer interface. Each device has the following attributes:

**min**: The minimum screen width for the device. This would be empty only for a "mobile" device. 

**max**: The maximum screen width for the device. This would generally only be empty for a "desktop" device. 

**icon**: The icon to use in the Customizer interface. The icons use the "Dashicons" font by default, and this value will be added as the CSS "content" attribute for the device button element. 

**preview_width**: The max width of the Customize Preview area when the device is selected.

**preview_height**: The max height of the Customize Preview area when the device is selected.

### Device Collection

The configured Collection of devices can be accessed with the Rootstrap\Devices\Manager::collection() method. This can be then used in the creation of a Rootstrap\Screens Collection.

Within a Provider, the Collection can be accessed like this:
`$this->app->resolve('rootstrap/devices')->collection()`
