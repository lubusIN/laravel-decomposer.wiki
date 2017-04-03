- You might want to access the same Decomposer Report as JSON
- The `getReportJson()` helper method has been introduced to solve the same requirement.
- First use the Decomposer class at the top as follows:

```php
use Lubusin\Decomposer\Decomposer;
```

- Then use the `getReportJson()` method as required.

```php
$DecomposerStats = Decomposer::getReportJson();
```

- It returns the report as JSON

> Next: [Get Report as an Array](https://github.com/lubusIN/laravel-decomposer/wiki/Get-Report-as-an-array)