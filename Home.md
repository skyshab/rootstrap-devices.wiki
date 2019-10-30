Rootstrap is a collection of modules for use in a project using the Hybrid Core library. Rootstrap Devices is a module for managing the devices used in the customizer and customize preview.

## Installation

Rootstrap Devices can be installed via Composer. This is the preferred method, as it also handles class autoloading. If you install with git clone or manual download, you will need to provide your own autoloading class using the PSR-4 specification or compatible. 

Use the following command from your command line to install the package.

```
composer require skyshab/rootstrap-devices
```

## Using Rootstrap Devices in your project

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

Read more about using and configuring Rootstrap's core modules:

* [Module: Devices](https://github.com/skyshab/rootstrap/wiki/Module:-Devices)
* [Module: Screens](https://github.com/skyshab/rootstrap/wiki/Module:-Screens)
* [Module: Styles](https://github.com/skyshab/rootstrap/wiki/Module:-Styles)

## Additional extensions

There are also additional packages for Rootstrap to extend the core functionality even more. 

[Rootstrap Customize](https://github.com/skyshab/rootstrap-customize)

[Rootstrap Customize Defaults](https://github.com/skyshab/rootstrap-customize-defaults)