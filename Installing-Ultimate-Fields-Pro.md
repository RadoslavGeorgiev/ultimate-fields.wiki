# Installing Ultimate Fields Pro

## Overview

Thank you for purchasing Ultimate Fields Pro! Now it is time to install the plugin and experience the most powerful editing experience, available in WordPress!

After your purchase of Ultimate Fields Pro, you will receive an email that contains two things:

1. A `.zip` archive, containing the latest verstion of Ultimate Fields Pro
2. A license key

If you lose the email and need to re-download the plugin or to find your license key, please log in and go to [Orders & License Keys](http://ww2.ultimate-fields.com/profile/orders-and-licenses/).

## Installation as a standard plugin

#### Through the dashboard
Please use the steps, described at [https://codex.wordpress.org/Managing_Plugins#Manual_Plugin_Installation](https://codex.wordpress.org/Managing_Plugins#Manual_Plugin_Installation) to install it Ultimate Fields Pro through the dashboard.

#### Manual installation
If you have no access to your dashboard or cannot upload files, you can also extract the contents of your `.zip` file to your `wp-content/plugins` directory.

#### Activating your license
The license that you received in the email entitles your to automatic updates.

Go to the dashboard and then to Ultimate Fields > Settings. Enter your license key in the first field on the newly loaded page and click "Save". Now you will be able to update Ultimate Fields Pro like any other plugin.

## Installation through Composer

We are running a private Composer repository, which allows you to Ultimate Fields __Pro__ through it.

#### Step 1: `composer.json`

Open your composer file and add the new repository:

```json
{
	"repositories": [
		{
			"type":"composer",
			"url":"http://ww2.ultimate-fields.com/composer/<LICENSE KEY HERE>"
		}
	]
}
```

Of course, replace `<YOUR LICENSE KEY HERE>` with your license key. This allows Composer to query our repository for the latest version of the plugin and download/update it.

#### Step 2: Install

Execute the following command in your shell:

```bash
composer require ultimate-fields/ultimate-fields-pro
```

Below you can see how to use the package, which just got installed:

### As a plugin

Through the use of special Composer packages (like `johnpbloch/wordpress-core-installer`) you can install WordPress in a sub-directory and also change the path for plugins and themes.

> The [Using Composer with WordPress](https://roots.io/using-composer-with-wordpress/) article at Roots.io provides an awesome guide on how to approach this topic.

When you are following this approach, you will probably have a section in your `composer.json` file, which looks like this:

```json
{
    "extra": {
        "wordpress-install-dir": "wp",
        "installer-paths": {
            "wp-content/plugins/{$name}/": ["type:wordpress-plugin"],
            "wp-content/themes/{$name}/": ["type:wordpress-theme"]
        }
    }
}
```

In this case, Ultimate Fields Pro will be installed as a standard plugin and you simply need to activate it now.

### As a library/package

If you are only using Composer to load external packages to your theme or plugin, you will need to boot Ultimate Fields Pro before using it.

To do so, simply call the following:

```php
Ultimate_Fields\Pro\Composer::boot( $ui = true );
```

This line will include Ultimate Fields and let it work. If you wish to disable the user interface, change the `$ui` parameter to `false`.

> #### This will only work within themes and plugins
> If your `vendor` directory is not located somewhere within the standard `wp-content` directory (or its alternative), the plugin will not be able to correctly determine the URL for its assets.
> 
> This means that you should only use Ultimate Fields Pro within a theme, as (or within) a plugin or a must-use plugin.

Voila, you are managing Ultimate Fields through Composer now!

