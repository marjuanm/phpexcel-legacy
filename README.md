<p align="center">
    <img src="https://www.busquedaweb.com/openprojects/phpexcel-legacy/logo.png?v=2" width="auto" height="331" alt="PHPExcel legacy"></a><br>
    <a href="https://github.com/marjuanm/phpexcel-legacy/blob/main/CHANGELOG"><img src="https://www.busquedaweb.com/openprojects/phpexcel-legacy/release.png?v=2" height="20" alt="Release version"></a>
    <a href="https://github.com/marjuanm/phpexcel-legacy/archive/refs/heads/main.zip"><img src="https://www.busquedaweb.com/openprojects/phpexcel-legacy/download.png?v=2" height="20" alt="Download current version"></a>
    <a href="https://github.com/marjuanm/phpexcel-legacy/blob/main/LICENSE"><img src="https://www.busquedaweb.com/openprojects/phpexcel-legacy/license.png" height="20" alt="Project's license"></a>
    <a href="https://github.com/marjuanm/phpexcel-legacy#examples" target="_blank"><img src="https://www.busquedaweb.com/openprojects/phpexcel-legacy/examples.png" height="20" alt="Examples"></a>
</p>

# What is PHPExcel legacy?
**PHPExcel Legacy** is a maintenance project for the <a href="https://github.com/PHPOffice/PHPExcel" target="_blank">PHPExcel library</a>. It should be noted, however, that this library is currently **discontinued**; users are advised to migrate to its successor, **PhpSpreadsheet**.

Nevertheless, I have decided to maintain and update this library to ensure compatibility with PHP 8+, given that the original version of PHPExcel only works with PHP 5 (and similar versions). The goal of this project is to modernize PHPExcel and gradually complete its migration to PHP 8+.

Currently, it allows for the creation of basic Excel files in a PHP 8+ environment. It supports both XLS and XLSX formats, but as it has only been tested with basic features, there is no guarantee that all the code required to generate these files will function perfectly. Fixes will be implemented incrementally, and the transition to PHP 8+ will continue over time.

The intention is not to keep the library up to date with the latest standards, but rather to provide continuity for legacy applications—specifically those that cannot or choose not to migrate or rewrite their code—yet still require a way to export data into Microsoft Excel format.

Consequently, **PHPExcel Legacy will not be synchronized with PhpSpreadsheet** or any other library offering a broad range of features for handling Microsoft Excel files. That said, code that fixes bugs without breaking existing PHPExcel functionality may potentially be incorporated; the objective is facilitate the modernization of older projects that relied on the classic PHPExcel, allowing for a seamless transition to the new environment with little to no code modification.

Should a specific modern feature of Microsoft Excel formats be in high demand—and currently absent from PHPExcel Legacy—it *might* be added to the library, though nothing has been decided at this stage.

# 🚀 Updates for the latest version (0.2):

All remaining PHP 5 code has been identified and migrated to PHP 8 version (apparently). If this is true, the next step is identify security vulnerabilities—which are highly likely to exist—within the code; these same vulnerabilities were what led to the abandonment of PHPExcel.

Naturally, the goal of PHPExcel-Legacy is to continue providing support for the original PHPExcel, while ensuring it remains viable and up to date.

**NOTE:** At present, the generated files are very basic. It's likely that further errors and warnings will emerge as the software is tested with more advanced features natively supported by PHPExcel.

# 📋 License:

The legacy version of PHPExcel is distributed under the LGPL 2.1 license—the same license used by PHPExcel—but it's provided "as is." Use it at your own risk; the author assumes no responsibility for data loss, file corruption, hardware damage, loss of profits, or any other consequences resulting from the use of this software.

The software will be updated incrementally as bugs are discovered and the legacy code is tested for compatibility with PHP 8+. We recommend downloading the latest version to minimize the risk of data loss. Always maintain backups of your important data.

# 💻 <a name="examples">Installation and examples:</a>

Installing the legacy PHPExcel library is very simple: just download the <a href="https://github.com/marjuanm/phpexcel-legacy/archive/refs/heads/main.zip">latest released version</a>, unzip it, and place the files in the folder where you intend to install the library (for example, `xls`). Then, in the `.php` file from which you will be including the legacy PHPExcel library, add the following:

```php
require("PHPExcel.php");
```

Now also possible to install PHPExcel Legacy via `Composer`. Simply use the [**Laragon terminal**](https://laragon.org/download)—or any other system that allows for the installation of libraries using Composer—and enter the following command:

```php
composer require marjuanm/phpexcel-legacy
```

Composer will download PHPExcel-Legacy and required files into the vendor directory, creating the necessary configuration and autoload files. Once the installation is complete, include Composer's autoloader in your PHP script:

```php
require __DIR__ . '/vendor/autoload.php';
```

**That's it!** You can now use PHPExcel-Legacy in your project without manually including its individual PHP files. We will now allocate sufficient resources to the library to begin creating a new Excel document (this is optional).

```php
$cacheMethod = PHPExcel_CachedObjectStorageFactory::cache_in_memory_gzip;
$cacheSettings = array('memoryCacheSize ' => '256MB');
PHPExcel_Settings::setCacheStorageMethod($cacheMethod, $cacheSettings);
```

And we proceed to create the document using the native functionality of PHPExcel:

```php
$excel = new PHPExcel();
$writer = PHPExcel_IOFactory::createWriter($excel, "Excel5");
//$writer = PHPExcel_IOFactory::createWriter($excel, "Excel2007"); /* Use this if you want to use the XLSX format */

// Your code

$writer->save("test.xls");
//$writer->save("test.xls"); /* Ouput in XLSX format */
```

# 🤓 How to update the library via Composer

This short tutorial has only been tested using the Laragon terminal, though I assume it will work similarly with other Composer installations.

* Open Laragon.
* Launch the built-in terminal and type `cd project-path`.
* Run `composer require marjuanm/phpexcel-legacy:^(version)` (for example, `0.2.0`).

**Done!** The library is now updated within your PHP project folder.

# ❤️ Donations & community support

You may donate any amount you wish—any contribution is greatly appreciated; please select one of the following methods.

* ⭐ <a href="https://github.com/sponsors/marjuanm?frequency=recurring" target="_blank">GitHub Sponsors</a>
* ☕ <a href="https://ko-fi.com/msproys" target="_blank">Ko-fi</a>
* 💳 <a href="https://www.paypal.com/donate/?business=73JT73SJF2HXY&amount=1&no_recurring=0&item_name=Thank+you+for+donating+and+supporting+PHPExcel+legacy+projects.Many+thanks%21&currency_code=USD" target="_blank">PayPal</a>

We kindly ask you to observe the following guidelines so that we can provide you with the best possible technical support.

* PHPExcel legacy is a project maintained in my spare time.
* Bug reports and feature suggestions are always welcome and will be reviewed as soon as possible.
* Pull requests are always welcome. Well-documented, tested, and high-quality contributions are more likely to be accepted.

# 🤝 Acknowledgments to other projects

The legacy version of PHPExcel is based on PHPExcel; you can find the official repository at the following URL: <a href="https://github.com/PHPOffice/PHPExcel" target="_blank">https://github.com/PHPOffice/PHPExcel</a>. It's currently **archived.**

The PHPExcel development team recommends migrating to <a href="https://github.com/PHPOffice/PhpSpreadsheet" target="_blank">PhpSpreadsheet</a> or another solution.
