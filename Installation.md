To install this package you will need:

- Lumen 5.1+
- vlucas/phpdotenv 1.0+
- Illuminate/mail 5.+
- jeremeamia/superclosure 2.0+
- dingo/api @dev
- rlacerda83/query-parser @dev
- PHP 5.5.9+

You must then modify your `composer.json` file and run `composer update` to include the latest version of the package in your project.

```json
"require": {
    "rlacerda83/service-email": "1.0.*@dev"
}
```

Or you can run the `composer require` command from your terminal.

```
composer require rlacerda83/service-email:1.0.x@dev
```

> At this time the package is still in a developmental stage and as such does not have a **stable** release.
> You may need to set your `minimum-stability` to `dev`.

Run migrations in terminal:
```bash
- php artisan migrate:install
- php artisan migrate
```

[Configuration →](https://github.com/rlacerda83/lumen-email-microservice/wiki/Configuration)