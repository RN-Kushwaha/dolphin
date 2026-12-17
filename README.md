# Dolphin ORM & Query Builder

![PHP from Packagist](https://img.shields.io/packagist/php-v/cruzer/dolphin.svg)
![Packagist Version](https://img.shields.io/packagist/v/cruzer/dolphin.svg)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/CruzerSoftwares/Dolphin/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/CruzerSoftwares/Dolphin/?branch=master)
![Packagist](https://img.shields.io/packagist/dt/cruzer/dolphin.svg)
[![Code Coverage](https://scrutinizer-ci.com/g/CruzerSoftwares/Dolphin/badges/coverage.png?b=master)](https://scrutinizer-ci.com/g/CruzerSoftwares/Dolphin/?branch=master)

A lightweight Database Query builder and ORM for PHP 7 without any external dependency(only PDO is required).
API looks quite same as of Laravel's Eloquent but without the complexity.

## Features
- Easy to use and rememberable syntax
- Uses prepared statements
- Method chaining
- Support multiple database driver through PDO
- Support join(), leftJoin(), rightJoin(), crossJoin()
- Supprts where(), whereIn(), whereNotIn(), whereNull(), whereNotNull(), whereRaw()
- Support groupBy(), having(), orderBy()
- Supports offset() and limit()
- Supports the shortcuts for retreiving data such as
  first(), last(), min(), max(), avg()
- Supports count()
- insert()
- update()
- delete()
- truncate()

## Not yet Supported
- union()
- exists()
- orWhere()
- events support
- transactions support

## Tests
Tests are still pending.

## Inspirations
Initialy, I created it for the CruzerMini to interact with the database because I was looking for a good library like Laravel's Eloquent but with small footprint. I tried severals but found nothing that has the nice syntax as Eloquent. Thats why it inspired me to create it. 


## Contributing
Please see [CONTRIBUTING](https://github.com/RN-Kushwaha/dolphin/blob/master/CONTRIBUTING.md) for details.


## Security
If you discover any security related issues, please report using the issue tracker.


## Credits
- [RN Kushwaha](https://github.com/RN-Kushwaha)


## License
The MIT License (MIT). Please see [License File](https://github.com/RN-Kushwaha/dolphin/blob/master/LICENSE) for more information.


## Buy me a coffee
<a href="https://www.buymeacoffee.com/RNkushwaha"> <img align="left" src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" height="50" width="210" alt="RNkushwaha" /></a>
