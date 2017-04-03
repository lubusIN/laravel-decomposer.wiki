You can now add your app & package specific custom extra stats to the decomposer report. Any suggestions are welcome to improve this process :)

- [For Laravel APP devs](https://github.com/lubusIN/laravel-decomposer/wiki/Add-your-extra-stats#to-add-extra-checks-in-your-laravel-app)

- [For Laravel Package devs](https://github.com/lubusIN/laravel-decomposer/wiki/Add-your-extra-stats#for-package-devs)

### To add extra checks in your Laravel app

- Add the following in your **`app/providers/AppServiceProvider's boot() method`** after completing Decomposer's [installation process](https://github.com/lubusIN/laravel-decomposer#installation)

```php
$myarray = [
    'Abc Extension loaded' => true,
    'etc' => $etc
];

Decomposer::addExtraStats($myarray);
```

- The `addExtraStats()` method accepts an associative array that will be added to the report, markdown, array & JSON everywhere.
- You may want to form an associative array with the respective logic applied for the respective checks you want to add first somewhere and then just pass it to the `addExtraStats()` method as shown rather than creating it on run time dynamically. 

### For Package devs

If you are a Laravel package developer and want to add extra stats specifically for your package, for example your package needs a certain extension enabled or check the minimum PHP requirement is meant you can define and append those stats in the Decomposer report so that any user reporting any issue can give you the markdown in the issue section cutting down the extra time it takes in troubleshooting. The steps are as follows:

- Pull in Decomposer as the dependency in your package using the [installation steps](https://github.com/lubusIN/laravel-decomposer#installation)
- In your package's service provider add the following at the top

```php
use Lubusin\Decomposer;
```

- Then in the **`boot()`** method of your package's service provider add the following:

```php
$myarray = [
    'Abc Extension loaded' => true,
    'etc' => $etc
];

Decomposer::addExtraStats($myarray);
```

- The `addExtraStats()` method accepts an associative array that will be added to the report, markdown, array & JSON everywhere.
- You may want to form an associative array with the respective logic applied for the respective checks you want to add first somewhere and then just pass it to the `addExtraStats()` method as shown rather than creating it on run time dynamically.

> NEXT: [Get Report as Markdown](https://github.com/lubusIN/laravel-decomposer/wiki/Get-Markdown-Report)