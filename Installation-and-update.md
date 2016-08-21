# Composer

* `composer install`

# Composer Manager

[Composer Manager](https://www.drupal.org/project/composer_manager) is used to resolve dependencies, for the core + contrib modules vendors (e.g. for the address module). This behavior is adopted for the 8.1 branch and was applied here from the 8.0 branch.

cd on the document root, then run
* `php modules/contrib/composer_manager/scripts/init.php`
* `composer drupal-update`

These commands have to be applied after a Drupal core update as well.