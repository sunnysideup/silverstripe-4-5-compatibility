# Silverstripe Silverstripe 4 to 5 Compatibility
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-silverstripe-4-5-compatibility.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-silverstripe-4-5-compatibility)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-silverstripe-4-5-compatibility/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-silverstripe-4-5-compatibility/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-silverstripe-4-5-compatibility/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-silverstripe-4-5-compatibility?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/silverstripe-4-5-compatibility/version)](https://packagist.org/packages/sunnysideup/silverstripe-4-5-compatibility)
[![License](https://poser.pugx.org/sunnysideup/silverstripe-4-5-compatibility/license)](https://packagist.org/packages/sunnysideup/silverstripe-4-5-compatibility)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/silverstripe-4-5-compatibility/d/monthly)](https://packagist.org/packages/sunnysideup/silverstripe-4-5-compatibility)


## TL;DR

To reduce compatibility issues between SilverStripe 4 and 5,
you can install.

If required, you can add the following to your `.env` file:

`SS_MAJOR_VERSION_IS_4=true`

OR

`SS_MAJOR_VERSION_IS_5=true`

### Email issue

see: https://github.com/sunnysideup/silverstripe-test-email/blob/master/_config/config.yml


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/silverstripe-4-5-compatibility
```

### Configuration



In the `_config` folder you will find the `silverstripe-4-5-compatibility.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `silverstripe-4-5-compatibility.yml.example` files into your
`mysite/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
